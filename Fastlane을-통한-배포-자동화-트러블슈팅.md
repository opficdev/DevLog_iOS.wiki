## 배경

처음 목표는 두 가지였다.

- TestFlight 배포는 개발 중간 결과를 빠르게 올릴 수 있어야 함
- App Store 배포는 `develop` 브랜치 PR이 `main`에 merge 되었을 때 자동으로 종료
- `main` 배포가 끝난 뒤 GitHub Release까지 자동으로 생성 가능

구성하는 과정에서 서명, 프로비저닝, App Store Connect 인증, 빌드 번호 정책까지 여러 문제가 발생

## 처음 겪은 문제

`develop` 브랜치에 푸시할 때마다 TestFlight 배포가 자동으로 실행되도록 구현

이 방식은 겉보기에는 괜찮았지만 금방 문제가 드러남

- `develop`에 올라가는 모든 커밋이 TestFlight 후보가 됨
- QA 용도와 일반 개발용 빌드가 섞임
- TestFlight 빌드 수가 너무 빠르게 증가
- 실패한 실행까지 빌드 번호를 계속 소비됨

즉, 자동화는 되었지만 운영이 불편한 상태

## 트리거 전략 변경

이 문제를 해결하기 위해 TestFlight 트리거 전략을 한 번 더 조정

### v1. 브랜치 푸시 기반

- `develop` 브랜치 푸시 시 자동 TestFlight 배포

처음 방식은 단순했지만, 평소 개발 커밋과 QA 대상 빌드가 섞이기 쉬웠다.

### v2. 태그 관리 기반

- `qa-*` 태그 푸시 시 TestFlight 배포
- `qa-local-*` 태그 푸시 시 검증과 배포용 빌드만 수행하고 TestFlight 업로드는 생략
- `workflow_dispatch`는 수동 실행용으로 유지

이렇게 바꾸면 평소 개발 커밋은 일반 CI만 타고, QA 후보로 올릴 커밋만 명시적으로 태그를 붙여 TestFlight에 업로드 가능

```bash
# 예시
git tag qa-1.0
git push origin qa-1.0
```

```bash
# 업로드 없이 QA 빌드만 검증하고 싶을 때
git tag qa-local-1.0
git push origin qa-local-1.0
```

이 흐름으로 바꾸면서 TestFlight 업로드 대상이 훨씬 명확해짐

하지만 태그 기반 운영은 결국 변경되었는데, 그 이유는 다음과 같다

- 태그는 한 번 생성하면 관리하기가 어려웠음
- 태그를 따로 관리하려면 매번 App Store Connect에서 현재 빌드 번호를 확인하고, 다음 빌드 번호를 인지한 상태로 태그를 작성해야 하는 번거로움이 있었음

### 현재. 라벨 관리 기반

- `develop` 대상 PR이 merge되고 `qa` 라벨이 있으면 TestFlight 배포
- `develop` 대상 PR이 merge되고 `qa-local` 라벨이 있으면 검증과 배포용 빌드만 수행하고 TestFlight 업로드는 생략

그래서 지금은 배포 대상을 태그로 분리하지 않고, merge 대상 PR에 라벨을 붙여 의도를 표현하도록 정리했다.

이 흐름으로 바꾸면서 TestFlight 업로드 대상이 훨씬 명확해짐

현재 workflow는 아래 순서로 동작한다.

1. `develop` 대상 PR이 merge 되었는지 확인
2. PR에 `qa` 또는 `qa-local` 라벨이 있는지 확인
3. merge commit을 checkout
4. `bundle exec fastlane testflight_build_only` 실행
5. `qa-local` 라벨이면 업로드를 생략
6. `qa` 라벨이면 `bundle exec fastlane upload_testflight_build` 실행

즉 `qa` 라벨은 build 후 TestFlight 업로드까지 수행하고, `qa-local` 라벨은 같은 build까지만 확인한다.

## 빌드 번호 문제

초기에는 `GITHUB_RUN_NUMBER`를 그대로 빌드 번호로 사용

이 방식은 단순했지만 실패한 CI 실행도 번호를 계속 소비하는 문제 존재

예를 들어:
- 8번째 실행 실패
- 9번째 실행 실패
- 10번째 실행 실패

이렇게 되면 실제로는 아무 빌드도 올라가지 않았는데, 다음 빌드 번호는 계속 증가

이 문제를 해결하기 위해:
- 현재 앱 버전의 최신 TestFlight 업로드 빌드 번호를 App Store Connect에서 조회
- 그 값에 `1`을 더해서 새 빌드 번호로 사용

즉 실패한 CI 실행은 더 이상 번호를 소모하지 않게 만들었다.

최종 흐름:
1. `MARKETING_VERSION`을 가져옴
2. 해당 버전의 최신 TestFlight 빌드 번호를 조회
3. 그 값에 `1`을 더해 `increment_build_number`를 수행

## App Store Connect 인증 문제

빌드 번호를 App Store Connect에서 조회하도록 바꾼 뒤, 로컬에서는 잘 되는데 CI에서는 아래와 같은 인증 오류가 발생

> [!CAUTION]
> Authentication credentials are missing or invalid.

처음에는 `.p8` 키 파일 자체가 다른지 의심
그래서 CI에서 복원한 `fastlane/AuthKey.p8`의 해시를 비교해봤는데, 로컬과 동일

그러면 남는 후보는 두 가지
- `ASC_KEY_ID`
- `ASC_ISSUER_ID`

결과적으로 원인은 `ASC_ISSUER_ID`

로컬에서는 맞는 값을 쓰고 있었지만, GitHub Actions 쪽에는 다른 값이 들어 있었음
게다가 시크릿 이름도 `ISSUER_ID`처럼 잘못 등록하면 workflow에서 `ASC_ISSUER_ID`를 읽지 못함

즉 이 단계의 핵심:
- `.p8` 파일만 맞다고 인증이 되는 게 아니다.
- `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_CONTENT` 세 값이 정확히 같은 키 조합이어야 한다.
- GitHub Secret 이름도 workflow와 정확히 일치해야 한다.

이 문제를 수정한 뒤 CI에서도 App Store Connect 조회가 정상 동작

## 서명과 프로비저닝 문제

서명 단계에서 발생한 문제

로컬에서는 Fastlane 배포가 성공했지만, CI에서는 아카이브 단계에서 아래와 같은 오류가 반복됨

> [!CAUTION]
> No profiles for 'opfic.DevLog' were found
> Xcode couldn't find any iOS App Development provisioning profiles matching 'opfic.DevLog'

당시에는 `match appstore`만으로는 해결되지 않았고, 아래 방식으로 대응했었다.

당시 해결한 방식:
- `match(type: "development")`
- `match(type: "appstore")`

둘 다 수행하도록 변경

결과:
- archive는 development 프로파일 기반으로 통과
- export는 appstore 프로파일 기반으로 진행

로컬에서는 이 변경으로 `testflight_build_only`와 실제 업로드 모두 성공

## CI와 로컬의 차이
로컬은 같은 Fastlane 설정으로 성공하는데, CI는 여전히 archive 시점에서 서명 해석이 꼬임
`match`가 실패한 것이 아니라 CI의 Xcode가 `DevLog` 타깃의 `Release` 서명을 자동으로 올바르게 해석하지 못함

그래서 최종적으로는 CI에서만 아래 보정 추가
- `DevLog` 타깃
- `Release` 설정
- `iphoneos*`
- `Apple Distribution`
- `match AppStore ...` 프로비저닝 프로파일

즉 앱 타깃에 한해서만 수동 서명 설정을 적용하고, Swift Package 타깃들까지 전역으로 건드리지는 않게 구성

이게 중요한 이유는, 전역 `xcargs`로 코드사인 관련 값을 강제로 넣으면 Firebase나 GoogleUtilities 같은 Swift Package 타깃까지 같은 설정을 먹어버려 오히려 더 많은 서명 충돌을 만든다는 점 때문

현재 확인되는 사실은 아래와 같다.

- 현재 `Fastfile`은 `match(type: "appstore")`만 사용한다.
- CI에서는 `Release` 설정에 대해 `Apple Distribution`과 App Store 프로파일을 수동으로 지정한다.
- 프로젝트의 기본 `Release` 설정은 여전히 `Apple Development`와 `Automatic`으로 남아 있다.
- 그럼에도 현재 구성은 실제로 동작하고 있다.

다만 왜 현재는 `development` 없이도 동작하는지에 대해서는 아직 확정적으로 설명하지 않았다.

- 과거에는 `development + appstore` 조합으로 문제를 해결한 이력이 있음
- 현재는 `appstore` 중심 구성과 CI 수동 보정으로 동작 중임
- 두 상태 차이가 정확히 왜 발생하는지는 추가 확인 전까지 단정하지 않음

## TestFlight 업로드 검증

최종적으로 로컬에서는 아래 두 흐름을 모두 검증

### 업로드 없이 빌드만 확인

```bash
source fastlane/.env
bundle exec fastlane testflight_build_only --verbose
```

### 실제 TestFlight 업로드

```bash
source fastlane/.env
bundle exec fastlane deploy_testflight
```

이 과정에서 archive, export, upload_to_testflight 모두 성공하는 것을 확인

## App Store 배포와 GitHub Release

TestFlight 흐름이 정리된 뒤에는 `main` 배포 자동화도 다시 정리

처음에는 `main` 배포도 TestFlight와 같은 `build_for_store`를 호출해서 새 빌드를 다시 만들도록 구성

하지만 이 방식은 운영 관점에서 아쉬움 존재
- 이미 QA가 끝난 TestFlight 빌드가 있는데도 다시 빌드
- TestFlight에서 확인한 바이너리와 App Store 제출 바이너리가 수정될 수 있음
- App Store Connect 안에 이미 존재하는 빌드를 활용하지 못함

그래서 최종적으로는 App Store 배포 방식을 변경함
- TestFlight는 새 빌드를 생성해서 업로드
- App Store는 새 빌드를 만들지 않음
- 같은 앱 버전의 최신 TestFlight 업로드 빌드를 조회해서 그대로 제출

즉 `release` lane은 이제 `build_for_store`를 다시 호출하지 않음

대신 아래 흐름으로 동작한다.
1. 현재 `MARKETING_VERSION`을 가져옴
2. 해당 버전의 최신 TestFlight 빌드 번호를 조회
3. `skip_binary_upload: true`로 기존 빌드를 App Store 제출 대상으로 선택

이 구조로 바꾸면서, QA에서 확인한 동일 빌드를 App Store 제출에 그대로 재사용

현재 App Store 배포는 다음 조건으로 동작
- `develop` 브랜치 PR이 `main`에 merge
- merge commit을 checkout
- 기존 TestFlight 빌드를 재사용해서 `fastlane release` 실행

그리고 배포가 끝난 뒤 GitHub Release를 자동 생성하도록 추가

릴리즈 태그 형식은 아래와 같다.
- `v<MARKETING_VERSION>`

예를 들어:
- Xcode의 `MARKETING_VERSION = 1.0`
- 배포 후 생성되는 태그: `v1.0`
- GitHub Release 제목도 `v1.0`

즉 `main` 배포는 버전 단위의 정식 릴리즈로 남고, TestFlight는 `qa` 또는 `qa-local` 라벨 기반의 QA 배포로 분리

## 최종 정리

이번 자동화 작업에서 실제로 문제가 된 핵심:
1. `develop` 푸시마다 TestFlight를 올리면 운영이 과도하게 시끄러워짐
2. `GITHUB_RUN_NUMBER`를 빌드 번호로 쓰면 실패 실행도 번호를 소비
3. App Store Connect API 키는 `.p8` 파일만 맞아서는 안 되고 `ASC_KEY_ID`, `ASC_ISSUER_ID`, `ASC_KEY_CONTENT` 조합이 모두 맞아야 함
4. archive와 export는 같은 서명 조건을 쓰지 않아야 함
5. Swift Package 타깃까지 전역 서명 설정을 밀어 넣으면 오히려 충돌이 커짐
6. App Store 제출은 굳이 새 빌드를 다시 만들 필요 없이, QA가 끝난 기존 TestFlight 빌드를 재사용하는 편이 더 안전

최종적으로 정리된 운영 방식:
- TestFlight
  - `develop` 대상 PR이 merge되고 `qa` 라벨이 있으면 `testflight_build_only` 후 `upload_testflight_build` 실행
  - `develop` 대상 PR이 merge되고 `qa-local` 라벨이 있으면 업로드 없이 `testflight_build_only`만 수행
- App Store
  - `develop` 브랜치 PR이 `main`에 merge되면 자동 배포
  - 현재 버전의 최신 TestFlight 빌드를 재사용해서 제출
- GitHub Release
  - App Store 배포 후 `v<MARKETING_VERSION>` 형식으로 자동 생성
- 빌드 번호
  - 현재 버전의 최신 TestFlight 업로드 번호를 조회해서 `+1`

이 구조로 바꾸고 나면 개발용 CI, QA용 TestFlight, 정식 App Store 릴리즈의 역할이 서로 섞이지 않고 분리됨
