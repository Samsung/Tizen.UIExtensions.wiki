## GraphicsView
 * [Maui.Graphics.Controls](https://github.com/dotnet/Microsoft.Maui.Graphics.Controls/tree/xamarin-forms/src/GraphicsControls/Controls)의 구현 코드를 활용한 Vector drawing 방식의 Controls
### 구현된 View
 * ActivityIndicator
 * Button
 * CheckBox
 * Editor
 * Entry
 * ProgressBar
 * Slider
 * Switch

![graphicsView](https://user-images.githubusercontent.com/1029155/124566129-baba9380-de7d-11eb-9fb1-05c4a1fb2071.gif)

### 미 구현된 기능
 * Control State (Enable/Disable/Focused/Selected)에 따른 Looks 변경 X
 * Key이벤트 처리 및 Focus관리 X
 * Accessibility
 * RTL/LTR 대응 X
 * Theme 기능 X

### 이슈
 * 초기 랜더링 지연 발생
![render-issue2](https://user-images.githubusercontent.com/1029155/124567364-e5f1b280-de7e-11eb-8cb9-3a56fff8ac48.gif)


