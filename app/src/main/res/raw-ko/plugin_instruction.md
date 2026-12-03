ImGui 플러그인은 Dear ImGui 즉시 모드 UI 를 AutoJs6 스크립트에 제공합니다. 스크립트는 전역 객체 `imgui` 를 통해 플로팅 창, AutoJs6 의 현재 화면 또는 전체 화면 레이어에 위젯을 그릴 수 있으며, 디버그 패널, 매개변수 조정, 상태 표시 같은 가벼운 화면에 적합합니다.

### 시작하기

1. AutoJs6 플러그인 센터에서 이 플러그인이 활성화되어 있는지 확인합니다.
2. 스크립트에서 `imgui.runExample("widget-overview")` 를 실행해 내장 예제를 엽니다. 처음 플로팅 창을 열 때는 안내에 따라 AutoJs6 에 플로팅 창 권한을 부여하세요.
3. 아래 예제를 참고하여 `imgui.createWindow` 로 자신만의 창을 작성합니다.

### 주요 기능

- **세 가지 창**: 플로팅 창 (`launchFloaty`), AutoJs6 현재 화면에 전체 화면으로 그리기 (`launch`), Shizuku 또는 Root 로 시작하는 특권 레이어 (`launchPrivileged`).
- **위젯**: 버튼, 슬라이더, 입력란, 테이블 등 60 종 이상의 위젯과 메뉴, 팝업, 툴팁. `withWindow`, `withTable` 같은 도우미가 시작과 끝 호출을 짝지어 줍니다.
- **기성 컴포넌트**: 로그 창 (`logWindow`), 토스트 (`toast`), Promise 를 반환하는 대화 상자 (`alert`, `confirm` 등), 프레임 속도 패널, 데이터 테이블.
- **외관**: 내장 테마 (`Themes`) 와 외관 프리셋 (`Appearance`). TTF 또는 OTF 글꼴을 불러올 수 있으며, 자주 쓰는 간체 중국어 글리프와 Material 아이콘이 내장되어 있습니다.
- **이미지와 그리기**: `createTexture` 로 이미지나 스크린샷을 텍스처로 표시하고, 그리기 목록으로 선, 도형, 텍스트, 이미지를 그립니다.
- **세션 제어**: 실행 중에 터치 통과, 투명도, 화면 캡처 방지를 전환하고, 미니 플로팅 볼로 접고, 창 배치를 저장하거나 창을 이미지로 캡처할 수 있습니다.
- **내장 예제**: 실행 가능한 예제 10 개가 있으며, `imgui.listExamples()` 로 목록을, `imgui.getExampleSource(name)` 로 소스를 볼 수 있습니다.

### 스크립트에서 사용하기

다음 스크립트는 토글, 슬라이더, 버튼이 있는 플로팅 창을 엽니다. 렌더 콜백은 프레임마다 한 번 호출되고 위젯은 프레임마다 다시 그려지며, 유지할 값은 `imgui.ref` 로 만듭니다:

```js
let enabled = imgui.ref(true);
let volume = imgui.ref(0.5);

imgui.createWindow(function (ui, session) {
    ui.withWindow("Panel", null, ui.WindowFlags.NoCollapse, function () {
        ui.text("Dear ImGui " + ui.version());
        ui.toggle("Enabled", enabled);
        ui.sliderFloat("Volume", volume, 0, 1, "%.2f");
        if (ui.button("Close")) {
            session.close();
        }
    });
}, { width: 320, height: 220, theme: imgui.Themes.ModernDark });
```

내장 예제 목록을 출력하고 그중 하나를 엽니다 (3 초 후 자동으로 닫힘):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- `createWindow` 옵션의 크기와 위치 단위는 dp 이고, 프레임 안의 좌표와 크기 단위는 px 이며 `ui.dp()` 와 `ui.px()` 로 변환합니다.
- AutoJs6 에서는 한 번에 하나의 세션만 실행되며 새 세션은 이전 세션을 닫습니다. 하나의 세션에서 여러 루트 창을 제출할 수 있습니다.
- `imgui` 는 Rhino 스크립트에서만 사용할 수 있습니다. Node.js 와 Bun 스크립트는 `engines.execScript` 로 창을 여는 Rhino 스크립트를 시작하고 `events.broadcast` 로 통신할 수 있습니다.

### 요구 사항

- Android 7.0 이상, AutoJs6 6.8.0 이상, OpenGL ES 3.0 을 지원하는 기기.
- 플로팅 창에는 AutoJs6 의 플로팅 창 권한이 필요합니다. 특권 레이어에는 AutoJs6 에서 Shizuku 또는 Root 를 설정해 두어야 하며 플로팅 창 권한은 필요하지 않습니다.

### 자주 묻는 질문

**일부 문자가 `?` 로 표시되는 이유**

내장 글꼴에는 자주 쓰는 간체 중국어, 가나, CJK 문장 부호만 들어 있어 번체 전용 한자, 드문 한자, 한글은 `?` 로 표시됩니다. `createWindow` 옵션에 `systemCjkFont: true` 를 전달하면 시스템이 없는 문자를 그리며, `fontPath` 로 TTF 또는 OTF 글꼴을 불러올 수도 있습니다.

**새 창을 열면 기존 창이 닫히는 이유**

AutoJs6 에서는 ImGui 세션을 한 번에 하나만 실행할 수 있으며, 새 세션은 다른 스크립트의 세션을 포함해 이전 세션을 닫습니다. 여러 패널이 필요하면 한 세션의 렌더 콜백에서 `withWindow` 로 여러 루트 창을 제출하세요.

전체 API 는 [AutoJs6 문서 > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui) 를, 기타 정보는 [프로젝트 홈페이지](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui) 를 참고하세요.
