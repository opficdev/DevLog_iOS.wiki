> [!NOTE]
> 본 문서는 iOS 17 이하일 때, `sheet`, `fullScreenCover` 등의 모달의 `isPresented` 플래그가 동시에 변경되었을 때 생기는 문제에 대해 해결방법을 작성한 문서입니다

- [해결 커밋](https://github.com/opficdev/SwiftUI_DevLog/pull/116/changes/aae706099ccf97be5e1251b1fbf6d1b99e50cf95)

## 1. 문제 상황
- iOS 16, 17에서 `sheet`와 `fullScreenCover`를 관리하는 `isPresented` 파라미터 상태를 동시에 변경함
- `fullScreenCover`로 떴어야 할 `TodoEditorView`가 `sheet`로 뜨는 문제 발생 (영상 참고)

<table>
<tr>
<td>

https://github.com/user-attachments/assets/12553d2f-52a8-41e9-b923-6d3d01e8b28c

</td>
<td>

https://github.com/user-attachments/assets/f86d42b9-e57d-4a22-915c-43f524a9b3e2

</td>
</tr>
<tr>
<td align="center">iOS 16, 17</td>
<td align="center">iOS 18</td>
</tr>
</table>

## 2. 문제 해결 과정
### 1. 딜레이 추가하기
- fullScreenCover의 플래그를 담당하는 상태 값을 체크하니 true인 것을 확인
- 따라서 값 전달에는 이상이 없다고 판단하였고, `sheet`가 다 내려간 이후에 `fullScreenCover`를 띄우도록 개선하는 방향을 생각함
- 상태를 변경하는 형태였기에, reduce() 메서드 내에서 일정 딜레이를 추가 후 상태를 변경하는 형태를 계획함

### 2. 딜레이 구성하기
- reduce() 메서드는 상태 변경에 딜레이를 추가할 수 없었음 (코드 참고)
```swift
func reduce(with action: Action) -> [SideEffect] {
    var state = self.state
    var effects: [SideEffect] = []
    // ... (상태 변경)
    self.state = state
    return effects
}
```

- 코드 구조상, 변경값을 한꺼번에 적용하였기에 상태 변화를 reduce() 내에서는 불가능하다고 판단
- 따라서, SideEffect를 반환하여 run() 메서드에서 일정 딜레이를 추가하기로 재설계

### 3. 딜레이 적용하기
- reduce() 메서드를 통해 run() 메서드를 호출하기 위해 SideEffect를 반환
- run() 메서드에서 딜레이 (Task.sleep(for: .seconds(0.1)) 사용)를 추가하여 딜레이를 0.1초 추가
- 딜레이 후 send() 메서드를 호출하여 reduce() 메서드에서 `fullScreenCover`의 `isPresented`를 관리하는 상태값을 변경함으로서 문제 해결

```swift
func run(_ effect: SideEffect) {
    switch effect {
    // ...
    case .showTodoEditorAfterDelay(let delay):
        Task {
            try? await Task.sleep(for: .seconds(delay))
            send(.setShowTodoEditor(true))
	    }
    }
}
```