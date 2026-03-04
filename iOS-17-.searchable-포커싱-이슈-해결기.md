## 1. 문제 정의

`TodoListView` 내 돋보기 버튼 탭 시 `.searchable`을 포함한 검색 화면(`todoSearchContent`)으로 전환되는 구조.

- **기대 동작:** 돋보기 버튼 탭 → 검색바 등장 → **자동 텍스트 필드 포커싱(키보드 노출)**
- **실제 동작:**
    - **iOS 18+:** 정상 동작 (검색바 등장 및 자동 포커싱).
    - **iOS 17:** 검색바 등장 후 **포커싱 미동작 (키보드 미노출)**.

## 2. 배경 및 기존 코드 구조

`isSearching` 상태에 따른 조건부 뷰 렌더링 방식.

```swift
// TodoListView.swift

Group {
    if viewModel.state.isSearching {
        // .searchable(isPresented: $isSearching)이 내부에 포함됨
        todoSearchContent 
    } else {
        todoListContent
    }
}
```

- **동작 방식:** 돋보기 버튼 탭 → `isSearching = true` → `todoSearchContent` **신규 생성(Mount)** 및 `.searchable` 적용.
- **특이 사항:** `.searchable` modifier가 상위 뷰가 아닌, 조건부 생성 하위 뷰 내부에 존재.

## 3. 원인 분석

iOS 버전별 `UISearchController`와 SwiftUI `.searchable` 라이프사이클 처리 방식의 차이.

| 비교 항목 | iOS 17 동작 방식 | iOS 18 동작 방식 |
| :--- | :--- | :--- |
| **View Mount 시점** | 뷰 초기화 시점에 `.searchable` 존재 필수. | 뷰가 뒤늦게 마운트되어도 `false` → `true` 변화 감지 및 포커싱 수행. |
| **조건부 렌더링** | 동적 생성된 뷰의 `.searchable`은 초기 포커싱 트리거 무시. | 동적 추가된 `.searchable`도 정상적으로 포커싱 트리거 작동. |

**결론:** **iOS 17에서 뷰 트리 내 `.searchable` 부재 시 포커싱 신호 수신 불가**가 원인.

## 4. 해결 과정 (실패한 시도들)

### 시도 1: `.searchable`을 상위 Group 레벨로 이동

`.searchable`을 상위 `Group` 레벨로 이동하여 뷰 트리에 상시 존재하도록 변경 시도.

```swift
Group {
    if viewModel.state.isSearching {
        todoSearchContent // .searchable 제거됨
    } else {
        todoListContent
    }
}
.searchable(
    text: $text,
    isPresented: $isSearching,
    placement: .navigationBarDrawer(displayMode: .always)
)
```

- **결과:** 실패.
- **이유:** `displayMode: .always` 설정으로 미사용 시에도 검색바 상시 노출. "버튼 탭 시 진입"이라는 기획 의도와 불일치.

### 시도 2: SwiftUIIntrospect로 직접 포커싱

라이브러리 활용, UIKit 레벨 `UISearchBar` 접근 및 `becomeFirstResponder()` 직접 호출 시도.

```swift
.introspect(.searchField, on: .iOS(.v17)) { searchField in
    searchField.becomeFirstResponder()
}
```

- **결과:** 실패.
- **이유:** `SwiftUIIntrospect`의 `NavigationStack` 계층 의존성 문제. `TodoListView` 내부에서 `UISearchBar` 객체 탐색 불가. 상위 뷰 적용 시 결합도 증가로 배제.

### 시도 3: UIKit View Hierarchy 재귀 탐색

`UIWindow` 기점 뷰 계층 재귀 탐색을 통한 `UISearchBar` 강제 포커싱 시도.

```swift
.onAppear {
    if ProcessInfo.processInfo.operatingSystemVersion.majorVersion == 17 {
        DispatchQueue.main.asyncAfter(deadline: .now() + 0.1) {
            guard 
                let scene = UIApplication.shared.connectedScenes.first as? UIWindowScene,
                let window = scene.windows.first 
            else { return }
            
            Self.findSearchBar(in: window)?.becomeFirstResponder()
        }
    }
}
```

- **결과:** 포커싱 성공했으나 **치명적 부작용(UI Freezing)** 발생.
- **현상:** 검색 취소(Cancel) 버튼 탭 시 UI 멈춤.
- **에러:** `Someone is removing an active search controller while its search bar is visible.`
- **원인:** `isSearching = false`에 의한 SwiftUI 뷰 즉시 제거와 UIKit `UISearchController` Dismiss 애니메이션 간 충돌.

### 시도 3-1 & 3-2: Dismiss 타이밍 지연 (Delay)

바인딩 `setter` 딜레이 또는 별도 `@State`를 통한 뷰 제거 시점 지연 시도.

```swift
// 예시: Setter Delay
isPresented: Binding(
    get: { viewModel.state.isSearching },
    set: { value in
        if value { 
            viewModel.send(.setIsSearching(true)) 
        } else {
            // 강제 딜레이
            DispatchQueue.main.asyncAfter(deadline: .now() + 0.3) {
                viewModel.send(.setIsSearching(false))
            }
        }
    }
)
```

- **결과:** 실패.
- **이유:** 바인딩 불일치(Getter/Setter 충돌) 및 키보드 태스크 큐 교착 상태(Deadlock) 발생.

## 5. 최종 해결: iOS 버전별 UX 분기 처리

iOS 17 구조적 한계(조건부 렌더링 포커싱 불가) 및 UIKit 라이프사이클 충돌 해결을 위해 **OS 버전별 UX 패턴 분리 적용**.

### iOS 17: 상시 노출형 검색바

**iOS 17:** 돋보기 버튼 진입 방식 포기, 검색바 상시 노출을 통한 안정성 확보.

```swift
if #available(iOS 18.0, *) {
    // iOS 18+: 기존 기획대로 동작 (돋보기 버튼 진입)
    Group {
        if viewModel.state.isSearching {
            todoSearchContent // .searchable(isPresented:) 내부 포함
        } else {
            todoListContent
        }
    }
} else {
    // iOS 17: 검색바 상시 노출 (안정성 우선)
    Group {
        if viewModel.state.searchText.isEmpty {
            todoListContent
        } else {
            searchResultsContent
        }
    }
    .searchable(
        text: searchTextBinding,
        placement: .navigationBarDrawer(displayMode: .always),
        prompt: "할 일 검색"
    )
}
```

**[iOS 17 대응 방식 특징]**
- `.searchable` 상시 존재로 `UISearchController` 라이프사이클 충돌 방지.
- `isPresented` 바인딩 미사용, 텍스트 입력 유무로 컨텐츠 전환.
- 돋보기 버튼 제거 및 검색바 즉시 사용 유도.

## 6. 특이 사항 (Known Issue)

iOS 18+ 환경 검색 취소 시 콘솔 경고 발생.

> [!WARNING]
> `A navigation item is losing its active search controller with visible search bar.`

- **분석:** iOS 18 내 SwiftUI 뷰 전환과 UIKit SearchController 해제 타이밍 간 미세 차이에 기인.
- **결론:** 앱 크래시나 UI 멈춤 등 실제 사용자 경험 무해, 현 상태 유지 결정.