> [!NOTE]
> 본 문서는 Firebase Cloud Function을 사용하여 스케줄러와 푸시알람 및 Firestore 데이터 생성에 대해 문제 해결 스토리를 작성한 문서입니다.

[해결 PR](https://github.com/opficdev/SwiftUI_DevLog/pull/137)

## 1) 목표
- Firestore의 Todo 중 `dueDate`가 하루 남은 항목을 푸시 알림으로 안내한다.
- 알림 시각은 사용자 설정(`pushNotificationHour`, `pushNotificationMinute`)을 따른다.
- 사용자 `timeZone` 기준 로컬 시간으로 판단한다.
- 알림 데이터는 앱의 `PushNotificationResponse` 스키마와 맞게 Firestore에 저장한다.

## 2) 초기 설계와 한계

### 초기 접근
- `onDocumentWritten(users/{userId}/todoLists/{todoId})` 트리거로 Todo 생성/수정 시점에 예약
- Cloud Tasks로 `sendPushNotification` 실행

### 발견된 문제
- 사용자 알림 시각/타임존이 나중에 바뀌면 기존 예약과 정합성이 깨짐
- 동일 Todo 수정 시 중복 예약 위험
- KST 하드코딩이 있어 글로벌 타임존 요구와 불일치

### 결론
- 이벤트 트리거 방식보다 **주기 배치 스캔**이 요구사항에 더 적합

## 3) 현재 아키텍처

1. `scheduleTodoReminder` (Scheduler, 5분 간격)
2. 사용자별 설정(`users/{uid}/userData/settings`) 조회
3. 사용자 로컬시간이 설정 시간 윈도우에 포함되는지 검사
4. 내일 마감 Todo 조회 후 `notificationTasks/{taskId}` 문서 생성 + Cloud Tasks에는 `taskId` enqueue
5. `sendPushNotification`가 `taskId`로 task 문서를 조회해
   - Firestore `notifications` 저장
   - 가능한 경우 FCM 발송

## 4) 핵심 이슈와 해결 스토리

### 이슈 A: 트리거 타입 변경 배포 실패
- 증상: 기존 함수가 background trigger에서 schedule trigger로 변경될 때 배포 에러
- 메시지: `Changing from a background triggered function to a scheduled function is not allowed`
- 해결:
  - 기존 함수 삭제 후 재배포 또는 함수명 변경 후 신규 배포

### 이슈 B: `FAILED_PRECONDITION` + `sendPushNotification` 미호출
- 증상:
  - `scheduleTodoReminder`는 실행되는데 `sendPushNotification`이 호출되지 않음
  - 로그에 `FAILED_PRECONDITION`
- 원인 후보:
  - 인덱스 문제
  - 쿼리 경로/스키마 불일치
- 진행:
  - 쿼리 단위 상세 에러 로깅(`settings 조회 실패`, `todoLists 조회 실패`, `enqueue 실패`) 추가
  - 실제로 `usersSnapshot`이 0인 것을 확인

### 이슈 C: 왜 `usersSnapshot`이 0인가?
- 핵심 이해:
  - Firestore는 `users/{uid}/userData/settings`가 있어도 `users/{uid}` 부모 문서가 자동 생성되지 않는다.
  - 앱은 uid 직접 경로 접근이라 정상 동작, 함수는 `collection("users")` 스캔이라 0이 될 수 있음.
- 해결:
  1. iOS `upsertUser()`에서 부모 문서 `users/{uid}`를 명시적으로 생성
  2. 함수는 `collection("users")` 순회 후 `users/{uid}/userData/settings`를 직접 조회

### 이슈 D: 스케줄 실행 분 정합성
- 증상:
  - 실행 시각이 딱 설정 분과 일치하지 않아 매칭 누락
- 해결:
  - `*/5 * * * *` 크론 사용
  - `isWithinNotificationWindow()`를 `[설정분, 설정분+5)` 윈도우 비교로 변경
  - 예: 설정 35분이면 35~39분에 실행되면 매칭

### 이슈 E: 알림 스키마 불일치
- 증상:
  - 앱 DTO(`PushNotificationResponse`)와 서버 저장 데이터 필드 불일치
- 해결:
  - 저장 필드를 DTO 기준으로 통일
  - 최종 저장 필드:
    - `title`
    - `body`
    - `receivedAt`
    - `isRead`
    - `todoID`
    - `todoKind`

### 이슈 F: 푸시 환경 제약(APNs)
- 사실:
  - iOS 네이티브 원격 푸시는 FCM을 써도 APNs 자격이 필요
  - Apple 개발자 계정 없으면 실제 푸시 수신 검증이 어려움
- 해결 방향:
  - Firestore 알림 기록을 먼저 저장하도록 하여 UI/라우팅 검증 가능하게 구성

### 이슈 G: Cloud Task payload 신뢰 경계 + Firestore 경로 주입 가능성
- 증상/리스크:
  - `sendPushNotification`가 task payload의 `userId`, `todoId`를 그대로 Firestore 경로에 사용
  - 오동작한 Task/IAM 누수 상황에서 임의 `userId` 기반 접근 시도 가능
- 해결:
  1. Cloud Task payload에서 `userId/todoId` 제거, `taskId`만 전달
  2. 스케줄 함수가 `notificationTasks/{taskId}` 문서를 서버에서 생성하고 enqueue
  3. `sendPushNotification`는 `taskId`로 문서를 조회해 실제 데이터 사용
  4. `taskId` 포맷 검증, `userId/todoId`의 path separator(`/`) 검증 추가
  5. 중복 방지는 기존 결정적 키(`{todoId}_{dueDateKey}`) 유지, `create()`로 원자성 보장
  6. 처리 완료 후 `notificationTasks/{taskId}` 정리(delete)

## 5) 현재 동작 정책

- 스케줄: 5분 단위 (`*/5 * * * *`)
- 매칭 조건:
  - `allowPushNotification == true`
  - 유저 로컬시간이 설정 시간 윈도우에 포함
- Todo 조건:
  - 미완료(`isCompleted == false`)
  - 유저 로컬 기준 “내일”에 해당하는 `dueDate`
- 중복 방지:
  - 문서 ID: `{todoId}_{dueDateKey}`
  - `create()` 사용으로 동시 실행에도 원자적으로 1회만 생성
- 알림 저장:
  - FCM 성공 여부와 무관하게 Firestore 기록 유지

## 6) 운영 체크리스트

1. 신규/기존 유저 모두 `users/{uid}` 부모 문서가 존재하는지 확인
2. `users/{uid}/userData/settings.timeZone`이 IANA 형식인지 확인
   - 예: `Asia/Seoul`, `America/Los_Angeles`
3. 인덱스 상태 확인
   - `todoLists`: `isCompleted ASC`, `dueDate ASC` (복합)
4. 로그 확인 포인트
   - `users 조회 실패`
   - `settings 조회 실패`
   - `todoLists 조회 실패`
   - `Cloud Tasks enqueue 실패`

## 7) 남은 확장 포인트

- 사용자 수 증가 시 스캔 비용 최적화
  - 사용자 버킷팅/샤딩
  - 활성 사용자 집합 기반 스캔
- 탭 라우팅 고도화
  - 푸시 탭 이벤트(`pushTapped`)를 앱 라우터와 직접 연결