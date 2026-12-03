ImGui 插件把 Dear ImGui 即時模式介面帶進 AutoJs6 腳本: 腳本透過全局物件 `imgui` 在懸浮窗, AutoJs6 目前介面或全屏圖層中繪製控件, 適合調試面板, 參數調節與運行狀態顯示等輕量介面.

### 開始使用

1. 確認 AutoJs6 插件中心裏本插件已啟用.
2. 在腳本中運行 `imgui.runExample("widget-overview")` 開啟內置範例; 首次開啟懸浮窗時按提示授予 AutoJs6 懸浮窗權限.
3. 參照下文的範例, 用 `imgui.createWindow` 編寫自己的視窗.

### 主要功能

- **三種視窗**: 懸浮窗 (`launchFloaty`), 在 AutoJs6 目前介面中全屏繪製 (`launch`), 以及經 Shizuku 或 Root 啟動的特權圖層 (`launchPrivileged`).
- **控件**: 按鈕, 滑桿, 輸入框, 表格等 60 餘種控件, 以及選單, 彈窗與工具提示; `withWindow`, `withTable` 等方法自動配對開始與結束調用.
- **現成組件**: 日誌視窗 (`logWindow`), 提示 (`toast`), 返回 Promise 的對話框 (`alert`, `confirm` 等), 幀率面板與數據表格.
- **外觀**: 內置主題 (`Themes`) 與外觀預設 (`Appearance`); 可載入 TTF 或 OTF 字型, 內置常用簡體中文字形與 Material 圖示.
- **圖像與繪製**: `createTexture` 把圖片或截圖變成紋理顯示, 繪製列表提供線條, 圖形, 文字與圖像.
- **會話控制**: 運行中可切換觸控穿透, 透明度與防截圖, 收起為迷你懸浮球, 儲存視窗佈局, 也可以把視窗擷取為圖片.
- **內置範例**: 10 個可運行的範例, 用 `imgui.listExamples()` 列出, 用 `imgui.getExampleSource(name)` 查看源碼.

### 在腳本中使用

以下腳本開啟一個帶開關, 滑桿與按鈕的懸浮窗. 渲染回調每幀調用一次, 控件需要每幀重新繪製, 需要保存的值用 `imgui.ref` 建立:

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

列出內置範例, 並開啟其中一個 (3 秒後自動關閉):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- `createWindow` 選項中的尺寸與位置單位是 dp, 幀內的座標與尺寸單位是 px, 用 `ui.dp()` 與 `ui.px()` 換算.
- AutoJs6 中同一時間只有一個會話, 新建會話會關閉舊會話; 一個會話中可以提交多個根視窗.
- `imgui` 只能在 Rhino 腳本中使用. Node.js 與 Bun 腳本可以用 `engines.execScript` 啟動一段開啟視窗的 Rhino 腳本, 兩者用 `events.broadcast` 通訊.

### 運行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本, 裝置需支援 OpenGL ES 3.0.
- 懸浮窗需要 AutoJs6 的懸浮窗權限; 特權圖層需要先在 AutoJs6 中配置好 Shizuku 或 Root, 不需要懸浮窗權限.

### 常見問題

**部分文字顯示為 `?` 的原因**

內置字型只包含常用簡體中文, 假名與 CJK 標點, 繁體專用字, 生僻字與韓文會顯示為 `?`. 在 `createWindow` 的選項中傳入 `systemCjkFont: true` 可讓系統繪製缺少的字元, 也可以用 `fontPath` 載入 TTF 或 OTF 字型.

**開啟新視窗時原有視窗被關閉的原因**

AutoJs6 中同一時間只能有一個 ImGui 會話, 新建會話會關閉舊會話, 其他腳本的會話也是如此. 需要多個面板時, 在同一個會話的渲染回調中用 `withWindow` 提交多個根視窗.

完整的 API 見 [AutoJs6 文檔 > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui), 其他資訊見 [項目主頁](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui).
