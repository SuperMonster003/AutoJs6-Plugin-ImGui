ImGui プラグインは Dear ImGui の即時モード UI を AutoJs6 のスクリプトに提供します. スクリプトはグローバルオブジェクト `imgui` を通じて, フローティングウィンドウ, AutoJs6 の現在の画面, 全画面レイヤーにウィジェットを描画できます. デバッグパネル, パラメーター調整, 状態表示などの軽量な画面に向いています.

### はじめに

1. AutoJs6 のプラグインセンターで本プラグインが有効になっていることを確認します.
2. スクリプトで `imgui.runExample("widget-overview")` を実行して内蔵サンプルを開きます. 初めてフローティングウィンドウを開くときは, 表示に従って AutoJs6 にフローティングウィンドウの権限を付与してください.
3. 以下の例を参考に, `imgui.createWindow` で独自のウィンドウを作成します.

### 主な機能

- **3 種類のウィンドウ**: フローティングウィンドウ (`launchFloaty`), AutoJs6 の現在の画面への全画面描画 (`launch`), Shizuku または Root で起動する特権レイヤー (`launchPrivileged`).
- **ウィジェット**: ボタン, スライダー, 入力欄, テーブルなど 60 種類以上のウィジェットと, メニュー, ポップアップ, ツールチップ. `withWindow` や `withTable` などのヘルパーが開始と終了の呼び出しを対にします.
- **既製のコンポーネント**: ログウィンドウ (`logWindow`), トースト (`toast`), Promise を返すダイアログ (`alert`, `confirm` など), フレームレートパネル, データテーブル.
- **外観**: 内蔵テーマ (`Themes`) と外観プリセット (`Appearance`). TTF または OTF フォントを読み込め, よく使う簡体字中国語の字形と Material アイコンを内蔵しています.
- **画像と描画**: `createTexture` で画像やスクリーンショットをテクスチャとして表示し, 描画リストで線, 図形, 文字, 画像を描けます.
- **セッション制御**: 実行中にタッチの透過, 透明度, スクリーンショット防止を切り替え, ミニフローティングボールに折りたたみ, ウィンドウ配置を保存し, ウィンドウを画像として取得できます.
- **内蔵サンプル**: 実行できるサンプルが 10 個あり, `imgui.listExamples()` で一覧を, `imgui.getExampleSource(name)` でソースを確認できます.

### スクリプトでの使い方

次のスクリプトはトグル, スライダー, ボタンのあるフローティングウィンドウを開きます. 描画コールバックは毎フレーム呼ばれ, ウィジェットは毎フレーム描き直します. 保持する値は `imgui.ref` で作成します:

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

内蔵サンプルを一覧表示し, その 1 つを開きます (3 秒後に自動で閉じます):

```js
console.log(imgui.listExamples().join(", "));
imgui.runExample("widget-overview", { autoCloseMs: 3000 });
```

- `createWindow` のオプションのサイズと位置の単位は dp, フレーム内の座標とサイズの単位は px で, `ui.dp()` と `ui.px()` で換算します.
- AutoJs6 では同時に 1 つのセッションしか実行できず, 新しいセッションは古いセッションを閉じます. 1 つのセッションで複数のルートウィンドウを提出できます.
- `imgui` は Rhino スクリプトでのみ使用できます. Node.js と Bun のスクリプトは `engines.execScript` でウィンドウを開く Rhino スクリプトを起動し, `events.broadcast` で通信できます.

### 動作要件

- Android 7.0 以降, AutoJs6 6.8.0 以降, OpenGL ES 3.0 に対応した端末.
- フローティングウィンドウには AutoJs6 のフローティングウィンドウの権限が必要です. 特権レイヤーには AutoJs6 で Shizuku または Root を設定しておく必要があり, フローティングウィンドウの権限は不要です.

### よくある質問

**一部の文字が `?` と表示される理由**

内蔵フォントは常用の簡体字中国語, かな, CJK 句読点のみを収録しているため, 繁体字専用の字, 難読字, ハングルは `?` と表示されます. `createWindow` のオプションに `systemCjkFont: true` を渡すとシステムが不足する文字を描画し, `fontPath` で TTF または OTF フォントを読み込むこともできます.

**新しいウィンドウを開くと既存のウィンドウが閉じる理由**

AutoJs6 では ImGui のセッションを同時に 1 つしか実行できず, 新しいセッションは他のスクリプトのものも含めて古いセッションを閉じます. 複数のパネルが必要な場合は, 1 つのセッションの描画コールバックで `withWindow` を使って複数のルートウィンドウを提出してください.

API の全体は [AutoJs6 ドキュメント > ImGui](https://supermonster003.github.io/AutoJs6-Documentation/#/imgui) を, その他の情報は [プロジェクトホームページ](https://github.com/SuperMonster003/AutoJs6-Plugin-ImGui) を参照してください.
