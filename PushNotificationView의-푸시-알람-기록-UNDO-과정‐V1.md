> [!NOTE]
>본 문서는 `PushNotificationView`와 `PushNotificationViewModel`에 구현된 데이터 삭제 작업 및 실행 취소(Undo) 로직에 대해 설명합니다.

## 1. 문제 상황 (Problem)

푸시 알림 목록에서 알림을 삭제할 때 다음과 같은 사용자 경험 및 기술적 문제가 발생할 수 있습니다.
- **실수로 인한 삭제**: 사용자가 실수로 스와이프하여 중요한 알림을 삭제할 경우, 이를 되돌릴 방법이 즉각적이지 않으면 사용자 경험이 저하됩니다.
- **삭제 시연 지연**: 삭제 버튼 클릭 후 서버 응답을 기다린 뒤 UI를 업데이트하면, 네트워크 상태에 따라 삭제가 느리게 느껴질 수 있습니다.
- **영구 삭제의 위험성**: 서버로 즉시 삭제 요청을 보낼 경우, 데이터를 복구하기 위해 복잡한 백엔드 로직이 필요하게 됩니다.


## 2. 문제 원인 분석 (Analysis)
- **파괴적 작업의 즉시성**: 기존의 삭제 방식은 사용자의 의도를 확정적인 것으로 간주하고 즉시 데이터를 파괴(Permanent Delete)합니다.
- **UI-데이터 동기화 방식**: UI가 데이터 저장소(Local/Remote)의 상태에 직접 종속되어 있어, 저장소 변경 전까지 UI를 변경하지 못하는 제약이 있었습니다.

## 3. 해결 방안 (Solution)
**낙관적 업데이트(Optimistic Update)** 와 **지연된 확정(Deferred Execution)** 전략을 결합하여 문제를 해결했습니다.

### 3.1 낙관적 업데이트 (Optimistic UI)

- 사용자가 삭제 액션을 취하면 곧바로 UI에서 해당 항목을 제거합니다.

- 서버 요청 결과를 기다리지 않고 즉시 반응하므로 사용자는 앱이 매우 빠르다고 느낍니다.

  

### 3.2 실행 취소(Undo) 메커니즘

- 삭제된 데이터를 즉시 버리지 않고 `ViewModel`의 `state.pendingTask`에 임시 보관합니다.

- 삭제와 동시에 하단에 "실행 취소" 버튼이 포함된 토스트(Toast) 메시지를 5초간 노출합니다.

  

### 3.3 지연된 확정 (Deferred Permanent Delete)

- 토스트 메시지가 노출되는 5초 동안 실제 서버 삭제 요청을 보류합니다.

- 5초가 지나 토스트가 사라지는 시점(`onDismiss`)에 `confirmDelete` 액션을 호출하여 실제 서버 삭제를 실행합니다.

  

## 4. 상세 구현 로직

  

### PushNotificationViewModel (State & Action)

`ViewModel`은 삭제 상태를 관리하기 위해 `pendingTask`를 사용합니다.

  

```swift

struct State {

var notifications: [PushNotification] = []

var pendingTask: (PushNotification, Int)? // 삭제된 항목과 원래 인덱스 저장

// ... 기타 상태

}

  

enum Action {

case deleteNotification(PushNotification) // 삭제 시작 (UI 제거 + pendingTask 저장)

case undoDelete // 실행 취소 (UI 다시 삽입)

case confirmDelete // 영구 삭제 (서버 요청 실행)

}

```

  

### 삭제 프로세스 (Delete Flow)

1. **`.deleteNotification`**: 알림의 인덱스를 찾아 `pendingTask`에 저장하고, `notifications` 배열에서 즉시 제거합니다.

2. **UI 업데이트**: 유저는 항목이 사라지는 것과 동시에 "실행 취소" 토스트를 봅니다.

3. **사용자 선택**:

- **"실행 취소" 클릭**: `pendingTask`의 정보를 이용해 데이터를 원래 위치에 다시 삽입합니다. 서버 요청은 발생하지 않습니다.

- **대기/무시 (5초)**: 토스트가 사라지면 `.confirmDelete`가 호출됩니다. 이때 비로소 `DeletePushNotificationUseCase`가 실행되어 서버에서 데이터가 삭제됩니다.

  

## 5. 기대 효과

- **사용자 심리적 안정감**: 실수하더라도 5초 이내에 되돌릴 수 있다는 안전판을 제공합니다.

- **성능 최적화**: 실제 데이터 삭제는 지연 처리되지만, 사용자는 즉각적인 피드백을 받아 쾌적한 UX를 경험합니다.

- **백엔드 단순화**: 서버 측에 복잡한 복구 로직을 둘 필요 없이 프론트엔드에서 실수 방지 로직을 완결성 있게 처리합니다.