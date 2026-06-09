> [!NOTE]
> 이 문서는 TodoCategory preferences가 앱 최초 실행과 Todo 변경 흐름에서 중복 fetch되던 문제를 메모리 캐시와 Auth session 구독 흐름 정리로 개선한 기록임 <br>
> 기존에는 앱 최초 실행 시 `fetchCategoryPreferences()`가 최대 7회 호출됐고 캐시가 없는 상태에서는 Todo 추가 또는 수정 이후에도 category resolve를 위해 네트워크 fetch가 반복됐음 <br>
> 개선 후에는 앱 세션 단위의 `MemoryCacheStore`를 통해 fetch 결과를 재사용하도록 정리했고 실제 앱 최초 실행 로그 기준 preferences fetch를 7회에서 1회로 줄여 85.7% 감소시킴 <br>

## 개요

앱 최초 실행 시 `TodoCategoryServiceImpl.fetchCategoryPreferences()`가 반복 호출되는 문제가 있었음

`TodoCategory preferences`는 사용자의 TodoCategory 표시 설정을 나타내는 데이터임  
Todo나 PushNotification 응답은 category를 raw id 형태로 내려줄 수 있음  
이 raw id를 실제 `TodoCategory` 도메인 값으로 복원하려면 preferences가 필요함

문제는 이 데이터가 여러 흐름에서 공통으로 필요했다는 점임  
기존에는 각 repository가 독립적으로 `fetchCategoryPreferences()`를 호출하고 있었음

그 결과 실제 앱 최초 실행 로그 기준 preferences fetch가 최대 7회 발생했음  
캐시가 없는 상태에서는 Todo 추가 또는 수정 이후 다시 Todo를 조회하는 흐름에서도 preferences fetch가 반복적으로 발생할 수 있었음

## Before

기존 구조에서는 preferences가 필요한 각 repository가 직접 네트워크 요청을 수행했음

```text
AuthSessionRepositoryImpl
	-> TodoCategoryService.fetchCategoryPreferences()

TodoRepositoryImpl
	-> TodoCategoryService.fetchCategoryPreferences()

PushNotificationRepositoryImpl
	-> TodoCategoryService.fetchCategoryPreferences()

TodoCategoryRepositoryImpl
	-> TodoCategoryService.fetchCategoryPreferences()
```

각 repository 기준으로는 필요한 데이터를 가져오는 자연스러운 구현이었음  
하지만 앱 전체 기준으로는 같은 데이터를 반복해서 가져오는 구조였음

앱 최초 실행 시에는 여러 초기화 흐름이 비슷한 시점에 실행됨

```text
앱 시작
	-> 로그인 세션 관찰
	-> RootViewModel session 반영
	-> Todo 목록 조회
	-> PushNotification 조회
	-> 앱 내부 WidgetSessionSyncHandler 흐름
	-> TodoCategory preferences 필요
```

각 흐름은 서로 같은 preferences를 공유하지 않았음  
그래서 동일한 API가 여러 번 호출됐음

## Combine 구독 이슈

초기에는 `AuthSessionRepositoryImpl.observeSignedIn()` 내부에서 `authService.observeSignedIn()`을 직접 가공하고 있었음

구조를 단순화하면 다음과 같았음

```text
observeSignedIn()
	-> authService.observeSignedIn()
	-> removeDuplicates()
	-> Future + Task
		-> cachePreferencesIfNeeded()
		-> provider.publish(isSignedIn)
	-> switchToLatest()
```

이 방식의 핵심 문제는 `observeSignedIn()`이 호출될 때마다 새로운 Combine chain이 생성된다는 점임

외부에서 session을 여러 번 구독하면 단순히 값을 여러 곳에서 받는 것에 그치지 않음  
구독 수만큼 side effect도 다시 실행될 수 있음

```text
cachePreferencesIfNeeded()
provider.publish(isSignedIn)
```

즉 preferences 캐싱을 추가해도 안정적으로 한 번만 수행된다고 보기 어려웠음  
session publisher의 구독 구조 자체를 함께 정리해야 했음

## After

개선 후에는 `AuthSessionRepositoryImpl`이 auth session을 내부에서 한 번만 구독하도록 변경함

```text
AuthSessionRepositoryImpl init
	-> setupObservation()
		-> authService.observeSignedIn()
		-> removeDuplicates()
		-> cachePreferencesIfNeeded()
		-> provider.publish(isSignedIn)
```

외부에 노출되는 `observeSignedIn()`은 더 이상 `authService` chain을 새로 만들지 않음  
대신 `AuthSessionStateProvider`의 publisher만 반환함

```text
ObserveAuthSessionUseCase
	-> AuthSessionRepositoryImpl.observeSignedIn()
		-> AuthSessionStateProvider.observeSignedIn()
```

이 구조로 변경한 뒤 session state는 다음 순서로 방출됨

```text
1. AuthService에서 로그인 상태 확인
2. 로그인 상태 true면 preferences cache 확인
3. cache miss면 fetchCategoryPreferences() 호출
4. fetch 성공 시 MemoryCacheStore에 저장
5. fetch 성공 여부와 관계없이 provider.publish(isSignedIn)으로 session state 방출
6. RootViewModel과 앱 내부 WidgetSessionSyncHandler가 session state 수신
```

presentation과 앱 내부 widget sync 흐름은 캐시 확인 이후의 session state를 받게 됨  
다만 preferences fetch가 실패해도 로그인 자체를 실패로 처리하지 않음  
캐싱 실패는 session state 방출을 막지 않도록 구성함

## 캐싱 구조

캐시는 영구 저장이 아닌 앱 세션 단위의 메모리 캐시로 구성함

처음에는 `UserDefaultsStore`를 통한 캐싱도 검토했음  
하지만 TodoCategory preferences는 사용자가 추가할 수 있음  
수정도 가능함  
삭제도 가능함

영구 캐시를 사용하면 앱 재실행 이후 오래된 preferences를 사용할 가능성이 생김  
이번 문제의 핵심은 앱 실행 중 같은 데이터를 여러 번 fetch하는 것이었음  
따라서 프로세스 생존 동안만 유지되는 메모리 캐시가 더 적합했음

```text
DevLogData
	-> MemoryCacheStore protocol

DevLogPersistence
	-> MemoryCacheStoreImpl
```

`MemoryCacheStoreImpl`은 `[String: Any]`와 `NSLock` 기반으로 구현함  
메모리 캐시이므로 JSON encoding과 decoding 없이 값을 그대로 저장함  
thread-safe 접근은 lock으로 보장함

## Repository 적용

preferences가 필요한 repository들은 모두 같은 cache key를 사용하도록 변경함

```text
TodoCategory.preferences
```

공통 흐름은 다음과 같음

```text
1. MemoryCacheStore에서 preferences 조회
2. cache hit면 즉시 반환
3. cache miss면 TodoCategoryService.fetchCategoryPreferences()
4. fetch 성공 시 MemoryCacheStore 저장
5. 이후 같은 앱 세션에서는 cache hit
```

적용 대상은 다음과 같음

| 대상 | 변경 내용 |
|---|---|
| `AuthSessionRepositoryImpl` | 로그인 세션 true 시 preferences cache 확인 후 필요할 때 최초 fetch |
| `TodoRepositoryImpl` | Todo category resolve 시 cache 우선 사용 |
| `PushNotificationRepositoryImpl` | PushNotification category resolve 시 cache 우선 사용 |
| `TodoCategoryRepositoryImpl` | preferences fetch와 update 시 cache 조회 및 최신화 |

사용자가 category preferences를 수정하면 `TodoCategoryRepositoryImpl.updateCategoryPreferences()` 성공 이후 cache를 최신 responses로 갱신함  
따라서 앱 세션 중 category 설정을 변경해도 이후 Todo와 PushNotification resolve에는 최신 preferences가 사용됨

## Before / After 비교

Before:

```text
앱 시작
	-> AuthSessionRepositoryImpl fetch
	-> TodoRepositoryImpl fetch
	-> PushNotificationRepositoryImpl fetch
	-> TodoCategoryRepositoryImpl fetch
	-> 앱 내부 WidgetSessionSyncHandler 관련 흐름 fetch
	-> 기타 초기 조회 fetch

결과: fetchCategoryPreferences() 최대 7회
```

After:

```text
앱 시작
	-> AuthSessionRepositoryImpl
		-> MemoryCacheStore miss
		-> fetchCategoryPreferences()
		-> MemoryCacheStore 저장
		-> signIn state 방출

이후 Todo / PushNotification / TodoCategory 조회
	-> MemoryCacheStore hit
	-> 네트워크 fetch 생략

결과: fetchCategoryPreferences() 1회
```

## 개선 결과

실제 앱 최초 실행 로그 기준으로 `fetchCategoryPreferences()` 호출 횟수가 7회에서 1회로 감소함

| 시나리오 | 기존 | 개선 후 | 감소율 |
|---|---:|---:|---:|
| 앱 최초 실행 | 7회 | 1회 | 85.7% 감소 |
| Todo 추가 후 재조회 | 1회 | 0회 | 100% 제거 |
| Todo 수정 후 재조회 | 1회 | 0회 | 100% 제거 |

위 Todo 추가/수정 수치는 preferences cache가 이미 채워진 앱 세션 기준임

초기 로딩 감소율은 다음과 같음

```text
(7 - 1) / 7 * 100 = 85.7%
```

Todo 추가 또는 수정을 N번 수행하는 세션으로 보면 다음과 같음

```text
기존 호출 수 = 7 + N
개선 후 호출 수 = 1
```

앱 실행 후 Todo 추가 또는 수정을 10번 수행한 경우는 다음과 같음

```text
기존: 17회
개선 후: 1회
감소율: (17 - 1) / 17 * 100 = 94.1%
```

이번 개선은 초기 로딩에서만 효과가 있는 작업이 아님  
앱 사용 중 반복적으로 발생하던 preferences fetch도 cache hit로 대체한 작업임

## 결과

이번 개선으로 TodoCategory preferences는 앱 세션 안에서 공유되는 데이터로 정리됨

핵심 결과는 다음과 같음

- 앱 최초 실행 시 preferences fetch 7회에서 1회로 감소
- 초기 로딩 기준 네트워크 요청 85.7% 감소
- preferences cache가 채워진 이후 Todo 추가 또는 수정 후 재조회에서 preferences fetch 제거
- Combine 구독마다 캐싱 side effect가 재실행될 수 있던 구조 개선
- 캐시 확인 이후 session state를 presentation과 앱 내부 widget sync 흐름에 방출
- preferences fetch 실패가 로그인 session state 방출을 막지 않도록 구성
- repository 간 직접 의존 없이 공통 cache protocol 사용
- TodoCategory preferences 수정 시 cache도 함께 최신화

결론적으로 이번 작업은 단순한 캐시 추가가 아님  
앱 전반에서 공유되어야 하는 TodoCategory preferences의 데이터 흐름을 정리한 작업임  
각 repository가 독립적으로 같은 데이터를 fetch하던 구조를 메모리 캐시 기반으로 변경함  
session publisher의 side effect 소유권도 함께 정리함  
이를 통해 초기 로딩과 Todo 변경 이후의 불필요한 네트워크 요청을 줄일 수 있었음