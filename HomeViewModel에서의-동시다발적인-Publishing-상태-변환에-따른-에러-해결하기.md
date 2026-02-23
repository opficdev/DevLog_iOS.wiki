> [!NOTE]
> 본 문서는 HomeView, iOS 17 이하에서 뷰가 업데이트 도중 또다른 업데이트가 발생하여 다시 업데이트되는 문제에 대해 해결 방법을 작성한 문서입니다.

## 1. 문제 상황 및 원인
- 현재 뷰모델은 뷰의 렌더링을 최소화하기 위해 상태를 저장하고 있는 `State` 구조체의 스냅샷을 생성 및 변경 후 원본에 넣는 형태로 상태를 관리함
- 이 때 원본에 스냅샷을 넣는 타이밍과 뷰가 업데이트 되는 중 타이밍이 어긋나 아래 이미지와 같은 이슈가 발생함
<img width="700" alt="image" src="https://github.com/user-attachments/assets/9e8c47ed-4968-4b13-80ab-5c651ffc44ea" />

2. ## 문제 해결
### 1. 상태가 변하지 않았을 경우
- State 구조체에 `Equtable` 타입을 채택하여 State 원본과 스냅샷을 비교해 다를 경우에만 변경하도록 개선
- Trade - Off: 매번 State 값을 비교하여야 하기 때문에 CPU 연산량이 증가할 것으로 예상
```swift
struct State: Equtable {
    // ...
}

func reduce(with action: Action) -> [SideEffect] {
    var state = self.state
    var effects: [SideEffect] = []

    // ...

    if self.state != state { self.state = state }
    return effects
}

```

### 2. 상태가 변한 경우
- 뷰의 `.send()` 코드를 `DispatchQueue.main.async` 블록 내에 위치시켜 뷰 상태가 완전히 변경된 이후의 값을 적용하도록 처리
- Store 프로토콜은 `MainActor`에서 동작하기에 뷰의 상태를 항상 최신으로 가져올 것으로 예상하였지만, 의외의 결과
```swift
Button {
    DispatchQueue.main.async {
        viewModel.send(.tapTodoKind(kind))
    }
} label {
    // ...
}
```