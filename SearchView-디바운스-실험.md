## 실험 목적

SearchView의 검색 입력은 검색어가 변경될 때마다 검색 요청으로 이어질 수 있다. <br>
사용자가 빠르게 입력하는 상황에서는 같은 검색 흐름 안에서 불필요한 API 호출이 반복될 수 있으므로 기존 디바운스 로직이 실제로 호출 횟수를 줄이는지 확인했다.

이번 실험은 실제 네트워크 응답 데이터량이 아니라 TodoServiceImpl.fetchTodos가 몇 번 실행되는지를 기준으로 비교했다. <br>
검색어별 결과 개수나 Firestore 캐시 상태에 따라 실제 read 수와 네트워크 bytes는 달라질 수 있기 때문에 비교 지표는 동일 검색어와 동일 입력 간격에서 발생한 fetch 호출 횟수로 제한했다.

## 실험 조건

| 항목 | 내용 |
|---|---|
| 측정 도구 | Instruments os_log |
| 카운팅 기준 | TodoServiceImpl 로그 중 keywordLength가 포함된 검색 요청 |
| 검색어 | swift testing |
| 검색어 길이 | 13자 |
| 입력 재현 방식 | launch argument로 검색어와 입력 간격을 주입한 뒤 SearchView에서 자동 입력 |
| 비교 조건 | No Debounce / 100ms, No Debounce / 500ms, Debounce / 100ms, Debounce / 500ms |

## Instruments 설정

<img width="699" height="382" alt="Pasted image 20260615102104" src="https://github.com/user-attachments/assets/5c592d02-ebbb-4ca5-a26a-c5fd0d05172c" />

`searchReplayIntervalMs` 값으로 문자 입력 간격을 조절했다.

## 실험용 입력 재현 코드

SearchView가 열렸을 때 launch argument를 읽고 지정된 간격으로 searchQuery를 한 글자씩 갱신하도록 했다. <br>
이 코드는 측정 구간 표시나 로그 기록을 위한 코드가 아니라 동일한 검색어를 동일한 ms 간격으로 자동 입력하기 위한 코드다.

### SearchView가 표시된 뒤 자동 입력을 시작하기 전 대기 시간

SearchView 진입 직후에는 `.searchable` 포커싱과 화면 표시가 아직 진행 중일 수 있어 자동 입력을 바로 시작하지 않고 짧게 대기한 뒤 검색어를 입력했다.

```swift
private static let searchInputReplayStartDelay = Duration.milliseconds(700)
```

### SearchView에서 launch argument를 읽고 자동 입력을 실행하는 코드

```swift
.task {
    guard
        let configuration = SearchInputReplayConfiguration(
            arguments: ProcessInfo.processInfo.arguments
        )
    else {
        return
    }

    await Task.yield()
    try? await Task.sleep(for: Self.searchInputReplayStartDelay)

    var currentQuery = ""
    let characters = Array(configuration.query)

    store.send(.binding(.set(\.searchQuery, "")))

    for index in characters.indices {
        guard !Task.isCancelled else { break }

        currentQuery.append(characters[index])
        store.send(.binding(.set(\.searchQuery, currentQuery)))

        if index < characters.index(before: characters.endIndex) {
            try? await Task.sleep(for: .milliseconds(configuration.intervalMilliseconds))
        }
    }
}
```

### Launch argument 파싱 코드

```swift
import Foundation

struct SearchInputReplayConfiguration {
    let query: String
    let intervalMilliseconds: Int

    init?(arguments: [String]) {
        guard
            let query = Self.value(for: "-searchReplayQuery", in: arguments),
            let intervalValue = Self.value(for: "-searchReplayIntervalMs", in: arguments),
            let intervalMilliseconds = Int(intervalValue),
            0 <= intervalMilliseconds,
            !query.isEmpty
        else {
            return nil
        }

        self.query = query
        self.intervalMilliseconds = intervalMilliseconds
    }
}

private extension SearchInputReplayConfiguration {
    static func value(for option: String, in arguments: [String]) -> String? {
        guard let index = arguments.firstIndex(of: option) else {
            return nil
        }

        let valueIndex = arguments.index(after: index)
        guard valueIndex < arguments.endIndex else {
            return nil
        }

        return arguments[valueIndex]
    }
}
```

## 실험 결과

| 조건 | 입력 간격 | fetch 호출 수 | 해석 |
|---|---:|---:|---|
| No Debounce | 100ms | 13회 | 입력마다 즉시 검색 요청 발생 |
| No Debounce | 500ms | 13회 | 입력마다 즉시 검색 요청 발생 |
| Debounce | 100ms | 1회 | 400ms 디바운스보다 빠른 입력이므로 중간 요청이 취소되고 마지막 검색어만 요청 |
| Debounce | 500ms | 13회 | 입력 간격이 디바운스 지연보다 길어 각 입력이 검색 요청으로 이어짐 |

## No Debounce / 100ms

<img alt="Pasted image 20260615095601" src="https://github.com/user-attachments/assets/665f7713-35b4-4344-94e3-75b059a049d6" />

100ms 간격에서는 13자 입력에 대해 검색 요청이 13회 발생했다. 디바운스가 없으면 사용자가 빠르게 입력하는 상황에서도 각 입력 변경이 바로 fetch로 이어진다.

## No Debounce / 500ms

<img alt="Pasted image 20260615100141" src="https://github.com/user-attachments/assets/e79bd09f-0eed-4f6b-8e32-186d3e36fbba" />

500ms 간격에서도 13회 호출이 발생했다. 디바운스가 없는 상태에서는 입력 간격과 관계없이 검색어 변경 횟수만큼 요청이 발생한다.

## Debounce / 100ms

<img alt="Pasted image 20260615102546" src="https://github.com/user-attachments/assets/54669fe5-5259-45aa-b573-c0b922776f6a" />

100ms 간격에서는 최종 검색어 기준 1회만 호출됐다. 현재 디바운스 지연이 400ms이므로 사용자가 100ms 간격으로 연속 입력하는 동안 이전 요청 예약이 계속 취소되고 마지막 입력만 실제 검색으로 이어진다.

## Debounce / 500ms

<img alt="Pasted image 20260615102355" src="https://github.com/user-attachments/assets/2addca38-c8bb-42b7-9096-7233fac28ff6" />

500ms 간격에서는 13회 호출이 발생했다. 입력 간격이 400ms 디바운스보다 길기 때문에 각 입력마다 디바운스 대기 시간이 끝나고 검색 요청이 실행된다.

## 결론

디바운스는 모든 검색 요청을 항상 줄이는 방식이 아니라 사용자가 디바운스 지연 시간보다 빠르게 연속 입력하는 상황에서 중간 요청을 제거하는 방식이다.

이번 실험에서는 13자 검색어를 100ms 간격으로 입력했을 때 TodoServiceImpl.fetchTodos 호출이 13회에서 1회로 줄었다. <br>
반면 500ms 간격에서는 디바운스 유무와 관계없이 13회 호출됐다. <br>
따라서 현재 400ms 디바운스는 빠른 타이핑 상황에서 불필요한 검색 요청을 줄이는 데 효과가 있지만 느린 입력이나 한 글자씩 멈춰 입력하는 상황에서는 호출 수를 줄이지 않는다.