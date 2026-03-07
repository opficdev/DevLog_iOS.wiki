> [!NOTE]
> 이 문서는 ProfileView에 있는 히트맵을 se와 같은 화면이 작은 기기에 대해 대응한 스토리를 작성한 문서입니다.<br>
> [해결 PR](https://github.com/opficdev/SwiftUI_DevLog/pull/209)

## 개선 형태
<table>
<tr>
<td>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/5f1514e5-bba5-4873-9a13-1c85e4724184" />
<td>
<img width="400" alt="image" src="https://github.com/user-attachments/assets/2c6efe6b-2550-4ba3-9c1d-075da704f898" />
</tr>
<tr>
<td align="center">개선 전
<td align="center">개선 후
</tr>

</table>

## 문제 상황

프로필 화면의 분기별 활동 히트맵이 **고정된 셀 크기**에 의존하고 있었고, 그래서 `iPhone SE` 같은 작은 기기에서 자연스럽게 줄어들지 못했다.

초기 구현은 사실상 아래와 같은 상태였다.

```swift
private let cellSize: CGFloat = 16
private let cellSpacing: CGFloat = 4
```

이 구조의 문제는 명확했다.

- 셀은 항상 16pt라서 화면 폭이 줄어들어도 같이 줄지 않는다.
- 월 3개를 한 줄에 보여주는 구조에서 작은 기기는 마지막 월이 밀리거나 텍스트가 잘릴 위험이 크다.
- 큰 기기에서는 반대로 `Spacer()` 때문에 월 사이 간격만 과하게 벌어져서 화면마다 UI 인상이 달라진다.

즉, 핵심 문제는 `히트맵이 실제로 배치되는 폭`을 기준으로 레이아웃을 계산하지 않았다는 점이다.

## 목표

해결 목표는 두 가지였다.

- 작은 기기에서도 3개월 히트맵이 한 화면 안에 안정적으로 들어오게 만들기
- 큰 기기와 작은 기기에서 모두 비슷한 레이아웃 리듬을 유지하기

정리하면, `고정 크기 UI`를 `폭 기반 반응형 UI`로 바꾸는 작업이었다.

## 첫 번째 해결 방향: 셀 크기를 화면 폭 기준으로 계산

여기서 첫 선택지는 두 가지였다.

- 상위 뷰에서 실제 사용 가능 폭을 계산해서 내려주기
- `ProfileHeatmapView` 안에서 `sceneWidth`와 safe area를 직접 읽어서 계산하기
> `screenWidth`는 View 확장으로 구현해둔 계산 속성

처음에는 부모에서 계산해서 child로 넘기는 방식도 시도했다.  
이 방식은 child가 부모 패딩 구조를 몰라도 된다는 장점이 있었다.

하지만 최종적으로는 `ProfileHeatmapView` 내부에서 직접 계산하는 형태로 정리했다.  
이 화면은 `ProfileView` 안에서 고정된 패딩 구조로 사용되고 있었고, prop drilling 없이 내부에서 문맥을 읽는 쪽이 더 단순했다.

최종적으로 사용한 폭 계산은 아래와 같다.

```swift
private var availableWidth: CGFloat {
    let horizontalPadding: CGFloat = 16 + 12
    return max(
        0,
        sceneWidth
            - safeAreaInsets.leading
            - safeAreaInsets.trailing
            - (horizontalPadding * 2)
    )
}
```

여기서 `16`은 `ProfileView`의 가로 패딩, `12`는 히트맵 카드 내부 패딩이다.  
즉, 전체 screen width를 그대로 쓰지 않고 **실제 히트맵이 차지할 수 있는 폭**으로 변환한 것이다.

## 두 번째 해결 방향: 하드코딩을 공통 레이아웃 계산으로 이동

다음 단계는 `cellSize = 16` 같은 값을 흩어 두지 않고 한 계산식으로 묶는 것이었다.

여기서 묶은 값은 아래와 같다.

- 셀 크기
- 셀 간격
- 월 간격
- 월 제목과 요일 라벨의 정렬 기준

이를 위해 `ProfileHeatmapLayout`을 만들고, 분기 전체의 주차 수를 기준으로 셀 크기를 계산했다.

```swift
let fixedWidth = monthSpacing * CGFloat(monthCount - 1)
    + cellSpacing * CGFloat(totalColumnSpacings)
cellSize = max(0, availableWidth - fixedWidth) / CGFloat(totalColumns + 1)
```

이 계산식에서 `+ 1`은 요일 라벨이 차지하는 한 칸을 의미한다.

이 단계에서 얻은 효과는 분명했다.

- 작은 기기에서는 셀 크기가 줄어들어 마지막 월까지 들어올 수 있다.
- 큰 기기에서도 월 간격만 비정상적으로 커지지 않는다.
- 요일 라벨과 셀, 월 제목이 하나의 기준값으로 움직이기 시작한다.

즉, 이 시점에 이미 **SE 같은 작은 기기 대응의 핵심 문제**는 해결 방향이 잡혔다.

## 중간 이슈: 요일 라벨과 첫 번째 격자 사이 간격
  
`월 / 수 / 금` 라벨과 첫 번째 격자 사이의 공간이 보여서, 그 부분도 붙이고 싶었다.

이건 본질 문제는 아니었다.  
핵심 반응형 대응은 이미 셀 크기 계산에서 해결하고 있었고, 이 이슈는 그 다음 단계의 **미세 조정**이었다.

여기서 의도한 구조는 이랬다.

- 요일 라벨과 첫 번째 월 사이 간격은 `0`
- 대신 월 3개 사이 간격만 따로 유지

그래서 바깥 `HStack`은 `spacing: 0`, 안쪽 월 묶음만 `monthSpacing`을 주는 형태로 정리했다.

## 여기서 생긴 회귀: 세 번째 월 제목의 `"월"`만 안 보임

이 미세 조정 과정에서 회귀가 생겼다.

관찰된 증상은 아래와 같았다.

- 각 분기의 세 번째 월만 문제를 보였다.
- 그리드는 정상적으로 보인다.
- 그런데 월 제목의 마지막 글자 `"월"`만 잘린다.

이 증상은 중요한 힌트였다.  
그리드가 안 보인 게 아니라 제목 텍스트만 잘렸다는 건, **고정 크기인 셀은 남고 텍스트만 압축/클리핑 대상이 되었다**는 뜻이다.

문제의 직접 원인은 두 가지가 동시에 있었기 때문이다.

### 1. 월 묶음을 오른쪽으로 미는 `Spacer()`

```swift
HStack(alignment: .top, spacing: 0) {
    weekdayLabel(layout: layout)
    Spacer()
    HStack(alignment: .top, spacing: layout.monthSpacing) {
        ...
    }
}
```

이 구조에서는 남는 폭이 있으면 월 3개 묶음이 오른쪽으로 밀린다.

### 2. 요일 라벨 폭이 계산식과 실제 렌더링에서 달라짐

계산식은 `totalColumns + 1`로 요일 라벨 1칸을 이미 예약하고 있었다.  
그런데 실제 요일 라벨은 폭 없이 높이만 잡고 있었다.

```swift
Text(label)
    .frame(height: layout.cellSize, alignment: .leading)
```

이렇게 되면 계산상으로는 라벨 1칸을 차지하는데, 실제 렌더링 폭은 그보다 더 좁아진다.

그 결과는 이랬다.

- 계산식이 생각한 것보다 실제 라벨 폭이 더 작다.
- 남는 공간은 `Spacer()`가 가져간다.
- 월 3개 묶음은 오른쪽으로 이동한다.
- 마지막 월 제목이 컨테이너의 오른쪽 경계에서 가장 먼저 잘린다.
- 그리드는 셀 프레임이 고정이라 남고, 텍스트 `"월"`만 사라진다.

즉, `Spacer()` 이슈는 전체 스토리의 출발점이 아니라,  
**작은 기기 대응을 위해 반응형 레이아웃으로 바꾼 뒤 생긴 사이드 이펙트**였다.

## 최종 해결

최종적으로는 아래 두 가지로 정리됐다.

### 1. `Spacer()` 제거

월 3개 묶음을 오른쪽으로 밀지 않도록 바깥 `HStack`에서 `Spacer()`를 제거했다.

```swift
HStack(alignment: .top, spacing: 0) {
    weekdayLabel(layout: layout)
    HStack(alignment: .top, spacing: layout.monthSpacing) {
        ...
    }
}
```

### 2. 요일 라벨은 왼쪽 정렬을 유지하되, 폭을 다시 명시

사용자 의도는 요일 라벨을 오른쪽 정렬하는 것이 아니라,  
왼쪽 정렬 상태에서 세로 정렬감이 맞도록 두는 것이었다.

그래서 정렬은 유지하고, 폭만 다시 `layout.cellSize`로 명시했다.

```swift
Text(label)
    .frame(
        width: layout.cellSize,
        height: layout.cellSize,
        alignment: .leading
    )
```

빈 칸도 같은 폭을 쓰도록 맞췄다.

```swift
Color.clear
    .frame(
        width: layout.cellSize,
        height: layout.cellSize
    )
```

이렇게 해서 두 가지를 동시에 만족시켰다.

- 작은 기기에서도 반응형으로 줄어드는 히트맵
- 요일 라벨은 왼쪽 정렬 유지
- 요일 라벨과 첫 격자 사이 불필요한 간격 제거
- 세 번째 월 제목 `"월"` 잘림 해결

## 결론

이 작업의 메인 스토리는 `Spacer()`가 아니다.  
메인 스토리는 아래 흐름이다.

1. `MonthCompactHeatmapView`가 셀 크기를 하드코딩하고 있었다.
2. 그래서 `iPhone SE` 같은 작은 기기에서 분기 히트맵이 안정적으로 대응하지 못했다.
3. 이를 해결하기 위해 화면 폭 기반의 공통 레이아웃 계산으로 옮겼다.
4. 그 과정에서 라벨 간격을 다듬다가 `Spacer()` 사이드 이펙트가 생겼다.
5. 마지막으로 `Spacer()`를 제거하고 라벨 폭을 명시해서 해결했다.

즉, 문제의 본질은 처음부터 끝까지 **작은 기기 대응을 위한 반응형 레이아웃 전환**이었다.