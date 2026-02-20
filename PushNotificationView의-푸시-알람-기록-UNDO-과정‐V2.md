> [!NOTE]
> 본 문서는 Toast의 뷰 전환 간 타이머 로직 변경 이후의 `PushNotificationViewModel`의 Undo 로직에 대해 설명합니다.

## 1. 문제 상황
- 푸시 알림 리스트에서 스와이프로 삭제한 항목이 토스트 표시 중 자동 fetch + append로 인해 다시 리스트에 복원되는 현상 발생
- 특히 토스트가 떠 있는 동안 페이지네이션 로딩이 트리거되면 삭제 항목이 추가되는 현상 발생

## 2. 문제 원인 분석
- 삭제 직후 항목은 UI에서 제거되지만 pending​Task로 대기 상태에 위치
- 이 상태에서도 load​Next​Page가 실행되어 fetch 결과가 append됨
- 서버 응답에는 방금 삭제한 항목이 포함될 수 있고, 기존 로직은 이를 그대로 append하여 복원
- 또한 confirm​Delete 이후에도 pending​Task가 남아 있으면 동일한 항목이 다시 삽입될 여지가 존재

## 3. 해결 방안
- 삭제 대기 중`(pending​Task != nil)`에는 pagination fetch를 막음
- append 시 pending​Task에 있는 알림 ID를 필터링하여 추가되지 않도록 막음
- confirm​Delete 실행 시 pending​Task를 즉시 정리하여 상태를 명확히 함
- 결과적으로 삭제 대기 중 fetch/append 충돌을 차단하여 UI 복원 문제를 해결함