******

### 发行历史

******

# v1.18.3

###### 2026/12/03

* `优化` 插件中心中的使用说明重新编写, 分为开始使用, 主要功能, 在脚本中使用, 运行要求与常见问题五部分
* `优化` 指向 autojs6.com 的链接改为 GitHub 上的地址 (该域名将于 2027 年 3 月到期)

# v1.18.2

###### 2026/11/18

* `优化` 插件图标重新设计为透明背景的单色图案, 在亮色与暗色主题下都清晰可辨

# v1.18.1

###### 2026/11/02

* `修复` session.on: createWindow 返回后才注册的 ready 监听器收不到事件, 因为窗口通常在返回前就已准备好. 现在这样的监听器会收到一次
* `修复` session.once: 监听器收不到第二个参数 session. 现在和 session.on 一样传入 (event, session)

# v1.18.0

###### 2026/11/01

* `新增` setNextWindowFocus() 和 setNextWindowCollapsed(collapsed, condition) 让脚本可以聚焦或折叠会话里的某个窗口, 作用于下一个 begin 或 withWindow. 示例 multi-window 为这两项各加了一个按钮
* `修复` dataTable: 列的 render 函数写在文档里却从未被调用, 现在它会绘制这一列的单元格
* `修复` launchPrivileged: 在 Android 12 及以上, 手指点不到临时输入框和键盘, 点框外也不会收起输入框. 现在输入框打开期间会隐藏特权层
* `优化` imgui.d.ts 现在准确描述全部 API: 每个成员都有注释, 写明单位和线程, alert / confirm / singleChoice / multiChoice 有了具体的参数形式, 每个会话事件有各自的字段, 选项名拼错时 TypeScript 会报错. 同时去掉了从未生效的 toast 选项 title 和 background. 全部内置示例都能通过 tsc --strict 检查

# v1.17.0

###### 2026/11/01

* `新增` 多选列表: beginMultiSelect / endMultiSelect / setNextItemSelectionUserData / isItemToggledSelection 支持用点按, Ctrl+点按, Shift+点按, Ctrl+A 和 Escape 选择多行 (选项见 MultiSelectFlags). imgui.selectionStorage() 替你保存选中的行. 可以和 listClipper 一起用: Shift 范围可以跨 100000 行, 没有绘制过的行也会选中. 手机没有 Ctrl 和 Shift 键, large-list 示例用两个复选框按住它们; 其余说明见 docs/LIMITS.md.
* `新增` 新增示例 multi-window 和说明文档 docs/MULTI-WINDOW.md: 在一个会话里显示多个面板, 各有自己的位置, 折叠箭头和关闭按钮, 点按哪个窗口它就到最前面. 同一时间只能有一个会话 (一个 Surface), 所以 "多窗口" 指一个会话里的多个窗口, 不是多个悬浮窗.
* `修复` 悬浮窗在默认的 TouchMode.Auto 下, 触摸位置比手指低一个状态栏的高度, 窗口顶部的控件可能点不中, 标题栏也拖不动

# v1.16.0

###### 2026/10/31

* `新增` session.capture(options) 截取窗口画面, 返回 images 模块可用的图像, 例如 images.save(session.capture(), path). options.region 指定窗口的一部分, 单位 dp. 特权模式的窗口只能在两帧之间截取, 例如放进 setTimeout(fn, 0)
* `新增` createWindow({systemCjkFont: true}) 可以显示设备上所有的中日韩字符, 包括内置字体缺少的生僻字 (例如 龘). 每个字符在首次使用时由 Android 绘制, 几乎不占额外内存; docs/LIMITS.md 列出了内置字体的覆盖范围
* `新增` createWindow({pinchZoom: true}) 可以用双指捏合把文字缩放到 0.5 到 3 倍, 双指同向移动仍然是滚动. 用 session.fontScale 读取缩放值, session.setFontScale(scale) 设置, 新事件 fontScaleChanged 通知变化. widget-overview 示例演示了这些功能
* `新增` 特权模式支持文本输入: 点击 inputText 会打开 AutoJs6 的小输入框和键盘 (需要 AutoJs6 的悬浮窗权限). 点 OK, 键盘的完成键或其他位置后, 文字写入控件的光标处; 控件里已有的文字不能在小输入框里修改
* `优化` 窗口运行时会跟随显示大小 (密度) 和系统字体大小的变化: 文字和控件换成新尺寸, 窗口的 dp 尺寸不变. configurationChanged 事件新增 density, oldDensity, fontScale, oldFontScale 字段. imgui.launch 打开的全屏窗口则会关闭 (session.closeReason 为 "configuration-changed"), 因为 Android 会重建它所在的 Activity

# v1.15.0

###### 2026/10/30

* `新增` 键盘查询: isKeyDown / isKeyPressed / isKeyReleased / getKeyPressedAmount / getKeyName / isKeyChordPressed, 以及快捷键 shortcut 和 setNextItemShortcut. 组合键写成 ui.Mod.Ctrl | ui.Key.S. Key 常量现在覆盖整个键盘: A 到 Z, Digit0 到 Digit9, F1 到 F24, 小键盘等
* `新增` 剪贴板: getClipboardText / setClipboardText 与宿主的 getClip / setClip 是同一个 Android 剪贴板, 输入框里的 Ctrl+C / Ctrl+V 也一样. 从 Android 10 起, 系统只允许拥有输入焦点的应用读取剪贴板; docs/LIMITS.md 说明了这对悬浮窗的影响
* `新增` 拖放: 用 beginDragDropSource / setDragDropPayload / beginDragDropTarget / acceptDragDropPayload 以及辅助函数 withDragDropSource / withDragDropTarget 把一个控件拖到另一个控件上 (DragDropFlags 设置选项). 载荷可以是字符串, 数字或任何可 JSON 序列化的对象, 颜色控件的颜色也可以拖动; 见示例 widget-overview 的新分区
* `新增` 自定义绘制: 路径函数 (pathLineTo / pathArcTo / pathBezierCubicCurveTo / pathStroke / pathFillConvex 等), 绘制列表与窗口的 pushClipRect / popClipRect, 以及新图形 addEllipse, addNgon, addQuad 及其填充版本, addBezierQuadratic, addRectFilledMultiColor, addConvexPolyFilled, addConcavePolyFilled, addImageQuad, addImageRounded; 见示例 widget-overview
* `新增` 模拟触摸: addMousePosEvent(x, y) 与 addMouseButtonEvent(button, down) 让脚本像手指一样操作窗口, 例如自动测试界面. 坐标是帧内像素, 与 getMousePos 相同, 不是 createWindow 的 dp; 不影响窗口下方的应用

# v1.14.0

###### 2026/10/30

* `提示` 行为变化: 用 imgui.launch 打开的全屏窗口现在按返回键会关闭窗口 (session.closeReason 为 "back"). 想保留窗口, 在 session.on("back", e) 里调用 e.preventDefault(). 悬浮窗 (launchFloaty) 不变
* `新增` 调试工具窗口: showMetricsWindow / showDebugLogWindow / showIdStackToolWindow / showStyleEditor / showAboutWindow / showUserGuide (别名 ShowMetricsWindow 等) 显示 Dear ImGui 自带的调试工具; 传入 imgui.bool(true) 后可用关闭按钮隐藏. 示例 widget-overview 新增 Debug 菜单, 可打开这些窗口
* `新增` 表格排序: 表格带 Sortable 标志时点击列标题即可切换排序; tableGetSortSpecs() 返回排序列与方向 (imgui.SortDirection), specsDirty 只在排序变化的那一帧为 true. tableSetupColumn 的第四个参数是列的用户 id. dataTable 设 sortable: true 即可按列排序, 列的 compare 函数可自定义顺序; 见示例 data-table-demo
* `新增` 多值控件: dragFloat2 / 3 / 4, dragInt2 / 3 / 4, sliderFloat2 / 3 / 4, sliderInt2 / 3 / 4, inputFloat2 / 3 / 4, inputInt2 / 3 / 4, 以及编辑最小值与最大值的 dragFloatRange2 / dragIntRange2 和编辑角度的 sliderAngle (以弧度保存, 以度显示). 数值用 {value: [x, y, z]}, imgui.floats(...) 或新增的 imgui.ints(...) 传入; 见示例 widget-overview 的新分区
* `优化` createWindow({debug: true}) 时, 渲染回调耗时超过 250 毫秒会以 console.warn 提示耗时, 并建议把 sleep, 网络, 文件等慢操作移到 threads.start, 每 10 秒最多提示一次; docs/THREADING.md 说明做法

# v1.13.0

###### 2026/10/30

* `提示` 行为变化: 为了省电, 窗口在 3 秒内没有触摸或按键输入后每秒只绘制 10 帧, 屏幕熄灭或锁屏时停止绘制; 再次触摸后立即恢复正常帧率. 如果窗口有动画, 或显示不靠输入就会变化的数据 (定时器, 图表, 进度条), 请给 createWindow 传 idleFps: 0 或调用 session.setIdleFps(0) 保持正常帧率
* `新增` ui.listClipper(itemCount, options, callback) (别名 ListClipper) 只绘制可见的行, 10 万行的列表也能流畅滚动; 见新示例 large-list
* `新增` 帧率控制: createWindow 选项 idleFps / idleDelay, session.setFps / setIdleFps / getFps, 会话事件 idle / active 以及字段 idle / paused
* `新增` texture.update(source) 替换纹理的图像并保持句柄不变, 显示它的 image 调用无需修改; 尺寸变化时 texture.width / height 随之更新. 见新示例 texture-refresh, 每秒刷新两次预览
* `新增` createTexture 与 texture.update 也接受装有 PNG 或 JPEG 数据的 ArrayBuffer 或类型化数组 (如 Uint8Array)
* `新增` statsOverlay 显示每帧的工作耗时 (绘制所用时间, 不含等待屏幕刷新), snapshot() 以 workTime 返回该值
* `优化` docs/FRAME-LOOP.md 说明帧率与省电机制, docs/LIMITS.md 补充 listClipper 的限制

# v1.12.0

###### 2026/10/29

* `提示` 不兼容变更: 窗口的位置与尺寸统一改用 dp. createWindow 的 x / y, Session 的 x / y / width / height / displayWidth / displayHeight, setPosition / setSize, 事件数据以及悬浮按钮的 x / y 以前是 px; 帧内坐标仍是 px. 脚本的改法见 docs/MIGRATION-1.12.md
* `提示` 不兼容变更: 参数有误 (类型不对, NaN, 数字字符串或超出范围) 时改为抛出 TypeError 或 RangeError, 消息写明方法名与参数名, 例如 `imgui.sliderFloat: argument "max" must be a finite number`, 不再静默转换或截断; fps, alpha, fontSize 等窗口选项同样检查
* `提示` 不兼容变更: Session 与悬浮按钮的字段改为只读 (严格模式下赋值会抛错), 请改用对应的 set 方法. FloatingButton.setPosition 不再接受 source 参数; 悬浮按钮颜色传数字时与其他 imgui 颜色一样按 0xAABBGGRR (即 colorU32 的返回值) 解释, 不再按 Android ARGB 解释
* `提示` 不兼容变更: 会话事件, 悬浮按钮回调与对话框结果改在脚本线程 (渲染回调所在的线程) 执行, 不再在 Android UI 线程执行, 详见 docs/THREADING.md
* `新增` imgui.dp() / imgui.px() (别名 Dp / Px) 在 dp 与 px 之间换算, imgui.density 给出每 dp 对应的 px 数
* `新增` 所有颜色参数都接受打包整数, [r, g, b, a], {r, g, b, a} 或 "#rrggbbaa", 包括 textColored / pushStyleColor / setStyleColor / colorButton / tableSetBgColor; 分别传入 r, g, b, a 的写法仍然可用
* `新增` 示例 background-task: 工作线程执行耗时任务, 窗口照常绘制, 带进度显示与取消
* `新增` 文档 docs/THREADING.md 说明各回调在哪个线程执行以及如何在后台执行耗时任务, docs/MIGRATION-1.12.md 列出升级到本版本时脚本需要的改动
* `修复` 事件回调与悬浮按钮回调可能与渲染回调同时执行, 且在其中调用 sleep 会报错的问题
* `修复` 调用 imgui.setTheme 后 Session.theme 不变的问题
* `修复` 拖动窗口时 moved 事件的 source 为 api 而不是 drag 的问题
* `优化` 示例改用 ui.dp(), 不再手动乘以 window.density
* `优化` TypeScript 声明写明每个尺寸, 位置与选项的单位和取值范围, 并把 Session 与悬浮按钮的字段标为只读
* `优化` 每个 GitHub Release 附带 SHA256SUMS 文件, 便于校验下载的 APK

# v1.11.0

###### 2026/10/29

* `提示` 依赖活动窗口会话的全局方法 (setTouchable / setMoreTouch / setGlobalAlpha / setSecure / collapseWindow / expandWindow / addButtonEx / getComponent) 在没有活动会话时改为抛出 `imgui.<方法名>: no active session` 错误, 其中 getComponent 以前返回 null
* `提示` 绘图选项 offset 已废弃, 请改用 valuesOffset (旧写法仍然有效)
* `新增` 窗口会话的 error 事件: 渲染回调或事件回调抛错时触发, 事件含 error, phase (render 或 event) 与 frame; 有 error 监听时会话继续渲染, 可在处理器中自行关闭会话, 没有监听时与以前一样以 render-error 关闭
* `新增` 窗口选项 debug: 打开 Dear ImGui 的错误恢复与调试日志, Begin / End 不配对等用法错误经 console.warn 提示, 并显示 Metrics 与 Debug Log 窗口
* `新增` 示例 error-handling, 演示 error 事件, debug 模式与常见错误的排查
* `新增` 别名文档 docs/ALIASES.md, 列出全部 PascalCase 别名及其与 Dear ImGui C++ 签名的差异
* `修复` plotLines / plotHistogram 的 valuesOffset 与 stride 选项不生效的问题
* `优化` 渲染回调或事件回调出错时控制台输出带调用栈的错误信息, 同一错误连续出现时只输出一次
* `优化` README 的别名说明改为 "常用 API 别名", 补充单会话模型 (新建会话会关闭上一个会话) 与新增成员的使用说明, 目标 SDK 更正为 37

# v1.10.0

###### 2026/10/29

* `提示` 需要 AutoJs6 6.8.0 及以上版本 (版本号 versionCode 不低于 5935)
* `修复` TypeScript 声明中 createWindow / launchFloaty / launch / launchPrivileged 的渲染回调参数被声明为 (session) 的问题, 现与实际调用一致为 (ui, session), 并新增 RenderCallback 类型
* `优化` 插件启用后直接以全局对象 imgui 使用, 由 AutoJs6 注册并在首次调用成员时加载插件, 不再需要 plugins.load; 原有 plugins.load("io.github.supermonster003.autojs6.plugin.imgui") 写法返回同一对象
* `优化` 示例脚本, 使用说明, README 及 TypeScript 声明按全局对象用法更新, 声明文件不再扩展 plugins.load 的重载

# v1.9.4

###### 2026/10/05

* `优化` 插件中心图标采用统一工作台调整后的尺寸, 位置, 亮暗图稿与圆形底色, 保留可重建原稿和参数
* `优化` Android 系统应用信息图标与图标工作台共用图稿和亮暗底色, 保留插件中心透明图稿及现有启动器选项

# v1.9.3

###### 2026/09/19

* `修复` AGP 9.1 构建时的 SDK XML v4 解析警告, 以及 JVM 单元测试误触发 APK 原生库对齐检查的问题 (共享构建插件 1.8.3)
* `优化` compileSdk/targetSdk 升级至 37 (Android 17)

# v1.9.2

###### 2026/09/13

* `修复` 插件中心显示的版本及 ABI 信息与实际安装包不一致的问题
* `修复` 版本日期受构建环境语言影响, 未统一使用英文格式的问题
* `优化` 发布前校验 APK 版本, 签名及变体完整性

# v1.9.1

###### 2026/09/11

* `优化` 构建阶段校验 64 位原生库的 16 KB 内存页对齐及 Manifest 配置, 并输出校验报告

# v1.9.0

###### 2026/08/30

* `新增` launchPrivileged 及 WindowMode.Privileged 后端, 支持 auto/shizuku/root 启动策略及 Session.getBackendInfo 诊断
* `新增` 特权后端复用宿主 Root 及已授权的 Shizuku 服务, 无需单独管理提权
* `新增` Binder Surface v2 协议, 支持由 Root/Shizuku 子进程创建图层并交由宿主渲染
* `新增` 特权后端支持读取 /dev/input 的 Type A/Type B 触摸事件, 采用非独占方式并支持 Passthrough 回调
* `修复` Android 10+ 的 IContentProvider.call 重载选择及 Android 12+ 的外部 Provider 通信问题
* `修复` 特权子进程正常退出时错误提示 "Main thread not allowed to quit" 的问题
* `修复` Broker 绑定及端点注册的权限校验问题, 补充插件权限及重复注册限制
* `优化` 后端能力描述及 TypeScript 声明升级至 schema v2, 支持查询 Root/Shizuku 授权, Binder 传输, 渲染进程及输入路由状态
* `优化` 补充 Android 9 Root 及 Android 12 Shizuku 13.5 环境的宿主集成验证, 覆盖渲染, 触摸输入及退出清理

# v1.8.0

###### 2026/08/30

* `新增` moreTouch 窗口选项及 setMoreTouch 方法, 支持已有手指触摸屏幕时独立操作浮窗按钮
* `新增` BackendStatus 及 getBackendCapabilities, 用于查询窗口后端, 多点触摸, 特权进程及 Docking/Multi-Viewport 状态, 并提供 TypeScript 声明
* `新增` 实验性特权渲染进程, 支持通过 SurfaceControl/EGL 渲染 Dear ImGui 图层及带令牌鉴权的本地 socket 通信
* `新增` /dev/input 事件读取, 支持 16/24 字节事件, Type A/Type B 多点触摸及旋转坐标映射
* `修复` 多点触摸标志动态切换及会话关闭后恢复不完整的问题, 同步更新已有浮窗按钮
* `修复` 特权协议的非法请求校验及超时, 断连, 关闭时的资源清理问题
* `优化` 补充 Android 9 Root 环境的特权渲染及触摸输入验证, 并通过 Android 9/15 设备测试
* `优化` 补充特权后端, Docking/Multi-Viewport 文档及输入协议测试 (特权后端仍为实验原型, 暂不支持由普通脚本选择)

# v1.7.0

###### 2026/08/30

* `新增` TypeScript 声明 types/imgui.d.ts, 覆盖 API, 常量, 会话, 高级组件, DrawList 及各类调用入口
* `新增` 内置示例增加控件总览, 参数调节面板, 日志 HUD, 表格及主题画廊
* `新增` Android Surface 渲染测试, 覆盖初始化, 控件渲染, 截图及关闭
* `新增` GitHub Actions 拉取请求校验及 v* 标签的签名发布流程, 支持签名复验及 APK 上传
* `新增` Dear ImGui 上游源码更新工具, 支持固定标签或提交, 校验和检查及预演
* `修复` 触摸, 输入法, 按键及滚轮事件的线程同步问题, 防止旧会话的延迟事件进入新会话
* `修复` 帧调度误差随运行时间累积的问题
* `优化` Limits 限制及说明, 文本输入上限为 64 KiB, 选择项上限为 512 个, 输入队列上限为 2048 条
* `优化` 构建校验覆盖运行时 API, TypeScript 声明, 示例, 输入队列及上游源码完整性

# v1.6.0

###### 2026/08/30

* `新增` imgui.ref(value) 及 { value: ... } 引用, 用于保存控件状态 (兼容原有 Java 数组方式)
* `新增` logWindow 日志窗口及可堆叠的定时 toast, 支持日志级别颜色, 导出及会话结束时自动清理
* `新增` 基于 Promise 的 alert/confirm/singleChoice/multiChoice 对话框, 支持按队列依次显示
* `新增` statsOverlay 状态面板及 dataTable 表格, 支持阈值着色, 行选择, 增删改查, 工具栏及自定义渲染
* `新增` widget-overview 控件示例及 listExamples/getExampleSource/runExample 方法, 支持宿主发现及运行
* `修复` 会话关闭后待处理的对话框 Promise 未返回取消结果及高级组件未释放的问题
* `修复` 示例源码查询的路径校验问题, 仅允许访问内置示例
* `修复` 较慢设备上恢复 Surface 时可能重复初始化原生上下文的问题
* `优化` 补充 LogLevel/ToastPosition 及 PascalCase 别名, 常量扩展至 35 组
* `优化` 补充 OpenGL ES 3.2 设备的高级组件, 示例及资源清理验证

# v1.5.0

###### 2026/08/30

* `新增` TouchMode.Touchable/Passthrough/Auto 触摸模式, 自动模式支持浮窗空白区域的点击穿透
* `新增` collapse/expand 会话折叠与展开, 迷你悬浮球及可拖动的 addButtonEx 按钮, 支持运行时设置透明度及 FLAG_SECURE
* `新增` imgui.launch 全屏模式及 launchFloaty 悬浮窗模式, 支持多个 begin/withWindow 根窗口
* `新增` 屏幕尺寸适配, AlwaysAutoResize 窗口自适应, iniPath 状态保存及会话事件回调
* `修复` Surface 销毁后 EGL/ImGui 上下文及纹理丢失的问题
* `修复` 自动点击穿透的兼容性问题, 改用 Android 公共 API 并限制最多 64 个交互根窗口
* `优化` JNI 绑定由 186 个扩展至 190 个, 补充会话接口校验
* `优化` 会话关闭时恢复 Activity 标志及系统界面状态, 清理悬浮窗, 触摸代理及独立按钮
* `优化` Manifest 及安装文档明确要求设备支持 OpenGL ES 3.0

# v1.4.0

###### 2026/08/30

* `新增` createTexture 方法, 支持文件路径, 编码字节数组, ByteBuffer, Bitmap, 输入流及 AutoJs6 Image
* `新增` image/imageButton 图像控件, 支持原始尺寸, 宽高比, UV 范围, 着色及背景色
* `新增` AutoJs6 图像及截图纹理转换, 保留调用方持有的原始图像
* `新增` 窗口, 前景及背景 DrawList, 支持线段, 矩形, 圆形, 三角形, 文本, 折线, 贝塞尔曲线及图像
* `修复` Bitmap 纹理上传的行跨度及预乘 Alpha 处理问题, 避免半透明图像出现暗边
* `修复` 绘制完成前提前销毁纹理的问题, 拒绝过期, 已销毁及跨会话的纹理句柄
* `优化` JNI 绑定由 172 个扩展至 186 个, 补充纹理及 DrawList 接口校验
* `优化` 纹理大小校验, 限制编码数据为 128 MiB, 图像为 3200 万像素及 OpenGL 支持的尺寸, 会话结束时自动清理

# v1.3.0

###### 2026/08/30

* `新增` Themes 及 setTheme 方法, 内置 11 套主题, 包含 Pink/Blue/ModernDark/CyanDusk 等预设
* `新增` setStyleColor/setStyleProperties 样式设置, createWindow 支持 theme/appearance/style 及圆角, 边框, 阴影选项
* `新增` 内置约 9800 字符的 CJK 后备字体, 支持缺少 Noto CJK 的系统显示常用中文
* `新增` Fonts/pushFont/popFont/withFont 及 createWindow.fonts, 支持资源或文件字体, 多字体及动态字号
* `新增` Icons 常量及 icon 方法, 内置 38 个 Material Icons 图标
* `修复` 切换主题时样式缩放累积的问题, 保留当前字体, 字号及全局字体缩放
* `优化` JNI 绑定由 167 个扩展至 172 个, 补充主题, 字体接口及内置字体完整性校验
* `优化` 默认及自定义字体自动合并 CJK 后备字形及图标

# v1.2.0

###### 2026/08/30

* `新增` inputText/inputTextMultiline 系统输入法支持, 聚焦时唤起软键盘, 支持中文拼音及退格, 回车, 方向键
* `新增` setKeyboardFocusHere 方法, 支持主动聚焦输入控件并唤起输入法
* `新增` 双指滚动惯性, 支持 fling/flingFriction/flingMinVelocity/flingMaxVelocity 窗口选项
* `新增` 单指长按右键及 beginPopupContextItem/beginPopupContextWindow/withContextItem/withContextWindow 上下文菜单
* `修复` 取消拖动, 双指滚动或切换长按手势时可能误触发点击及右键菜单的问题
* `修复` 创建输入法代理时 Surface 已就绪却未初始化渲染会话的问题
* `修复` 悬浮窗首次请求软键盘时, 输入视图尚未就绪导致请求丢失的问题
* `修复` 启动文档将宿主自动挂载误写为默认行为的问题 (默认使用 plugins.load, 自动挂载为可选设置)
* `优化` verifyImGuiSource 校验覆盖 JNI, Java 及 JavaScript 三层接口
* `优化` 输入法预编辑文本同步, 无需脚本处理拼音组合过程

# v1.1.0

###### 2026/08/30

* `新增` withTable/beginTable 等表格接口, 支持边框, 条纹, 行列冻结及背景色
* `新增` openPopup/withPopup/withPopupModal 等弹窗接口及 withMenuBar/withMenu/menuItem 菜单接口
* `新增` setTooltip/setItemTooltip/withTooltip/withItemTooltip 工具提示接口
* `新增` toggleSwitch 开关控件及 ToggleSwitch 别名
* `新增` 更多控件及文本接口, 包含数值/多行输入框, 列表框, 颜色选择器, 折线图/直方图及垂直滑块
* `新增` 样式及结构接口, 支持颜色/变量栈, 字体缩放, ID 分组, 禁用区域, 缩进及文本对齐
* `新增` getScrollX/Y, getScrollMaxX/Y, setScrollX/Y 及 setScrollHereX/Y 滚动控制接口
* `新增` 控件及窗口状态查询, 包含活动, 编辑, 焦点, 悬停及折叠状态, 并支持鼠标状态, 文本尺寸及帧率查询
* `新增` addInputCharacters/addKeyEvent/sendKey/addMouseWheel/wantTextInput 输入接口
* `新增` 双指纵向滑动滚动窗口内容, 与单指拖动窗口的手势自动区分
* `新增` 常量表扩充至 24 组, 包含子窗口, 弹窗, 表格, 颜色, 样式及输入按键等标志
* `修复` 触摸线程与渲染线程并发访问原生上下文的竞态问题, 交互查询改为帧末快照缓存
* `修复` WantCaptureMouse 及 StyleColorsDark/StyleColorsLight/StyleColorsClassic 的 PascalCase 别名缺失的问题
* `优化` 文档与示例统一为宿主常驻全局对象机制, 不再引导调用 plugins.load
* `优化` 宿主最低版本码及 ABI 列表统一由插件契约提供, 构建时自动读取
* `优化` 全部新增 API 均提供与 Dear ImGui 同名的 PascalCase 别名

# v1.0.0

###### 2026/08/29

* `新增` 全局 imgui 对象, 由宿主自动挂载至脚本引擎
* `新增` 由 Dear ImGui 1.92.9 渲染的透明浮动窗口, 支持配置尺寸/帧率/字体和空白区域拖动
* `新增` 即时模式窗口及布局, 文本, 输入, 选择, 颜色, 进度, 树形节点, 标签页, 主题和演示接口
* `新增` 布尔/整数/浮点数/字符串和颜色可变引用, 用于保存有状态控件的数据
* `新增` 插件信息/使用说明/README 和 CHANGELOG 的十种语言本地化
* `依赖` 附加 Common Plugin API, 用于插件发现元数据
* `依赖` 附加 Kotlin 标准库与 Parcelize 运行时版本 2.2.21
* `依赖` 附加 Apache Commons Compress 版本 1.28.0 及 XZ for Java 版本 1.10, 用于构建工具
* `依赖` 附加 JUnit 版本 4.13.2, 用于插件契约测试
