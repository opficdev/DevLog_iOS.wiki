> [!NOTE]
> headerView와 연계되는 내비게이션바의 UI를 개선하기 위한 시도를 작성하였습니다.<br>
> 이 문서를 읽기 전 [해당 문서](https://github.com/opficdev/SwiftUI_DevLog/wiki/TodoListView-헤더-트러블슈팅-%E2%80%90-스크롤-조정)를 먼저 읽고 오는 것을 추천합니다.

### 개선 형태

<table>
<tr>
<td><img width="400" alt="image" src="https://github.com/user-attachments/assets/9759a97e-fc47-4956-a90d-63141d89ef43" />
<td><img width="400" alt="image" src="https://github.com/user-attachments/assets/82c6f295-04d7-4f62-8036-a39097182b0c" />
</tr>
<tr>
<td align="center">개선 전
<td align="center">개선 후
</tr>
</table>

### 문제 정의

- 네비게이션 바의 배경색을 `.secondarySystemBackground`로 변경하고, 하단 경계선(shadow)을 제거하고자 함.
- iOS 26+에서는 Liquid Glass 등 새로운 디자인이 적용되므로, iOS 17/18에서만 커스텀 적용이 필요.

### 시도 1: toolbarBackground modifier

- `.toolbarBackground(.visible, for: .navigationBar)`와 `.toolbarBackground(Color(.secondarySystemBackground), for: .navigationBar)` 적용.
- 배경색은 변경되나, 하단 경계선(shadow)을 숨기는 SwiftUI modifier가 존재하지 않음.

### 시도 2: UINavigationBar.appearance() (프록시)

- `onAppear`에서 `UINavigationBarAppearance`를 생성하여 `UINavigationBar.appearance()`에 설정.
- `shadowColor = .clear`로 경계선 제거 성공.
- **문제**: large → inline 전환 시 SwiftUI가 내부적으로 appearance를 덮어써서 inline 모드에서 적용 안 됨.
- appearance 프록시는 새로 생성되는 navigation bar에만 적용되는 한계.

### 시도 3: NavigationBarConfigurator (UIViewControllerRepresentable)

- `UIViewControllerRepresentable`로 실제 `UINavigationController`의 navigation bar 인스턴스에 직접 접근.
- `updateUIViewController`에서 appearance를 설정하여 large/inline 모두 적용.
- `dismantleUIViewController`에서 `configureWithDefaultBackground()`로 시스템 기본값 복원.
- `#available(iOS 26, *)`로 iOS 26 이상에서는 스킵.

### configureWithDefaultBackground vs configureWithOpaqueBackground

- `configureWithOpaqueBackground()`: 불투명 배경 (`.bar`와 유사하지 않음).
- `configureWithDefaultBackground()`: 시스템 기본 반투명(blur) 배경 (SwiftUI의 `.bar`에 가까움).
- UIKit의 `UINavigationBarAppearance`에서는 SwiftUI의 Material(`.bar`)을 직접 사용할 수 없음.

## 현재 상태 (2026-03-05)

- headerView: `safeAreaInset(edge: .top)`에 배치, VStack으로 Divider 포함
- 스크롤 추적: `onScrollOffsetChange`(iOS 18 전용) 사용, 스크롤 올릴 때 headerOffset 적용
- headerView 내부: `ScrollView(.horizontal)` + `.frame(height: 36)` + `.scrollDisabled(!isScrollTrackingEnabled)` + `.contentMargins(.leading, 16)`
- headerView 배경: iOS 26 미만에서 `Color(.secondarySystemBackground)`, iOS 26 이상은 `Color.clear`
- Section 상단 separator: `.listSectionSeparator(.hidden, edges: .top)` + 첫 번째 row에 `Divider()` overlay (iOS 26에서만)
- 네비게이션 바: `NavigationBarConfigurator`로 iOS 17/18에서 배경색 및 shadow 커스터마이징, `dismantleUIViewController`에서 복원
- `isScrollTrackingEnabled`: 초기 레이아웃 안정화 및 headerView scrollDisabled 연계 용도