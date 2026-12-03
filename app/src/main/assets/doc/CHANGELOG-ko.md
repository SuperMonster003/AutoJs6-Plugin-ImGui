******

### 릴리스 기록

******

# v1.18.3

###### 2026/12/03

* `개선` 플러그인 센터의 사용 설명을 시작하기, 주요 기능, 스크립트에서 사용하기, 요구 사항, 자주 묻는 질문의 다섯 부분으로 다시 작성함
* `개선` autojs6.com으로 연결되던 링크를 GitHub 주소로 변경함 (해당 도메인은 2027년 3월에 만료됨)

# v1.18.2

###### 2026/11/18

* `개선` 플러그인 아이콘을 투명 배경의 단색 그림으로 새로 디자인하여 밝은 테마와 어두운 테마 모두에서 잘 보이도록 함

# v1.18.1

###### 2026/11/02

* `수정` session.on: createWindow가 반환된 뒤에 등록한 ready 리스너는 이벤트를 받지 못했습니다. 창은 보통 반환되기 전에 준비가 끝나기 때문입니다. 이제 이런 리스너도 이벤트를 한 번 받습니다
* `수정` session.once: 리스너가 두 번째 인수 session을 받지 못했습니다. 이제 session.on과 같이 (event, session)을 받습니다

# v1.18.0

###### 2026/11/01

* `기능` setNextWindowFocus() 와 setNextWindowCollapsed(collapsed, condition) 로 스크립트가 세션 안의 창에 포커스를 주거나 창을 접을 수 있습니다. 다음 begin 또는 withWindow 에 적용됩니다. 예제 multi-window 에 각각의 버튼을 추가했습니다
* `수정` dataTable: 열의 render 함수는 문서에 있었지만 호출되지 않았습니다. 이제 해당 열의 셀을 그립니다
* `수정` launchPrivileged: Android 12 이상에서 임시 입력 상자와 키보드에 터치가 전달되지 않았고, 상자 바깥을 터치해도 닫히지 않았습니다. 이제 상자가 열려 있는 동안 특권 레이어를 숨깁니다
* `개선` imgui.d.ts 가 API 를 정확하게 설명합니다: 모든 멤버에 단위와 스레드를 적은 주석이 있고, alert / confirm / singleChoice / multiChoice 에 구체적인 시그니처가 있으며, 세션 이벤트마다 고유한 필드가 있고, 옵션 이름을 잘못 쓰면 TypeScript 가 오류를 냅니다. 효과가 없던 toast 옵션 title 과 background 는 제거했습니다. 포함된 모든 예제가 tsc --strict 를 통과합니다

# v1.17.0

###### 2026/11/01

* `기능` 다중 선택 목록: beginMultiSelect / endMultiSelect / setNextItemSelectionUserData / isItemToggledSelection로 탭, Ctrl+탭, Shift+탭, Ctrl+A, Escape를 사용해 여러 행을 선택할 수 있습니다 (옵션은 MultiSelectFlags). imgui.selectionStorage()가 선택된 행을 보관합니다. listClipper와 함께 쓸 수 있어 Shift 범위가 100000행에 걸칠 수 있고, 한 번도 그려지지 않은 행도 선택됩니다. 휴대폰에는 Ctrl과 Shift 키가 없으므로 large-list 예제는 이 키를 누른 상태로 유지하는 체크박스 두 개를 보여 줍니다. 자세한 내용은 docs/LIMITS.md를 참고하세요.
* `기능` 새 예제 multi-window와 새 안내서 docs/MULTI-WINDOW.md: 한 세션에 여러 패널을 표시하고, 각 패널은 자체 위치, 접기 화살표, 닫기 버튼을 가지며, 탭한 창이 맨 앞으로 옵니다. 세션은 한 번에 하나(Surface 하나)만 있을 수 있으므로 "다중 창"은 항상 한 세션 안의 창을 뜻하며 여러 개의 플로팅 창이 아닙니다.
* `수정` 기본 TouchMode.Auto 오버레이 창에서 터치가 손가락보다 상태 표시줄 높이만큼 아래에 전달되어, 창 위쪽의 컨트롤이 반응하지 않을 수 있었고 제목 표시줄을 끌 수 없었습니다

# v1.16.0

###### 2026/10/31

* `기능` session.capture(options)는 창의 이미지를 캡처하여 images 모듈에서 쓸 수 있는 이미지를 반환합니다. 예: images.save(session.capture(), path). options.region으로 창의 일부를 dp 단위로 지정할 수 있습니다. 권한 모드의 창은 두 프레임 사이에서만 캡처할 수 있습니다. 예: setTimeout(fn, 0) 안에서 호출
* `기능` createWindow({systemCjkFont: true})는 기기에 있는 모든 CJK 문자를 표시합니다. 내장 글꼴에 없는 龘 같은 희귀 문자도 표시됩니다. 각 문자는 처음 사용할 때 Android가 그리므로 추가 메모리가 거의 필요하지 않습니다. 내장 글꼴의 범위는 docs/LIMITS.md에서 확인할 수 있습니다
* `기능` createWindow({pinchZoom: true})를 사용하면 두 손가락 핀치로 글자 크기를 0.5배에서 3배까지 바꿀 수 있습니다. 두 손가락을 같은 방향으로 움직이면 이전처럼 스크롤됩니다. 배율은 session.fontScale로 읽고 session.setFontScale(scale)로 설정하며, 새 fontScaleChanged 이벤트로 변경을 받습니다. widget-overview 예제에서 확인할 수 있습니다
* `기능` 권한 모드의 텍스트 입력: inputText를 누르면 AutoJs6의 작은 입력 상자와 키보드가 열립니다 (AutoJs6의 오버레이 권한 필요). OK 버튼, 키보드의 완료 키 또는 다른 곳을 누르면 글자가 입력란의 커서 위치에 들어갑니다. 입력란에 이미 있는 글자는 상자에서 편집할 수 없습니다
* `개선` 창이 실행 중에 화면 크기 (밀도)와 시스템 글꼴 크기의 변경을 따라갑니다. 글자와 컨트롤은 새 크기가 되고 창의 dp 크기는 그대로입니다. configurationChanged에 density, oldDensity, fontScale, oldFontScale 필드를 추가했습니다. imgui.launch의 전체 화면 창은 닫힙니다 (session.closeReason은 "configuration-changed"). Android가 해당 Activity를 다시 만들기 때문입니다

# v1.15.0

###### 2026/10/30

* `기능` 키보드 조회: isKeyDown / isKeyPressed / isKeyReleased / getKeyPressedAmount / getKeyName / isKeyChordPressed 와 단축키 shortcut, setNextItemShortcut 을 추가했습니다. 키 조합은 ui.Mod.Ctrl | ui.Key.S 처럼 씁니다. Key 상수는 이제 키보드 전체를 포함합니다: A 부터 Z, Digit0 부터 Digit9, F1 부터 F24, 숫자 키패드 등
* `기능` 클립보드: getClipboardText / setClipboardText 는 호스트의 getClip / setClip 과 같은 Android 클립보드를 사용하며, 입력란의 Ctrl+C / Ctrl+V 도 마찬가지입니다. Android 10 부터는 입력 포커스를 가진 앱만 클립보드를 읽을 수 있습니다. 플로팅 창에 미치는 영향은 docs/LIMITS.md 를 참고하세요
* `기능` 드래그 앤 드롭: beginDragDropSource / setDragDropPayload / beginDragDropTarget / acceptDragDropPayload 와 도우미 함수 withDragDropSource / withDragDropTarget 으로 항목을 다른 항목으로 끌어다 놓을 수 있습니다 (옵션은 DragDropFlags). 페이로드는 문자열, 숫자 또는 JSON 으로 직렬화할 수 있는 객체이며, 색상 위젯의 색도 끌 수 있습니다. 예제 widget-overview 의 새 섹션을 참고하세요
* `기능` 사용자 정의 그리기: 경로 함수 (pathLineTo / pathArcTo / pathBezierCubicCurveTo / pathStroke / pathFillConvex 등), 드로우 리스트와 창의 pushClipRect / popClipRect, 새 도형 addEllipse, addNgon, addQuad 와 채우기 버전, addBezierQuadratic, addRectFilledMultiColor, addConvexPolyFilled, addConcavePolyFilled, addImageQuad, addImageRounded 를 추가했습니다. 예제 widget-overview 를 참고하세요
* `기능` 터치 시뮬레이션: addMousePosEvent(x, y) 와 addMouseButtonEvent(button, down) 으로 스크립트가 손가락처럼 창을 조작할 수 있어 UI 자동 테스트 등에 쓸 수 있습니다. 좌표는 getMousePos 와 같은 프레임 픽셀이며 createWindow 의 dp 가 아닙니다. 창 아래의 앱에는 영향을 주지 않습니다

# v1.14.0

###### 2026/10/30

* `힌트` 동작 변경: imgui.launch로 연 전체 화면 창은 이제 뒤로 키를 누르면 닫힙니다(session.closeReason은 "back"). 창을 유지하려면 session.on("back", e) 안에서 e.preventDefault()를 호출하세요. 플로팅 창(launchFloaty)은 이전과 같습니다
* `기능` 디버그 도구 창: showMetricsWindow / showDebugLogWindow / showIdStackToolWindow / showStyleEditor / showAboutWindow / showUserGuide(별칭 ShowMetricsWindow 등)로 Dear ImGui 내장 도구를 표시합니다. imgui.bool(true)를 넘기면 닫기 버튼으로 숨길 수 있습니다. widget-overview 예제에 이 창들을 여는 Debug 메뉴가 추가되었습니다
* `기능` 표 정렬: Sortable 플래그가 있는 표에서는 열 머리글을 누르면 정렬이 바뀝니다. tableGetSortSpecs()는 정렬 열과 방향(imgui.SortDirection)을 반환하며 specsDirty는 정렬이 바뀐 프레임에서만 true입니다. tableSetupColumn의 네 번째 인수는 열의 사용자 id입니다. dataTable은 sortable: true로 행을 정렬하고 열의 compare 함수로 순서를 직접 정할 수 있습니다. data-table-demo 예제를 참고하세요
* `기능` 여러 값을 다루는 위젯: dragFloat2 / 3 / 4, dragInt2 / 3 / 4, sliderFloat2 / 3 / 4, sliderInt2 / 3 / 4, inputFloat2 / 3 / 4, inputInt2 / 3 / 4, 최솟값과 최댓값을 편집하는 dragFloatRange2 / dragIntRange2, 각도를 편집하는 sliderAngle(라디안으로 저장하고 도로 표시). 값은 {value: [x, y, z]}, imgui.floats(...) 또는 새 imgui.ints(...)로 넘깁니다. widget-overview 예제의 새 섹션을 참고하세요
* `개선` createWindow({debug: true})일 때 렌더 콜백이 250밀리초를 넘기면 console.warn으로 걸린 시간을 알리고 sleep, 네트워크, 파일 같은 느린 작업을 threads.start로 옮기라고 안내합니다(10초에 최대 한 번). 방법은 docs/THREADING.md에 있습니다

# v1.13.0

###### 2026/10/30

* `힌트` 동작 변경: 배터리를 아끼기 위해 3초 동안 터치나 키 입력이 없으면 창은 초당 10프레임만 그리고, 화면이 꺼지거나 잠겨 있는 동안에는 그리기를 멈춥니다. 다시 터치하면 즉시 정상 프레임 속도로 돌아옵니다. 애니메이션이 있거나 입력 없이 바뀌는 데이터(타이머, 차트, 진행 막대)를 보여 주는 창은 createWindow에 idleFps: 0을 넘기거나 session.setIdleFps(0)을 호출해 정상 프레임 속도를 유지하세요
* `기능` ui.listClipper(itemCount, options, callback)(별칭 ListClipper)는 보이는 행만 그리므로 10만 행 목록도 부드럽게 스크롤됩니다. 새 예제 large-list를 참고하세요
* `기능` 프레임 속도 제어: createWindow 옵션 idleFps / idleDelay, session.setFps / setIdleFps / getFps, 세션 이벤트 idle / active, 필드 idle / paused
* `기능` texture.update(source)는 텍스처의 이미지를 바꾸고 핸들은 그대로 두므로 이를 표시하는 image 호출은 고칠 필요가 없습니다. 크기가 바뀌면 texture.width / height도 따라 바뀝니다. 1초에 두 번 미리보기를 새로 고치는 새 예제 texture-refresh를 참고하세요
* `기능` createTexture와 texture.update는 PNG 또는 JPEG 데이터를 담은 ArrayBuffer나 형식화 배열(Uint8Array 등)도 받습니다
* `기능` statsOverlay는 각 프레임의 작업 시간(화면 갱신 대기를 뺀 그리기 시간)을 표시하고, snapshot()은 이를 workTime으로 반환합니다
* `개선` docs/FRAME-LOOP.md에서 프레임 속도와 절전 방식을, docs/LIMITS.md에서 listClipper의 제한을 설명합니다

# v1.12.0

###### 2026/10/29

* `힌트` 호환되지 않는 변경: 창의 위치와 크기는 모두 dp로 바뀌었습니다. createWindow의 x / y, Session의 x / y / width / height / displayWidth / displayHeight, setPosition / setSize, 이벤트 데이터, 플로팅 버튼의 x / y는 이전에 px였습니다. 프레임 안의 좌표는 계속 px입니다. 스크립트 수정 방법은 docs/MIGRATION-1.12.md를 참고하세요
* `힌트` 호환되지 않는 변경: 인자가 잘못되면(잘못된 타입, NaN, 숫자 문자열, 범위를 벗어난 값) 조용히 변환하거나 잘라 내지 않고 메서드 이름과 인자 이름을 담은 TypeError 또는 RangeError를 던집니다. 예: `imgui.sliderFloat: argument "max" must be a finite number`. fps, alpha, fontSize 같은 창 옵션도 같은 방식으로 검사합니다
* `힌트` 호환되지 않는 변경: Session과 플로팅 버튼의 필드는 읽기 전용이 되었습니다(strict 모드에서 대입하면 예외 발생). 대신 set 메서드를 사용하세요. FloatingButton.setPosition은 더 이상 source 인자를 받지 않으며, 플로팅 버튼 색상에 숫자를 넘기면 Android ARGB가 아니라 다른 imgui 색상과 같은 0xAABBGGRR(colorU32의 반환값)로 해석합니다
* `힌트` 호환되지 않는 변경: 세션 이벤트, 플로팅 버튼 콜백, 대화상자 결과는 Android UI 스레드가 아니라 렌더 콜백과 같은 스크립트 스레드에서 실행됩니다. 자세한 내용은 docs/THREADING.md를 참고하세요
* `기능` imgui.dp() / imgui.px()(별칭 Dp / Px)로 dp와 px를 변환하고, imgui.density로 1 dp당 px 수를 얻을 수 있습니다
* `기능` 색상은 모든 API에서 압축된 정수, [r, g, b, a], {r, g, b, a}, "#rrggbbaa" 중 하나로 지정할 수 있습니다(textColored / pushStyleColor / setStyleColor / colorButton / tableSetBgColor 포함). r, g, b, a를 따로 넘기는 방식도 계속 쓸 수 있습니다
* `기능` 예제 background-task: 작업 스레드가 오래 걸리는 일을 하는 동안에도 창은 계속 그려지며, 진행률 표시와 취소를 제공합니다
* `기능` docs/THREADING.md는 각 콜백이 실행되는 스레드와 오래 걸리는 작업을 백그라운드에서 하는 방법을, docs/MIGRATION-1.12.md는 이 버전에 맞춰 스크립트에서 바꿔야 할 점을 설명합니다
* `수정` 이벤트 콜백과 플로팅 버튼 콜백이 렌더 콜백과 동시에 실행될 수 있고, 그 안에서 sleep을 호출하면 오류가 나던 문제
* `수정` imgui.setTheme을 호출해도 Session.theme이 바뀌지 않던 문제
* `수정` 창을 드래그할 때 moved 이벤트의 source가 drag가 아니라 api로 보고되던 문제
* `개선` 예제가 window.density를 곱하는 대신 ui.dp()를 사용합니다
* `개선` TypeScript 선언에 모든 크기, 위치, 옵션의 단위와 허용 범위를 적고 Session과 플로팅 버튼의 필드를 readonly로 표시했습니다
* `개선` 각 GitHub 릴리스에 내려받은 APK를 검증할 수 있는 SHA256SUMS 파일을 첨부합니다

# v1.11.0

###### 2026/10/29

* `힌트` 활성 창 세션에 의존하는 전역 메서드(setTouchable / setMoreTouch / setGlobalAlpha / setSecure / collapseWindow / expandWindow / addButtonEx / getComponent)는 활성 세션이 없을 때 `imgui.<메서드 이름>: no active session` 오류를 던지도록 바뀌었습니다. getComponent는 이전에 null을 반환했습니다
* `힌트` 그리기 옵션 offset은 더 이상 권장되지 않습니다. 대신 valuesOffset을 사용하세요(offset도 계속 동작합니다)
* `기능` 창 세션의 error 이벤트: 렌더 콜백이나 이벤트 콜백이 예외를 던지면 발생하며 error, phase(render 또는 event), frame을 담습니다. error 리스너가 있으면 세션은 계속 렌더링하고 핸들러에서 세션을 닫을 수도 있으며, 리스너가 없으면 이전처럼 render-error로 닫힙니다
* `기능` 창 옵션 debug: Dear ImGui의 오류 복구와 디버그 로그를 켜고, Begin / End 짝이 맞지 않는 등의 사용 오류를 console.warn으로 알리며, Metrics와 Debug Log 창을 표시합니다
* `기능` 예제 error-handling: error 이벤트, debug 모드, 흔한 오류를 찾는 방법을 보여 줍니다
* `기능` 별칭 문서 docs/ALIASES.md: 모든 PascalCase 별칭과 Dear ImGui C++ 시그니처와의 차이를 정리했습니다
* `수정` plotLines / plotHistogram의 valuesOffset과 stride 옵션이 적용되지 않던 문제
* `개선` 렌더 콜백이나 이벤트 콜백에서 오류가 나면 콘솔에 스택 트레이스와 함께 출력하고, 같은 오류가 이어지면 한 번만 출력합니다
* `개선` README의 별칭 설명을 "자주 쓰는 API 별칭"으로 바꾸고 단일 세션 모델(새 세션은 이전 세션을 닫음)과 새 멤버 사용법을 추가했으며 대상 SDK를 37로 바로잡았습니다

# v1.10.0

###### 2026/10/29

* `힌트` AutoJs6 6.8.0 이상 필요 (versionCode 5935 이상)
* `수정` TypeScript 선언에서 createWindow / launchFloaty / launch / launchPrivileged의 렌더 콜백 매개변수가 (session)으로 선언되던 문제; 실제 호출과 같은 (ui, session)으로 맞추고 RenderCallback 타입 추가
* `개선` 플러그인을 활성화하면 전역 객체 imgui로 바로 사용할 수 있으며, AutoJs6이 등록하고 멤버를 처음 호출할 때 플러그인을 로드하므로 plugins.load가 더 이상 필요하지 않음; 기존 plugins.load("io.github.supermonster003.autojs6.plugin.imgui") 호출도 같은 객체를 반환
* `개선` 예제 스크립트, 사용 설명, README 및 TypeScript 선언을 전역 객체 사용법에 맞게 갱신하고, 선언 파일은 더 이상 plugins.load 오버로드를 확장하지 않음

# v1.9.4

###### 2026/10/05

* `개선` 플러그인 센터 아이콘에 Icon Studio에서 조정한 크기, 위치, 밝은 이미지와 어두운 이미지 및 원형 배경을 적용하고 재생성 가능한 원본과 매개변수를 유지
* `개선` Android 앱 정보 아이콘에 Icon Studio의 그림과 밝은 배경 및 어두운 배경을 사용하고 플러그인 센터의 투명 그림과 기존 런처 옵션을 유지

# v1.9.3

###### 2026/09/19

* `수정` 공유 빌드 플러그인 1.8.3을 통해 AGP 9.1의 SDK XML v4 파싱 경고 및 JVM 단위 테스트 조립 작업에서 APK 네이티브 라이브러리 정렬 검사가 잘못 실행되는 문제 해결
* `개선` compileSdk 와 targetSdk 를 37 (Android 17) 로 올리며, 플러그인 동작은 새 대상 버전의 영향을 받지 않음

# v1.9.2

###### 2026/09/13

* `수정` 플러그인 센터의 버전과 ABI 정보가 설치된 APK와 일치
* `수정` 버전 날짜를 일관된 영어 형식으로 표시
* `개선` 다운로드 파일 생성 전에 릴리스 APK의 버전, 서명 및 전체 변형 구성을 검증

# v1.9.1

###### 2026/09/11

* `개선` 64비트 네이티브 라이브러리의 16 KB 페이지 정렬을 빌드 시 검증, manifest 계약 검사 및 JSON 보고서 지원

# v1.9.0

###### 2026/08/30

* `기능` 선택 가능한 `launchPrivileged` / `WindowMode.Privileged` 백엔드를 추가하고 명시적 `auto`·`shizuku`·`root` 실행 정책 및 `Session.getBackendInfo()` 실시간 진단을 지원
* `기능` AutoJs6 RootMode, `RootUtils` / `ProcessShell`, 이미 승인된 `WrappedShizuku` UserService를 재사용하는 리플렉션 전용 호스트 어댑터 추가
* `기능` 인증된 Binder Surface v2 프로토콜 추가: UID 0/2000 권한 자식 프로세스가 SurfaceControl 레이어를 소유하고 Surface만 기존의 완전한 호스트 렌더러로 전달
* `기능` 권한 Type A/Type B `/dev/input` 리더를 일반 제한형 ImGui 입력 큐에 연결하고 비독점 관찰 정책과 `Passthrough` 콜백 제어를 구현
* `수정` Android 29+의 권위 있는 `IContentProvider.call` 오버로드를 선택하여 API 31+ 외부 Provider 랑데부에서 실제 Broker authority를 보존
* `수정` `app_process` 자식이 종료 가능한 Looper를 사용하도록 변경하여 정상 정리 중의 잘못된 `Main thread not allowed to quit` 오류 제거
* `수정` Broker 일반 바인딩에 AutoJs6 플러그인 권한을 적용하고 endpoint 등록을 1회로 제한하면서 UID·소유자·상수 시간 token·Binder death 검증 유지
* `개선` 백엔드 기능과 TypeScript를 schema v2로 갱신하여 호스트 Root/Shizuku 상태, Binder 전송, 256-bit token 경계, 렌더러 위치 및 direct-input 정책 공개
* `개선` API 28 Magisk root 및 API 31 Shizuku 13.5의 실제 AutoJs6 호스트 경로에서 UID 0/2000 레이어, 기존 JS API 렌더링, Type A/Type B 입력 감지, 스크린샷과 잔여 프로세스 없는 종료를 검증

# v1.8.0

###### 2026/08/30

* `기능` 창/플로팅 버튼용 `moreTouch` 옵션과 세션/전역 `setMoreTouch`를 추가하여 `FLAG_SPLIT_TOUCH`를 일관되게 제어
* `기능` `BackendStatus`와 `getBackendCapabilities`를 추가하여 운영 창 백엔드, split-touch, 권한 프로세스, direct input, Docking, Multi-Viewport 상태를 타입과 함께 공개
* `기능` 독립 `app_process`의 실험적 권한 렌더링 수직 경로 구현: SurfaceControl 레이어 → Surface → EGL ES 3 → Dear ImGui, 256-bit token 인증 로컬 socket 프레임 프로토콜 지원
* `기능` `/dev/input` 16/24-byte 디코딩, Type A/Type B 멀티터치 추적, 회전 좌표 매핑 및 프레임 시작 시 소비하는 제한 입력 큐 구현
* `수정` Activity/overlay split-touch 플래그를 런타임에 변경하고 종료 시 호스트 원본 플래그를 확정적으로 복원하며 기존 버튼도 동기화
* `수정` 권한 프로토콜이 잘못된 magic/version, 과대·잘린 payload, 미인증 클라이언트를 거부하고 timeout/연결 종료 후 input, EGL, SurfaceControl, 프로세스를 정리
* `개선` API 28 root 실기기에서 UID 2000 → UID 0 socket 프레임, 독립 ImGui 레이어, `/dev/input/event6` down/move/up을 검증하고 API 28/35 실기기에서 connected 테스트 3개 통과
* `개선` 권한 백엔드 및 Docking/Multi-Viewport 설계 문서, protocol/evdev 단위 테스트와 빌드 안전 검사를 추가; P6는 명시적으로 experimental 상태 유지

# v1.7.0

###### 2026/08/30

* `기능` 호출 가능한 API 214개, 상수 그룹 36개, 세션, 컴포넌트, DrawList, 전역/플러그인/모듈 진입점을 모두 다루는 완전한 `types/imgui.d.ts`를 strict TypeScript 스모크 계약과 함께 제공
* `기능` 내장 라이브러리를 바로 실행할 수 있는 예제 5개로 확장: 위젯 개요, 매개변수 패널, 로그 HUD, 데이터 테이블 데모, 테마 갤러리
* `기능` 실제 Surface에서 초기화, 프레임 구성, 컨트롤, 렌더링, PixelCopy 의미 기반 스크린샷 기준선, 종료를 검증하는 Android 계측 테스트 추가
* `기능` GitHub Actions PR 검증과 서명된 `v*` 릴리스 자동화를 추가하고 서명 재검증 및 APK 결과물 게시 지원
* `기능` 체크섬이 있는 Dear ImGui 업스트림 스냅샷과 불변 tag/commit, 아카이브 검증, dry-run, 허용 목록 추출을 지원하는 안전한 업데이트 도구 추가
* `수정` 터치, IME, 키, 휠 이벤트가 프레임 시작 시 소비되는 용량 제한 락프리 FIFO 큐에 들어가며, 수명 주기 큐 교체로 지연 이벤트가 새 네이티브 세션에 도달하지 않도록 수정
* `수정` 프레임 스케줄링을 절대 마감 시각 보정 방식으로 바꿔 작업 시간과 타이머 지연의 누적 드리프트를 줄이고 늦거나 접힌 프레임 뒤에 안정적으로 재설정
* `개선` 텍스트 64 KiB, 선택 항목 512개, 입력 이벤트 2,048개의 `Limits`를 공개하고 강제하며 구성 가능성 판단과 안전 근거를 문서화
* `개선` 빌드 검증을 런타임 API, 별칭, 상수, TypeScript 선언, 예제, 입력 큐 불변 조건, 모든 vendored 업스트림 해시의 교차 확인으로 확장

# v1.6.0

###### 2026/08/30

* `기능` 기존 Java 배열 헬퍼와의 호환성을 유지하면서 모든 상태형 위젯에 가벼운 `imgui.ref(value)` 및 `{ value: ... }` 참조를 추가했습니다
* `기능` 세션 관리형 `logWindow`와 레벨 색상, 내보내기, 결정적 정리를 지원하는 누적·시간 제한 `toast` 알림을 추가했습니다
* `기능` 모달을 순서대로 표시하는 Promise 기반 `alert`, `confirm`, `singleChoice`, `multiChoice` 대화상자를 추가했습니다
* `기능` 임계값 색상을 사용하는 `statsOverlay`와 안정적인 행, CRUD, 도구 모음, 사용자 지정 렌더링을 갖춘 선택형 `dataTable`을 추가했습니다
* `기능` 완전한 `widget-overview` 예제와 `listExamples`, `getExampleSource`, `runExample`, 호스트 검색 메타데이터를 번들했습니다
* `수정` 대기 중인 대화상자 Promise가 결정적인 취소 값으로 완료되고 세션 종료 시 모든 고수준 컴포넌트가 정리되도록 했습니다
* `수정` 예제 소스 조회를 계약 허용 목록으로 제한하고 경로 순회를 거부하도록 했습니다
* `수정` 지연 Surface 복구 프로브를 Android holder 콜백과 직렬화하여 느린 기기에서 네이티브 컨텍스트가 중복 초기화되지 않도록 했습니다
* `개선` `LogLevel`과 `ToastPosition`을 추가해 상수 목록을 35개 그룹으로 확장하고 PascalCase 별칭과 소스 검증을 강화했습니다
* `개선` 물리 OpenGL ES 3.2 기기에서 고수준 렌더링, 공개 예제 실행, 결과 의미 및 정리를 검증했습니다

# v1.5.0

###### 2026/08/30

* `기능` `TouchMode.Touchable` / `Passthrough` / `Auto`를 추가했습니다. Auto 모드는 ImGui 루트 창별 투명 터치 프록시를 만들어 빈 영역의 입력을 뒤쪽 앱으로 전달합니다
* `기능` 세션 `collapse` / `expand`, 저 FPS 미니 버블, 독립적으로 드래그 가능한 `addButtonEx`, 런타임 투명도 및 `FLAG_SECURE` 제어를 추가했습니다
* `기능` `imgui.launch` Activity 전체 화면 모드와 명시적인 `launchFloaty` 오버레이 모드를 추가했으며 하나의 렌더러가 여러 `begin` / `withWindow` 루트를 지원합니다
* `기능` 반응형 화면 추적, `AlwaysAutoResize` 외부 창 크기 조정, 선택적 `iniPath` 영속화와 세션 이벤트를 추가했습니다
* `수정` Surface가 파괴되면 분리하고 복원 시 다시 연결하여 EGL/ImGui 컨텍스트와 관리 텍스처 핸들을 유지합니다
* `수정` 자동 터치 통과는 Android 공개 API만 사용하며 프록시를 최대 64개의 상호작용 루트로 제한합니다
* `개선` JNI 표면을 186개에서 190개 바인딩으로 확장하고 소스 검증이 P3 세션 파사드까지 검사하도록 했습니다
* `개선` 종료 시 Activity 플래그, 시스템 UI, 오버레이, 터치 프록시와 플로팅 버튼을 결정적으로 복원하거나 정리합니다
* `개선` APK Manifest와 설치 문서에 OpenGL ES 3.0 하드웨어 요구 사항을 명시했습니다

# v1.4.0

###### 2026/08/30

* `기능` 세션 관리형 `createTexture`를 추가해 파일 경로, 인코딩된 `byte[]` / `ByteBuffer`, Android `Bitmap`, 스트림, AutoJs6 `Image`를 지원
* `기능` 원본 크기와 종횡비 도우미, UV 범위, 색조, 배경색을 지원하는 `image` / `imageButton` 추가
* `기능` 호출자가 소유한 이미지를 재활용하지 않고 AutoJs6 `images.read`와 스크린샷 결과를 직접 텍스처로 만들 수 있도록 연동
* `기능` 창/전경/배경 3개 DrawList 레이어와 선, 사각형, 원, 삼각형, 텍스트, 폴리라인, 3차 베지어 곡선, 이미지 프리미티브 추가
* `수정` Bitmap 업로드에서 행 스트라이드를 올바르게 처리하고 Android의 미리 곱해진 Alpha를 복원해 반투명 색상의 어두운 테두리를 제거
* `수정` 대기 중인 그리기 데이터가 렌더링된 뒤까지 텍스처 폐기를 지연하고 만료됨, 폐기됨, 다른 세션의 핸들을 안전하게 거부
* `개선` JNI 바인딩을 172개에서 186개로 확장하고 소스 검증이 텍스처와 DrawList 퍼사드까지 확인하도록 개선
* `개선` 인코딩 데이터 128 MiB, 3,200만 화소, OpenGL 최대 크기 제한과 세션에 남은 모든 텍스처 자동 정리를 추가

# v1.3.0

###### 2026/08/30

* `기능` `Themes` / `setTheme(name)`에 Pink, Blue, ModernDark, CyanDusk, OrangeDark, CrystalClear, VibrantNight, PurpleDream을 포함한 11개 완성형 테마 추가
* `기능` 영구 `setStyleColor`와 일괄 `setStyleProperties`를 추가하고 `createWindow`에서 `theme` / `appearance` / `style`, 모서리, 테두리, 그림자를 직접 설정하도록 확장
* `기능` `AssetManager` 글꼴 경로를 활성화하고 약 9,800자의 CJK 하위 집합을 내장하여 Noto CJK가 없는 경량 시스템을 보완
* `기능` `Fonts` / `pushFont` / `popFont` / `withFont` 및 `createWindow.fonts`를 추가하여 assets/파일 글꼴, 이름 있는 핸들, Dear ImGui 1.92 동적 크기를 지원
* `기능` 38개 글리프 Material Icons 하위 집합과 `Icons` 표, `icon(name, label)` 도우미 내장
* `수정` 테마 변경 시 밀도에 맞춰 조정된 기준 스타일에서 결정적으로 초기화하면서 현재 글꼴 크기와 전역 배율을 유지하도록 수정
* `개선` JNI 바인딩을 167개에서 172개로 확장하고 테마/글꼴 파사드 목록 및 두 글꼴 자산의 SHA-256 무결성 검사를 추가
* `개선` 기본 및 추가 글꼴에 CJK 대체 글꼴과 아이콘을 자동 병합하여 스크립트의 수동 아틀라스 조립을 제거

# v1.2.0

###### 2026/08/30

* `기능` 시스템 IME 통합: `inputText` / `inputTextMultiline`에 포커스하면 소프트 키보드가 자동으로 열리고 조합/확정 텍스트와 Backspace, Enter, 방향키를 처리
* `기능` 스크립트가 다음 입력 컨트롤에 능동적으로 포커스하고 IME로 넘길 수 있는 `setKeyboardFocusHere` 추가
* `기능` 두 손가락 스크롤에 `fling` / `flingFriction` / `flingMinVelocity` / `flingMaxVelocity`로 설정 가능한 관성 감쇠 추가
* `기능` 한 손가락 길게 누르기를 오른쪽 클릭으로 설정할 수 있으며 `beginPopupContextItem` / `beginPopupContextWindow` / `withContextItem` / `withContextWindow` 추가
* `수정` 창 드래그, 두 손가락 스크롤, 길게 누르기 전환을 취소할 때 활성 컨트롤을 해제해 의도치 않은 클릭을 방지
* `수정` IME 프록시를 만들기 전에 SurfaceHolder 콜백을 등록하여 이미 유효한 Surface 때문에 렌더링 세션이 초기화되지 않는 경쟁 조건을 수정
* `수정` 플로팅 창이 포커스를 얻은 뒤 소프트 키보드 요청을 재시도하여 Android가 IME 뷰를 serve하기 전 첫 요청이 사라지는 문제를 수정
* `수정` 시작 문서는 기본적으로 `plugins.load`를 사용하고 호스트 자동 마운트를 AutoJs6의 선택적 설정으로 설명하도록 수정
* `개선` `verifyImGuiSource`를 JNI → Java 연결 계층 → JavaScript 파사드의 3계층 래퍼 커버리지 검사로 확장
* `개선` IME 조합 문자열은 이전 사전 편집 문자열을 교체해 동기화하므로 스크립트가 후보 과정을 관리할 필요가 없음

# v1.1.0

###### 2026/08/30

* `기능` 테이블 API 계열: `withTable`, `beginTable`, `tableNextRow`, `tableNextColumn`, `tableSetupColumn`, `tableSetupScrollFreeze`, `tableHeadersRow`, `tableSetBgColor`. 테두리, 행 줄무늬, 행/열 고정, 배경색 지원
* `기능` 팝업과 메뉴: `openPopup`, `withPopup`, `withPopupModal`, `closeCurrentPopup`, `isPopupOpen`, `withMenuBar`, `withMenu`, `menuItem`
* `기능` 툴팁: `setTooltip`, `setItemTooltip`, `withTooltip`, `withItemTooltip`
* `기능` `toggleSwitch` 및 `ToggleSwitch` 별칭을 갖춘 모바일 스타일 `toggle` 스위치 컨트롤
* `기능` 추가 컨트롤과 텍스트 항목: `separatorText`, `bullet`, `bulletText`, `labelText`, `textDisabled`, `arrowButton`, `invisibleButton`, `inputInt`, `inputFloat`, `inputTextMultiline`, `listBox`, `withListBox`, `colorPicker3`, `colorPicker4`, `colorButton`, `plotLines`, `plotHistogram`, `treeNodeEx`, `vSliderFloat`, `vSliderInt`, `withCombo`
* `기능` 스타일 스택과 구조 API: `pushStyleColor`, `popStyleColor`, `pushStyleVar`, `popStyleVar`, `setWindowFontScale`, `pushId`, `withId`, `withGroup`, `withDisabled`, `indent`, `unindent`, `alignTextToFramePadding`
* `기능` 스크롤 계열: `getScrollX/Y`, `getScrollMaxX/Y`, `setScrollX/Y`, `setScrollHereX/Y`
* `기능` 상태 조회: `isItemActive`, `isItemEdited`, `isItemDeactivatedAfterEdit`, `isItemFocused`, `isWindowHovered`, `isWindowFocused`, `isWindowCollapsed`, `isMouseDown`, `isMouseClicked`, `isMouseDragging`, `getMousePos`, `getMouseDragDelta`, `calcTextSize`, `getFrameHeight`, `framerate` 등
* `기능` 입력 프리미티브: `addInputCharacters`, `addKeyEvent`, `sendKey`, `addMouseWheel`, `wantTextInput`. 향후 IME 지원을 위한 이벤트 채널을 마련
* `기능` 두 손가락 세로 스와이프로 창 내용을 스크롤하며 한 손가락 창 드래그와 자동으로 구분
* `기능` 상수 테이블을 24개 그룹으로 확장하고 `ChildFlags`, `ComboFlags`, `PopupFlags`, `HoveredFlags`, `FocusedFlags`, `ColorEditFlags`, `TableFlags`, `TableColumnFlags`, `TableRowFlags`, `TableBgTarget`, `Col`, `StyleVar`, `Dir`, `Key`, `ButtonFlags` 추가
* `수정` 네이티브 컨텍스트에서 터치 스레드와 렌더링 스레드 간의 경쟁 상태를 수정하고 상호 작용 조회가 프레임 종료 시점의 스냅샷을 읽도록 변경
* `수정` `WantCaptureMouse`와 `StyleColorsDark`, `StyleColorsLight`, `StyleColorsClassic`의 누락된 PascalCase 별칭 추가
* `개선` 문서와 예제가 호스트 상주 전역 객체 메커니즘을 설명하며 더 이상 `plugins.load` 호출을 권장하지 않음
* `개선` 필요한 호스트 버전 코드와 ABI 목록을 `ImGuiPluginContract`에서 단일 소스로 관리하고 빌드 스크립트가 파싱하도록 변경
* `개선` 모든 새 API에 해당 Dear ImGui 이름과 일치하는 PascalCase 별칭 제공

# v1.0.0

###### 2026/08/29

* `기능` 호스트가 스크립트 엔진에 자동으로 마운트하는 전역 `imgui` 객체
* `기능` Dear ImGui 1.92.9로 렌더링하며 크기, 프레임 속도, 글꼴, 빈 영역 드래그를 설정할 수 있는 투명 플로팅 창
* `기능` 창, 레이아웃, 텍스트, 입력, 선택, 색상, 진행 표시, 트리, 탭, 테마, 데모를 위한 즉시 모드 API
* `기능` 상태를 가진 컨트롤을 위한 Boolean, 정수, 부동 소수점, 문자열, 색상 가변 참조
* `기능` 플러그인 정보, 사용 설명, README, CHANGELOG의 10개 언어 현지화
* `의존성` 플러그인 검색 메타데이터를 위한 Common Plugin API 추가
* `의존성` Kotlin 표준 라이브러리 및 Parcelize 런타임 2.2.21 추가
* `의존성` 빌드 도구를 위한 Apache Commons Compress 1.28.0 및 XZ for Java 1.10 추가
* `의존성` 플러그인 계약 테스트를 위한 JUnit 4.13.2 추가
