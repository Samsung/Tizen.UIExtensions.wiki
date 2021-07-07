## GraphicsView
 * [Maui.Graphics.Controls](https://github.com/dotnet/Microsoft.Maui.Graphics.Controls/tree/xamarin-forms/src/GraphicsControls/Controls)의 구현 코드를 활용한 Drawn Controls. 
    * The controls are drawn getting a pixel perfect option to adjust in the same way on all the platforms.
    * 현재는 Material Design으로 구현되어있음.
    * Entry/Editor와 같이 플랫폼 기능을 사용해야 하는 Control은 내부적으로 native control을 사용하고 Look & feel만 그리는 하이브리브 방식을 지원.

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

### 구현이 필요한 Feature
 * Control State (Enable/Disable/Focused/Selected)에 따른 Looks 변경 ❌
 * Key이벤트 처리 및 Focus관리 ❌
 * Accessibility ❌
 * RTL/LTR 대응 ❌
 * Theme 기능 ❌
 * 사용자 Customize ❌ 
    * Color변경은 가능하지만, Shape를 변경하는 정도의 Customize는 View에 대한 전체 Drawing코드를 작성해야 하는 수준으로 작업량이 많아짐

### 이슈
 * 초기 랜더링 지연 발생 (NUI only)

![render-issue2](https://user-images.githubusercontent.com/1029155/124567364-e5f1b280-de7e-11eb-8cb9-3a56fff8ac48.gif)

 * Native의 GL Texture 랜더링 기능의 안정화 ❌
 * TV디바이스 대응이 안됨 - 포커스 관리 및 Key이벤트 처리


### 장점
 * 플랫폼 릴리즈와 상관 없이 업데이트 가능하다
 * 이슈 대응이 빠르다
 * 원하는 기능 추가가 가능하다.