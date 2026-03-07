> [!NOTE]
> 이 문서는 ProfileView에 있는 히트맵을 se와 같은 화면이 작은 기기에 대해 대응한 스토리를 작성한 문서입니다.

## 배경

프로필 화면의 분기별 활동 히트맵은 한 줄에 3개월을 나란히 보여준다.  
초기 구현은 `MonthCompactHeatmapView` 내부에 셀 크기와 간격이 하드코딩되어 있었다.

이 구조는 기기 폭이 달라질 때 두 가지 문제가 있었다.

- 셀은 같은 크기인데 월 사이 간격만 커지거나 작아져서 화면마다 인상이 달라졌다.
- 좁은 화면에서는 마지막 월이 밀리거나 텍스트가 잘리는 식의 레이아웃 문제가 생길 가능성이 컸다.

문제의 출발점은 다음과 같았다.

```swift
private let cellSize: CGFloat = 16
private let cellSpacing: CGFloat = 4
```

즉, 히트맵이 실제로 배치되는 폭을 기준으로 셀을 계산하지 않고 있었다.

## 1차 정리: 공통 레이아웃 계산으로 이동

첫 단계는 하드코딩된 값을 한 곳으로 모으는 것이었다.

- 셀 크기
- 셀 간격
- 월 간격
- 월 제목과 요일 라벨의 상단 정렬 기준

이 값들을 `ProfileHeatmapLayout`으로 묶었다.  
핵심 아이디어는 분기 전체의 주차 수를 합쳐서, 현재 화면에서 쓸 수 있는 폭 안에 들어오도록 `cellSize`를 계산하는 것이었다.

사용한 계산식은 아래와 같다.

```swift
let fixedWidth = monthSpacing * CGFloat(monthCount - 1)
    + cellSpacing * CGFloat(totalColumnSpacings)
cellSize = max(0, availableWidth - fixedWidth) / CGFloat(totalColumns + 1)
```

여기서 `+ 1`은 요일 라벨이 차지하는 한 칸을 의미한다.

이 단계의 효과는 분명했다.

- 기기 폭이 넓어도 월 간격이 과하게 벌어지지 않는다.
- 기기 폭이 좁아지면 셀 크기가 줄면서 전체 레이아웃이 같이 축소된다.

## 2차 정리: 폭 계산 위치 결정

다음 고민은 `availableWidth`를 어디에서 계산할지였다.

고려한 선택지는 두 가지였다.

- 상위 뷰(`ProfileView`)에서 계산해 내려주기
- `ProfileHeatmapView` 안에서 `sceneWidth`와 safe area를 직접 읽어 계산하기

처음에는 상위 뷰에서 계산해서 내려주는 방식으로 갔다.  
이 방식은 child view가 부모 패딩 구조를 몰라도 된다는 장점이 있다.

하지만 최종적으로는 `ProfileHeatmapView` 내부 계산으로 정리했다.  
이 화면은 배치 구조가 고정되어 있었고, prop drilling 없이 뷰 내부에서 바로 문맥을 읽는 편이 더 단순했다.

최종 계산은 아래처럼 정리됐다.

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

## 3차 수정: 요일 라벨과 첫 번째 격자 사이 간격 제거

사용자 요구사항 중 하나는 `월 / 수 / 금` 라벨과 첫 번째 격자 사이의 공간을 없애는 것이었다.

처음 구조에서는 요일 라벨 뒤에 패딩이 있었고, 월 묶음도 같은 `HStack` 안에서 spacing으로 배치되어 있었다.  
그래서 라벨과 첫 번째 월 사이에 의도하지 않은 여백이 생겼다.

이 문제를 없애기 위해 다음 방향으로 바꿨다.

- 바깥 `HStack`의 spacing을 `0`으로 둔다.
- 월 3개는 안쪽 `HStack`에서만 `monthSpacing`을 사용한다.

원하는 구조는 아래와 같았다.

```swift
HStack(alignment: .top, spacing: 0) {
    weekdayLabel(layout: layout)

    HStack(alignment: .top, spacing: layout.monthSpacing) {
        ...
    }
}
```

## 발생한 회귀: 세 번째 월 제목의 `"월"`만 사라짐

라벨과 첫 번째 격자 사이 공간을 줄이는 과정에서 회귀가 생겼다.

관찰된 현상은 다음과 같았다.

- 각 분기의 세 번째 월만 문제를 보였다.
- 그리드는 보이는데 월 제목의 마지막 글자 `"월"`만 보이지 않았다.
- 예를 들어 `3월`은 `3`, `12월`은 `12`처럼 보였다.

이 현상은 단순히 "폭이 부족하다"가 아니라, **그리드는 고정 크기라 유지되고 텍스트만 압축/잘림 대상이 되었다**는 신호였다.

문제의 구조는 아래와 같았다.

```swift
HStack(alignment: .top, spacing: 0) {
    weekdayLabel(layout: layout)
    Spacer()
    HStack(alignment: .top, spacing: layout.monthSpacing) {
        ...
    }
}
```

그리고 동시에 요일 라벨은 폭 없이 높이만 잡혀 있었다.

```swift
Text(label)
    .frame(height: layout.cellSize, alignment: .leading)
```

이 조합 때문에 레이아웃 계산과 실제 배치가 어긋났다.

- 계산식은 `totalColumns + 1`로 요일 라벨 1칸을 이미 예약하고 있었다.
- 그런데 실제 요일 라벨은 `width`가 없어서 예약한 한 칸만큼 폭을 쓰지 않았다.
- 남는 폭은 `Spacer()`가 가져갔다.
- 월 3개 묶음은 오른쪽으로 밀렸고, 마지막 월 제목만 오른쪽 경계에서 잘렸다.
- 그리드는 셀 프레임이 고정이라 남고, 텍스트만 잘렸다.

즉, 세 번째 월이 안 보인 것이 아니라 **세 번째 월 제목의 텍스트만 clipping/truncation 대상이 된 것**이었다.

## 최종 해결

최종 수정은 두 가지다.

### 1. `Spacer()` 제거

요일 라벨과 월 묶음을 같은 흐름 안에 붙여 놓고, 월들 사이 간격은 안쪽 `HStack`에서만 관리했다.

```swift
HStack(alignment: .top, spacing: 0) {
    weekdayLabel(layout: layout)
    HStack(alignment: .top, spacing: layout.monthSpacing) {
        ...
    }
}
```

이렇게 하면 월 묶음이 오른쪽으로 밀리지 않는다.

### 2. 요일 라벨 폭을 다시 명시

사용자 요청대로 요일 라벨은 오른쪽 정렬이 아니라 왼쪽 정렬을 유지했다.  
대신 `width`를 `layout.cellSize`로 고정해서 계산식과 실제 렌더링 폭을 맞췄다.

```swift
Text(label)
    .frame(
        width: layout.cellSize,
        height: layout.cellSize,
        alignment: .leading
    )
```

빈 칸도 같은 폭을 사용하도록 맞췄다.

```swift
Color.clear
    .frame(
        width: layout.cellSize,
        height: layout.cellSize
    )
```

이 조합으로 얻은 결과는 다음과 같다.

- 요일 라벨과 첫 번째 격자 사이 불필요한 간격 제거
- 요일 라벨은 기존 의도대로 왼쪽 정렬 유지
- 월 3개 묶음이 오른쪽으로 밀리지 않음
- 세 번째 월 제목의 `"월"` 잘림 현상 제거

## 근거

최종 판단의 근거는 아래와 같다.

- 그리드는 보이는데 제목 텍스트만 잘렸다는 점
  - 고정 프레임을 가진 그리드보다, 가변 폭인 텍스트가 압축 대상이 되었음을 의미한다.
- 계산식은 라벨 1칸을 예약하는데 실제 라벨은 폭을 쓰지 않았다는 점
  - 예약 폭과 실제 폭이 다르면 남는 공간이 생기고, `Spacer()`가 이를 흡수한다.
- 마지막 월만 문제였다는 점
  - 오른쪽으로 밀린 월 묶음의 끝에서 가장 먼저 clipping이 발생한 것이다.