ImGui 外掛把 Dear ImGui 即時模式介面帶進 AutoJs6 指令碼: 指令碼透過全域物件 `imgui` 在浮動視窗, AutoJs6 目前畫面或全螢幕圖層中繪製控制項, 適合除錯面板, 參數調整與執行狀態顯示等輕量介面.

### 開始使用

1. 確認 AutoJs6 外掛中心裡本外掛已啟用.
2. 在指令碼中執行 `imgui.runExample("widget-overview")` 開啟內建範例; 首次開啟浮動視窗時依提示授予 AutoJs6 浮動視窗權限.
3. 參照下文的範例, 用 `imgui.createWindow` 撰寫自己的視窗.

### 主要功能

- **三種視窗**: 浮動視窗 (`launchFloaty`), 在 AutoJs6 目前畫面中全螢幕繪製 (`launch`), 以及經 Shizuku 或 Root 啟動的特權圖層 (`launchPrivileged`).
- **控制項**: 按鈕, 滑桿, 輸入框, 表格等 60 餘種控制項, 以及選單, 彈出視窗與工具提示; `withWindow`, `withTable` 等方法自動配對開始與結束呼叫.
- **現成元件**: 記錄視窗 (`logWindow`), 提示 (`toast`), 回傳 Promise 的對話方塊 (`alert`, `confirm` 等), 影格率面板與資料表格.
- **外觀**: 內建主題 (`Themes`) 與外觀預設 (`Appearance`); 可載入 TTF 或 OTF 字型, 內建常用簡體中文字形與 Material 圖示.
- **影像與繪製**: `createTexture` 把圖片或截圖變成紋理顯示, 繪製清單提供線條, 圖形, 文字與影像.
- **工作階段控制**: 執行中可切換觸控穿透, 透明度與防截圖, 收合為迷你浮動球, 儲存視窗配置, 也可以把視窗擷取為圖片.
- **內建範例**: 10 個可執行的範例, 用 `imgui.listExamples()` 列出, 用 `imgui.getExampleSource(name)` 查看原始碼.

### 在指令碼中使用

以下指令碼開啟一個帶開關, 滑桿與按鈕的浮動視窗. 繪製回呼每個影格呼叫一次, 控制項需要每個影格重新繪製, 需要保存的值用 `imgui.ref` 建立:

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

列出內建範例, 並開啟其中一個 (3 秒後自動關閉):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- `createWindow` 選項中的尺寸與位置單位是 dp, 影格內的座標與尺寸單位是 px, 用 `ui.dp()` 與 `ui.px()` 換算.
- AutoJs6 中同一時間只有一個工作階段, 新建工作階段會關閉舊的; 一個工作階段中可以提交多個根視窗.
- `imgui` 只能在 Rhino 指令碼中使用. Node.js 與 Bun 指令碼可以用 `engines.execScript` 啟動一段開啟視窗的 Rhino 指令碼, 兩者用 `events.broadcast` 通訊.

### 執行需求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本, 裝置需支援 OpenGL ES 3.0.
- 浮動視窗需要 AutoJs6 的浮動視窗權限; 特權圖層需要先在 AutoJs6 中設定好 Shizuku 或 Root, 不需要浮動視窗權限.

### 常見問題

**部分文字顯示為 `?` 的原因**

內建字型只包含常用簡體中文, 假名與 CJK 標點, 繁體專用字, 罕用字與韓文會顯示為 `?`. 在 `createWindow` 的選項中傳入 `systemCjkFont: true` 可讓系統繪製缺少的字元, 也可以用 `fontPath` 載入 TTF 或 OTF 字型.

**開啟新視窗時原有視窗被關閉的原因**

AutoJs6 中同一時間只能有一個 ImGui 工作階段, 新建工作階段會關閉舊的, 其他指令碼的工作階段也是如此. 需要多個面板時, 在同一個工作階段的繪製回呼中用 `withWindow` 提交多個根視窗.

完整的 API 見 [AutoJs6 文件 > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui), 其他資訊見 [專案主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui).
