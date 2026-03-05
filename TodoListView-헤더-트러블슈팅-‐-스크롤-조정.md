> [!NOTE]
> Section의 header 파라미터의 한계를 체감하고 `safeAreaInset(edge: .top)`을 사용하여 UI를 개선하기 위한 시도를 작성하였습니다

## 문제 정의

- TodoListView의 `todoListContent`에서 Section `header:`로 headerView를 사용 중이었으나, 헤더의 top/leading/trailing 인셋을 세밀하게 제어할 수 없는 한계가 존재.
- 이를 해결하기 위해 `safeAreaInset(edge: .top)`으로 headerView를 분리하고, 스크롤 시 헤더가 연동되어 움직이는 기능을 구현하려 함.

## 시도 1: Section header에 listRowInsets 적용

- Section의 `header:` 파라미터에 headerView를 넣고 `.listRowInsets(EdgeInsets(top: 0, leading: 16, bottom: -8, trailing: 16))`를 적용.
- 스크롤 시 `navigationBar` 밑으로 `headerView`가 들어가서 가려지는 현상 발생

## 시도 2: safeAreaInset(edge: .top)으로 헤더 분리

- Section `header:` 대신 List에 `.safeAreaInset(edge: .top)`으로 headerView를 배치.
- headerView의 padding으로 인셋 제어 가능.
- 이후 스크롤 연동 기능 구현이 필요해짐.

## 시도 3: onScrollGeometryChange (iOS 18+)

- iOS 18의 `onScrollGeometryChange(for:of:action:)`으로 스크롤 오프셋을 추적하여 headerOffset에 반영.
- iOS 17 미지원 문제 발생.
- View+ 확장에 `onScrollOffsetChange` 헬퍼를 만들어 내부에서 `#available(iOS 18, *)` 분기 처리.
- iOS 17에서는 아무 동작 없이 패스.

## 시도 4: UIScrollView KVO (UIViewRepresentable)

- iOS 17 지원을 위해 `ScrollViewOffsetTracker`(UIViewRepresentable)를 구현.
- superview를 탐색하여 UIScrollView를 찾고, `contentOffset`을 KVO로 관찰.
- `contentsOfffset` 변화값이 SwiftUI의 `@State` 로 전달되지 않아 제거

## 시도 5: PreferenceKey + GeometryReader (Section background)

- Section의 `.background`에 GeometryReader를 넣고, named coordinate space에서 minY를 PreferenceKey로 전달.
- **문제**: `onPreferenceChange`가 최초 1회만 호출되고 스크롤 중에는 업데이트되지 않음.
- List 내부의 PreferenceKey는 스크롤 중 연속 전파가 안 되는 SwiftUI 한계.

## 시도 6: GeometryReader를 첫 번째 row의 background에 적용

- Section이 아닌 개별 row의 `.background`에 GeometryReader를 배치.
- `Array(zip(todos.indices, todos))`로 idx를 확인하고 `idx == 0`일 때만 적용.
- `.onChange(of: minY)`로 State 변수를 직접 업데이트하는 방식.
- 최초 스크롤 시 일부 지점에서 위치 이동이 되지 않아 `onScrollOffsetChange`(iOS 18) 방식으로 원복.

## 발견된 부수 이슈들

### safeAreaInset + searchable 전환 시 headerView 미표시

- searchable에서 복귀하면 safeAreaInset 내부의 headerView가 보이지 않는 현상.
- `.id(viewModel.state.isSearching)` 적용 → 효과 없음.
- `onAppear`은 정상 호출되나 뷰가 화면에 렌더링되지 않음.
- **원인**: headerView 내부의 `ScrollView(.horizontal)`이 문제.
- `Text("123")`으로 대체하면 정상 작동.
- `ScrollView`를 제거하고 `HStack`만 남기면 정상 작동.
- **최종 해결**: `ScrollView(.horizontal)`에 `.frame(height: 36)`으로 고정 높이를 지정하여 해결.

### safeAreaInset 내부 ScrollView와 List의 스크롤뷰 충돌

- 콘솔에 "Multiple scroll views were found. Picking the first one to compare." 경고 출력.
- `onScrollGeometryChange`를 `.safeAreaInset` 앞에 배치하여 List만 감지하도록 순서 변경으로 해결.

### searchable 복귀 후 headerView 드래그 가능 현상

- searchable에서 돌아오면 headerView(ScrollView)가 드래그에 의해 이동 가능해지는 현상.
- **해결**: headerView의 ScrollView에 `.scrollDisabled`를 적용하여 초기 레이아웃 안정화 후 드래그 방지.

### 초기 로드 시 네비게이션 large title 불안정

- 뷰 최초 표시 시 large title이 왔다갔다하는 현상.
- **해결(iOS 18 미만)**: `isScrollTrackingEnabled` State를 두고 `onAppear` 후 0.3초 딜레이로 스크롤 추적 활성화.