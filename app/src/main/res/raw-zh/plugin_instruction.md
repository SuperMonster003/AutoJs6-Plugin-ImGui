ImGui 插件把 Dear ImGui 即时模式界面带进 AutoJs6 脚本: 脚本通过全局对象 `imgui` 在悬浮窗, AutoJs6 当前界面或全屏图层中绘制控件, 适合调试面板, 参数调节与运行状态显示等轻量界面.

### 开始使用

1. 确认 AutoJs6 插件中心里本插件已启用.
2. 在脚本中运行 `imgui.runExample("widget-overview")` 打开内置示例; 首次打开悬浮窗时按提示授予 AutoJs6 悬浮窗权限.
3. 参照下文的示例, 用 `imgui.createWindow` 编写自己的窗口.

### 主要功能

- **三种窗口**: 悬浮窗 (`launchFloaty`), 在 AutoJs6 当前界面中全屏绘制 (`launch`), 以及经 Shizuku 或 Root 启动的特权图层 (`launchPrivileged`).
- **控件**: 按钮, 滑块, 输入框, 表格等 60 余种控件, 以及菜单, 弹窗与工具提示; `withWindow`, `withTable` 等方法自动配对开始与结束调用.
- **现成组件**: 日志窗口 (`logWindow`), 提示 (`toast`), 返回 Promise 的对话框 (`alert`, `confirm` 等), 帧率面板与数据表格.
- **外观**: 内置主题 (`Themes`) 与外观预设 (`Appearance`); 可加载 TTF 或 OTF 字体, 内置常用简体中文字形与 Material 图标.
- **图像与绘制**: `createTexture` 把图片或截图变成纹理显示, 绘制列表提供线条, 图形, 文字与图像.
- **会话控制**: 运行中可切换触摸穿透, 透明度与防截屏, 收起为迷你悬浮球, 保存窗口布局, 也可以把窗口截取为图片.
- **内置示例**: 10 个可运行的示例, 用 `imgui.listExamples()` 列出, 用 `imgui.getExampleSource(name)` 查看源码.

### 在脚本中使用

以下脚本打开一个带开关, 滑块与按钮的悬浮窗. 渲染回调每帧调用一次, 控件需要每帧重新绘制, 需要保存的值用 `imgui.ref` 创建:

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

列出内置示例, 并打开其中一个 (3 秒后自动关闭):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- `createWindow` 选项中的尺寸与位置单位是 dp, 帧内的坐标与尺寸单位是 px, 用 `ui.dp()` 与 `ui.px()` 换算.
- AutoJs6 中同一时间只有一个会话, 新建会话会关闭旧会话; 一个会话中可以提交多个根窗口.
- `imgui` 只能在 Rhino 脚本中使用. Node.js 与 Bun 脚本可以用 `engines.execScript` 启动一段打开窗口的 Rhino 脚本, 两者用 `events.broadcast` 通信.

### 运行要求

- Android 7.0 或更高版本, AutoJs6 6.8.0 或更高版本, 设备需支持 OpenGL ES 3.0.
- 悬浮窗需要 AutoJs6 的悬浮窗权限; 特权图层需要先在 AutoJs6 中配置好 Shizuku 或 Root, 不需要悬浮窗权限.

### 常见问题

**部分文字显示为 `?` 的原因**

内置字体只包含常用简体中文, 假名与 CJK 标点, 繁体专用字, 生僻字与韩文会显示为 `?`. 在 `createWindow` 的选项中传入 `systemCjkFont: true` 可让系统绘制缺少的字符, 也可以用 `fontPath` 加载 TTF 或 OTF 字体.

**打开新窗口时原有窗口被关闭的原因**

AutoJs6 中同一时间只能有一个 ImGui 会话, 新建会话会关闭旧会话, 其他脚本的会话也是如此. 需要多个面板时, 在同一个会话的渲染回调中用 `withWindow` 提交多个根窗口.

完整的 API 见 [AutoJs6 文档 > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui), 其他信息见 [项目主页](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui).
