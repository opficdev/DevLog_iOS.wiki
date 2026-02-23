> [!NOTE]
> 본 문서는 iOS 17 이하일 때, `sheet`, `fullScreenCover` 등의 모달의 `isPresented` 플래그가 동시에 변경되었을 때 생기는 문제에 대해 해결방법을 작성한 문서입니다

## 1. 문제 상황
- iOS 16, 17에서 `sheet`와 `fullScreenCover`를 관리하는 `isPresented` 파라미터 상태를 동시에 변경함
- `fullScreenCover`에 떴어야 할 `TodoEditorView`가 `sheet`에서 뜨는 문제 발생 (영상 참고)

<table>
<tr>
<td><video src="https://github.com/user-attachments/assets/12553d2f-52a8-41e9-b923-6d3d01e8b28c" />
<td><video src="https://github.com/user-attachments/assets/f86d42b9-e57d-4a22-915c-43f524a9b3e2" />
</tr>
<tr>
<td align="center">iOS 16, 17
<td align="center">iOS 18
</tr>
</table>



