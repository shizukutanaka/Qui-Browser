# Qui Browser 機能地図（FEATURE-MAP）

この文書は、曖昧なバグ報告を受けたエージェントが自力で該当機能へ辿り、再現できるようにするための地図である。
記載は現行コード（`index.html` / `src/main.js` / `src/app.js` / `src/vr/` / `public/`）の実測に基づく。コードに存在しない機能は載せていない。

**現行の約束（地図の前提）**

- 提供形態は WebXR PWA。`public/manifest.json` は `display: "standalone"`、`start_url: "./"`。サービスワーカーは `public/service-worker.js`。
- ランディングページは 2D DOM、VR 本体は `VRApp` が作る Three.js/WebXR シーン。VR 内 UI はほぼ CanvasTexture メッシュであり、ブラウザ DOM には出ない。
- ローカル永続化は少なくとも `qui-browser:settings`（VR 設定）、`qui-browser:a11y`（2D アクセシビリティ）、`qui-browser:lang`（言語）、`qui-browser:tabSession`（タブ復元）を使う。ブックマーク/履歴は `BookmarkStore` 側の localStorage に保存される。
- Web ページ本体の描画には限界がある。`WebPanel` はクロスオリジンのページ画像を VR テクスチャに合成できないため、実際には「ブラウザ chrome（URL バー等）+ リーダー表示 + 非表示 iframe」の構成である。CORS 非対応サイトは直接取得できず、リーダープロキシ設定が必要になる場合がある。
- ランディングの機能カードには Multiplayer / AI Recommendations /「12 gesture patterns」という宣伝文があるが、現行 `src/` にはマルチプレイヤーや AI レコメンドの実装経路はなく、ハンドジェスチャの検出名は 6 種類である。これらは利用可能な機能としては載せない。

**見方**

- 「到達方法」は「どの画面で、どの入力を使い、何を選択するか」の粒度。
- 「識別子」は DOM の id/class、Three.js の `mesh.name` / `group.name`、主要クラス・メソッド、永続化キー、音声コマンドの登録名。
- VR 内の選択は、特に断らない限り「コントローラーレイで対象を指して trigger（select）」「ゲーズドウェル有効時は見つめて選択」「対応キー/ボタンを押す」のいずれかである。
- 音声コマンドの正確な発話パターンは非常に多い（`src/vr/input/VoiceCommands.js` に 300 件以上の `registerCommand` がある）。ここでは機能への入口と登録名を示し、発話文言の厳密な一覧は同ファイルの `patterns` を一次情報とする。実行時の discovery は音声で「ヘルプ」「コマンド一覧」と言うと `help` コマンドが読み上げる。

---

## 1. 画面と領域の一覧

### 1.1 2D ランディング / PWA 起動画面

| 画面/領域             | 到達方法                                 | 識別子                                                                                                                                 |
| --------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ローディング画面      | `/` 初回読み込み時                       | `#loadingScreen`、`.loading-spinner`、`.loading-text`                                                                                  |
| ランディング本体      | WebXR 非対応でも表示                     | `#app-container`、`.header`、`.main-content`                                                                                           |
| ヒーロー領域          | ランディング中央                         | `.hero-title`（`data-i18n="hero.title"`）、`.hero-subtitle`（`hero.subtitle`）                                                         |
| VR 入場 CTA           | ヒーローのボタン                         | `#enterVRButton`（`data-i18n="cta.enterVR"`）。クリックで `enter-vr` CustomEvent                                                       |
| 浮動 VR ボタン        | WebXR VR 対応確認後のみ表示              | `#vrFloatingButton`。初期は非表示、`main.js` が `display:flex` にする                                                                  |
| 機能カード            | ヒーロー下の grid                        | `.features-grid`、`.feature-card`、i18n キー `feat.perf.*` / `feat.hand.*` / `feat.audio.*` / `feat.ime.*` / `feat.mp.*` / `feat.ai.*` |
| 2D ユーティリティバー | ページ下部                               | `#a11yContrast`（高コントラスト）、`#a11yText`（大きな文字）、`#langToggle`（日本語/English）                                          |
| 2D エラートースト     | VR 入場失敗時                            | `#vr-error-toast`（`role="alert"`、`showVRError`）                                                                                     |
| オフラインページ      | サービスワーカーの offline fallback      | `public/offline.html`                                                                                                                  |
| スタートページ        | VR 内新規タブのタイル/初期ナビゲーション | `public/start.html`（Qui Browser ガイド兼サンプル記事）                                                                                |

補足: PWA standalone 起動かつ immersive-vr 対応なら、`main.js` が約 200ms 後に自動で `enter-vr` を発火する。失敗しても手動ボタンは残る。

### 1.2 VR シーンの固定領域

| 画面/領域               | 到達方法                                                      | 識別子 / 実装                                                                                                              |
| ----------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| VR セッション本体       | `#enterVRButton` / `#vrFloatingButton` / PWA 自動入場         | `src/vr/VRApp.js`、`VRButton.createButton(renderer)`、WebXR `sessionstart` / `sessionend`                                  |
| プレイヤーリグ          | 常時（内部座標の基点）                                        | `playerRig`（`playerRig.name`）                                                                                            |
| ホーム環境              | VR 入場後、`enableHomeEnvironment` ON のとき                  | `homeEnvironment`、`floor`。床はテレポート先。初期位置付近にリセンター用ウェルカムパネルあり                               |
| 設定パネル              | コントローラー utility 手 `faceB(Y)` / `menu`、設定操作、音声 | `settingsPanel`。初期位置 `(-1.4, 1.5, -2.0)`。`src/vr/ui/settingsControls.js` + `settingsLayout.js`                       |
| ブラウザウィンドウ      | `enableWebPanel` ON かつタブあり                              | `tabManagerRoot`、`WebPanel.group`。初期位置 `(0,1.5,-2)`                                                                  |
| タブストリップ          | ブラウザパネル直上                                            | `tabStrip`（`TabManager`）。幅/高さ定数は `src/vr/browser/panelGeometry.js`                                                |
| ブックマーク/履歴パネル | utility 手 `faceA(X)`、設定の Bookmarks アクション            | `bookmarkPanel`（`BookmarkPanel`）                                                                                         |
| VR キーボード           | URL バー選択、utility 手 stick click、音声 `keyboard`         | `vrKeyboard`、候補行 `candidatesRow`、サジェスト行 `suggestionsRow`（`src/vr/input/JapaneseIME.js` / `keyboardLayout.js`） |
| ゲーズレティクル        | `enableGazeDwell` ON                                          | `gazeReticle`（カメラ子、2m 前方）                                                                                         |
| キャプションパネル      | `enableCaptions` ON                                           | `captionPanel`（カメラ子。高さ初期 `-0.55m`）                                                                              |
| 没入動画                | 設定 Audio & Media の `360° Video`、音声 `video-*`            | 球体メッシュ + HUD `immersiveVideoControls`。HUD はカメラ子 `(0,-0.6,-1.6)`                                                |
| トースト                | 各種通知時                                                    | `VRApp.showVRToast()` が作るカメラ追従メッシュ。同時に caption/haptic/SemanticDOM にミラー                                 |
| 支援技術用 DOM ミラー   | アプリ起動時（不可視）                                        | `div[data-qui-semantic-dom]`、caption `role="status"`、alert `role="alert"`、settings `role="region"`（`SemanticDOM`）     |

### 1.3 設定パネルのタブ構成

`layoutSettingsPanel` は 1 行のタブ + 選択中セクションだけを表示する。初期オープンは `settings.openSettingsSections = ['settings.section.a11y']`。

| セクションタブ     | i18n id                       | 収録コントロール                                                                                                                |
| ------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Accessibility      | `settings.section.a11y`       | Captions / Gaze Select / Voice Commands / High Contrast / Haptics、Caption Hold/Size/Height、Gaze Time/Grace Time               |
| Movement & Comfort | `settings.section.locomotion` | Teleport / Snap Turn / Smooth Move / Southpaw / Comfort、Snap Angle / Move Speed / Dead Zone、Comfort プリセット cycle          |
| Display            | `settings.section.display`    | Foveation / Curved / Follow View / Home Environment、Panel Dist                                                                 |
| Browsing           | `settings.section.browsing`   | Web Browser Panel / Private / Restore Tabs、Reader Text Size、Search cycle、Clear History / Reader Proxy / Bookmarks アクション |
| Audio & Media      | `settings.section.audio`      | Sound Volume、360° Video アクション                                                                                             |
| Other              | `settings.section.other`      | セクション指定漏れの予備タブ。現行宣言では通常は出ない（未配置コントロールができた場合だけ追加）                                |

---

## 2. 機能ごとの到達方法

### 2.1 VR 入退場・空間移動

| 機能                       | UI での到達方法                                                                  | 識別子                                                                                  | 備考                                                                       |
| -------------------------- | -------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| VR 入場                    | 2D `#enterVRButton` または `#vrFloatingButton` を押す。PWA standalone は自動試行 | `enter-vr` CustomEvent、`VRButton.createButton`、`onVRSessionStart()`                   | WebXR 非対応なら 2D トーストで説明                                         |
| VR 退場                    | ヘッドセット/OS 側のセッション終了。アプリ内に専用「Exit VR」ボタンは未確認      | WebXR `sessionend`、`onVRSessionEnd()`                                                  | Escape はデスクトップ側のアプリ dispose であり、通常の VR 退場 UI ではない |
| ホーム環境表示             | 設定 Display → Home Environment トグル                                           | `enableHomeEnvironment`、`homeEnvironment`                                              | OFF でも teleport 用 floor オブジェクト自体は残る設計                      |
| リセンター                 | pointer 手 thumbstick click、またはホームの Recenter パネル選択、音声 `recenter` | `recenter()`、`vr.msg.recenterLabel`                                                    | 位置と向きを原点へ戻す                                                     |
| テレポート移動             | controller squeeze を押して狙い、離して移動                                      | `enableTeleport`、`updateTeleport()`、`floor`、teleport marker                          | 床との ray 交差が必要。移動後 caption/haptic                               |
| スナップターン             | turn 手 thumbstick を左右へ倒す                                                  | `enableSnapTurn`、`snapTurnAngle`、`snapTurn(direction, hand)`                          | latch しきい値 0.7、解除 0.3。初期 30°                                     |
| スムーズ移動               | 設定 Movement & Comfort → Smooth Move ON → move 手 thumbstick 前後左右           | `enableSmoothMove`、`smoothMoveSpeed`、comfort `externalMotion` / `externalMotionLevel` | 初期 OFF。有効化時に OS reduced-motion を見て警告トースト                  |
| パネル移動（grab-to-move） | ブラウザパネル下部の細いバーを選択し、trigger を保持したまま動かす。離して終了   | `webPanelMoveBar`、`WindowManager.beginGrab/endGrab`                                    | 可視バーより hit 領域が広い                                                |
| Follow View                | 設定 Display → Follow View トグル                                                | `enableWindowFollow`、`WindowManager`                                                   | 初期 OFF。アクティブパネルを視線方向へ追従                                 |
| Curved panel               | 設定 Display → Curved トグル                                                     | `enableCurvedPanel`、`TabManager.setCurved` / `WebPanel.setCurved`                      | 初期 OFF                                                                   |
| パネル距離                 | 設定 Display → Panel Dist ステッパー                                             | `windowDistance`、`WindowManager.setDistance`                                           | 0.6〜6.0m、0.2m 刻み、初期 2.0m                                            |

### 2.2 ブラウジング（タブ/URL/ナビゲーション）

| 機能                     | UI での到達方法                                                                                | 識別子                                                                               | 備考                                                               |
| ------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| Web ブラウザパネル有効化 | 設定 Browsing → Web Browser Panel トグル                                                       | `enableWebPanel`、`_onWebPanelToggleChanged`                                         | 現行既定 ON。OFF にするとブラウザ系は無効化される                  |
| 新規タブ                 | タブストリップ右端 `+` を選択、音声 `new-tab` / `new-tab-with`                                 | `TabManager.newTab()`、strip メッシュ `tabStrip`                                     | 最大 8 タブ。超過時は状態通知                                      |
| タブ切替                 | タブストリップ上のタブ名を選択、音声 `tab-select` / `next-tab` / `prev-tab` 等                 | `TabManager.setActive(index)`                                                        | active tab の描画色が変わる                                        |
| タブを閉じる             | タブ右端の赤い `✕` 領域を選択、音声 `close-tab` / `close-all-tabs` 等                          | `TabManager.closeTab(index)`                                                         | pinned tab には `✕` が出ず、close も拒否                           |
| 閉じたタブを復元         | 音声 `reopen-tab`                                                                              | `_closedStack`、`TabManager`                                                         | メモリ内のみ、最大 10。private タブは積まない                      |
| URL/検索語入力           | chrome バーの URL 領域を選択 → VR キーボードで入力 → Enter(⏎)                                  | `webPanelChrome`、`_onChromeSelect`、`_requestVRKeyboardInput`、i18n `vr.prompt.url` | 非 URL 入力は `searchEngine` の検索 URL へ解決（`urlResolver.js`） |
| 戻る/進む                | chrome `◀`/`▶`、pointer 手 `faceB`=back / `faceA`=forward、音声 `back` 等                      | `WebPanel.back()` / `forward()` / `goBack()` / `goForward()`                         | パネル内履歴。ボタンは不可能時に淡色表示                           |
| 再読み込み/停止          | chrome `↺`。読み込み中は同位置が `✕` になり停止                                                | `WebPanel.reload()` / `stop()`                                                       |                                                                    |
| ページ読み取り           | URL 入力/タイル選択で自動                                                                      | `WebPanel.navigate()` → `_loadUrl()` → `_loadReaderText()`、`extractReadableText`    | 5 秒タイムアウト。CORS/プロキシ失敗時は honest error 状態          |
| トップサイト             | 新規タブの empty 状態でタイルを選択                                                            | `topSitesProvider`、top site tile hit test                                           | 履歴の frecency 由来。履歴なしなら `start.html` タイル             |
| ページ内スクロール       | リーダー右下 `▲` / `▼` を選択、音声 `scroll-up` / `scroll-down` 等                             | `webPanelContent`、`_onContentSelect`、reader hit test、`scrollContent`              | ページ単位ジャンプ。スクロール矢印は overflow 時のみ描画           |
| ページ内検索             | 音声 `find-in-page`、次/前は `find-next` / `find-prev`                                         | `_findMatches`、`_findIndex`、`_lastFindQuery`                                       | 現在マッチは橙、その他は黄色で行背景表示                           |
| 読み上げ                 | 音声 `read-aloud` / `stop-reading` / `pause-reading` / `resume-reading` 等                     | `VoiceCommands` の speech synthesis / reader API                                     | 行・段落・文・単語・文字単位のコマンド群もある                     |
| ブックマーク追加/解除    | chrome 右側の `☆/★`、音声 `bookmark-page` / `unbookmark-page`                                  | `WebPanel.onToggleBookmark`、`VRApp._toggleBookmark`                                 | 追加済みなら★、解除で☆                                             |
| ブックマーク/履歴を開く  | utility 手 `faceA(X)`、設定 Browsing → Bookmarks、音声 `bookmarks` / `bookmarks-open`          | `bookmarkPanel`、`BookmarkPanel.toggle()`                                            |                                                                    |
| 履歴消去                 | 設定 Browsing → Clear History、音声 `clear-history`                                            | `vr.settings.clearHistory`、`_clearBrowsingHistory()`                                | 常時アクション表示                                                 |
| リーダープロキシ設定     | 設定 Browsing → Reader Proxy → VR キーボードで URL 入力。空 Enter で解除                       | `vr.settings.readerProxy`、`readerProxyUrl`、`_requestReaderProxyInput()`            | http/https のみ、認証情報付き URL は拒否                           |
| プライベートモード       | 設定 Browsing → Private トグル、音声 `private-mode` / `private-mode-off`                       | `privateMode`、`_applyPrivateMode`、strip の PRIVATE chip                            | ON の間に開いたタブだけ private。履歴保存・タブ復元対象外          |
| タブ復元                 | 設定 Browsing → Restore Tabs トグル、音声 `restore-session` / `save-session` / `clear-session` | `restoreTabs`、`qui-browser:tabSession`、`serializeTabSession`                       | private/non-http は除外、最大 8                                    |
| 検索エンジン切替         | 設定 Browsing → Search cycle、音声 `search-engine`                                             | `searchEngine`、`SEARCH_ENGINES = duckduckgo/google/bing/ecosia`                     | 既定 duckduckgo                                                    |
| リーダー文字サイズ       | 設定 Browsing → Reader Text Size ステッパー                                                    | `readerTextScale`、`TabManager.setReaderScale`                                       | 0.5x〜2.0x、0.25 刻み                                              |
| ブラウザパネルを閉じる   | chrome 右端 `✕`                                                                                | `WebPanel.hide()`                                                                    | タブ自体の close とは別。パネルの表示/非表示挙動は再現時に注意     |

### 2.3 タブ操作の詳細（音声中心）

タブストリップ上で直接できるのは「選択」「閉じる」「+ で新規」まで。並べ替え・ピン・複数閉じる・タブ名選択などは音声コマンドが主経路である。

| 機能              | 音声登録名（`registerCommand`）                                                                                                       | 識別子/実装             |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| 番号/名前で開く   | `open-tab-n`、`tab-select`、`tab-by-name`、`last-tab-switch`                                                                          | `connectBrowser` 内     |
| 番号/名前で閉じる | `close-tab-ordinal`、`close-tab-by-name`、`tab-close-n`                                                                               | `connectBrowser` 内     |
| タブ一覧/状態     | `tabs-list`、`tab-status`、`describe-tab`、`tab-meta`、`tab-title-n`、`peek-tab` / `peek-tab-n`                                       | `connectBrowser` 内     |
| ピン              | `pin-active`、`unpin-active`、`pin-all`、`unpin-all`、`pin-tab-by-name`、`tab-pin-n`、`pin-select`、`pin-status`、`pin-list`          | pinned は ◈。close 不可 |
| 並べ替え          | `move-tab-left/right`、`move-tab-n`、`move-tab-start/end`、`move-tab-to-n`、`sort-tabs`                                               | `connectBrowser` 内     |
| まとめて閉じる    | `close-other-tabs`、`close-tabs-right/left`、`close-duplicate-tabs`、`close-unpinned-tabs`、`close-normal-tabs`、`close-private-tabs` | `connectBrowser` 内     |
| 複製              | `duplicate-tab`                                                                                                                       | `connectBrowser` 内     |
| 再読み込み        | `reload-tab-n`、`reload-all`                                                                                                          | `connectBrowser` 内     |
| 最近閉じたタブ    | `closed-list`、`reopen-all`                                                                                                           | `_closedStack`          |
| プライベート情報  | `private-count`、`private-list`、`privacy-status`                                                                                     | `connectBrowser` 内     |

### 2.4 ブックマーク/履歴パネル

| 機能                 | UI での到達方法                                                      | 識別子                                                                                           | 備考                                           |
| -------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| パネル開閉           | utility 手 `faceA(X)` / 設定 Browsing → Bookmarks / 音声 `bookmarks` | `bookmarkPanel`、`BookmarkPanel.toggle()`                                                        |                                                |
| タブ切替             | パネル上部の `Bookmarks` / `History` タブを選択                      | `BookmarkPanel.mode`（`'bookmarks'` / `'history'`）、i18n `vr.bookmarks.tabBookmarks/tabHistory` |                                                |
| 行を開く             | 行本体を選択                                                         | `onSelect(url)` → ブラウザ navigate                                                              |                                                |
| ブックマーク削除     | Bookmarks モードで行右端の `✕` 領域を選択                            | `BookmarkStore.removeBookmark`                                                                   | History は read-only                           |
| スクロール           | パネル右下の `▲/▼` 領域を選択                                        | `scrollUp` / `scrollDown` hit actions                                                            | `VISIBLE_ROWS` を超えた時だけ有効              |
| 履歴/Bookmark 検索   | 音声 `history-search` / `bookmark-search`                            | `connectBrowser` の検索コマンド                                                                  |                                                |
| 全ブックマークを開く | 音声 `open-all-bookmarks`                                            | `connectBrowser`                                                                                 | タブ上限との相互作用に注意                     |
| ブックマーク全削除   | 音声 `clear-bookmarks`                                               | `connectBrowser`                                                                                 | 破壊的操作。確認挙動はコード側 `action` を見る |

### 2.5 VR キーボード / 日本語 IME

| 機能                  | UI での到達方法                                                                      | 識別子                                                             | 備考                                                |
| --------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------ | --------------------------------------------------- |
| キーボード表示        | URL バー/Reader Proxy/360° Video URL を選択、utility 手 stick click、音声 `keyboard` | `vrKeyboard`、`VRJapaneseKeyboard.show()`                          |                                                     |
| キー入力              | 各キーを選択                                                                         | キー mesh は `registerInteractable`、handler `onKeyPress(k.label)` | レイアウトは `keyboardLayout.js`                    |
| ローマ字→ひらがな     | 英字キーを順に選択                                                                   | `JapaneseIME.compositionBuffer`、`convertRomajiToHiragana`         | モード初期は hiragana                               |
| カタカナ切替          | `⇧`（内部 label `shift`）                                                            | `inputMode = 'katakana'`、mode badge `ひ/カ/漢`                    | ラッチ表示あり                                      |
| 漢字変換              | `␣`（内部 label `space`）または `変換`                                               | `convertToKanji()`、候補行 `candidatesRow`                         |                                                     |
| 候補確定              | 候補行の候補を選択                                                                   | `confirmSelection()`                                               |                                                     |
| 入力確定              | `⏎`（内部 label `enter`）                                                            | `_onConfirmCallback` / host の one-shot callback                   | URL 入力なら navigate、proxy 入力なら proxy 設定    |
| キャンセル/閉じる     | `✕`（内部 label `esc`）                                                              | `hide()`、`onCancel`                                               | 入力を確定せず閉じる                                |
| 1 文字削除            | `back` キー                                                                          | composition buffer の backspace                                    |                                                     |
| URL サジェスト        | URL 入力中に候補行のサジェストを選択                                                 | `suggestionsRow`                                                   | 選択時点で残り入力を skip して confirm する経路あり |
| デスクトップ fallback | 非 VR 環境で URL 入力要求が発生                                                      | `window.prompt`                                                    | 実験/デバッグ用。immersive VR 内では使えない        |

### 2.6 コントローラー / ハンド / ゲーズ / 触覚

| 機能                     | UI での到達方法                                      | 識別子                                                           | 備考                                                                                           |
| ------------------------ | ---------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| コントローラー選択       | 対象を指して trigger                                 | `onControllerSelect`、interactables registry、`qui-select` event | hover も同じ registry                                                                          |
| ゲーズ選択               | 設定 Accessibility → Gaze Select ON → 対象を見続ける | `enableGazeDwell`、`GazeInteraction`、`gazeReticle`              | 既定 OFF。dwell 1500ms、grace 300ms                                                            |
| ゲーズ時間               | 設定 Accessibility → Gaze Time                       | `gazeDwellTime`                                                  | 500〜3000ms、250ms 刻み                                                                        |
| ゲーズ猶予               | 設定 Accessibility → Grace Time                      | `gazeGraceTime`                                                  | 0〜600ms、50ms 刻み                                                                            |
| ハンドトラッキング       | WebXR hand tracking 対応デバイスで VR 入場           | `src/vr/interaction/HandTracking.js`、`onGesture`                | sessionstart 後に初期化                                                                        |
| ピンチ                   | 手で pinch                                           | gesture `pinch`。開始 0.02m / 解除 0.035m hysteresis             | spatial click 音 + haptic に接続                                                               |
| グラブ                   | 未確認                                               | `onGesture('grab')` という callback 登録はある                   | 現行 `detectGesture` は `grab` を返さないため、実際に発火する到達経路は未確認。UI 選択割当なし |
| ポイント                 | 手で point                                           | gesture callback `point`                                         | 現行は debug ログ中心。UI 操作割当なし                                                         |
| その他ジェスチャ         | `open` / `fist` / `peace` / `thumbsup`               | `detectGesture`                                                  | 検出はあるが、VRApp 側の機能割当は未接続                                                       |
| サウスポー               | 設定 Movement & Comfort → Southpaw                   | `southpaw`                                                       | pointer/utility hand を左右入替                                                                |
| 触覚フィードバック       | 設定 Accessibility → Haptics                         | `enableHaptics`、`HapticFeedback`                                | ボタン/選択/teleport 等で click/impact パターン                                                |
| コントローラー dead zone | 設定 Movement & Comfort → Dead Zone                  | `controllerDeadZone`                                             | 0〜0.5、0.05 刻み、初期 0.15                                                                   |

#### コントローラーボタン割当（`southpaw=false` の通常手）

| 手/ボタン                     | 動作                                 |
| ----------------------------- | ------------------------------------ |
| 右（pointer）`faceA`          | ブラウザ forward                     |
| 右（pointer）`faceB`          | ブラウザ back                        |
| 右（pointer）thumbstick click | リセンター                           |
| 左（utility）`faceA` (X)      | ブックマーク/履歴パネル開閉          |
| 左（utility）`faceB` (Y)      | 設定パネル開閉                       |
| 左（utility）`menu`           | 設定パネル開閉                       |
| 左（utility）thumbstick click | VR キーボード表示/非表示             |
| squeeze/grip 押下→解放        | テレポート照準→移動                  |
| trigger/select                | interactable 選択、grab-to-move 終了 |
| thumbstick 左右               | スナップターン                       |
| thumbstick 前後左右           | Smooth Move ON 時のみ連続移動        |

### 2.7 アクセシビリティ / 表示 / 快適性

| 機能                   | UI での到達方法                                                                                         | 識別子                                                                              | 備考                                                 |
| ---------------------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------- |
| 高コントラスト         | 2D `#a11yContrast`、設定 Accessibility → High Contrast、音声 `high-contrast`                            | `qui-browser:a11y` の `highContrast`、`prefersHighContrast()`、`_applyHighContrast` | OS `prefers-contrast` / forced-colors も OR で効く   |
| 大きな文字             | 2D `#a11yText`                                                                                          | `largeText`、`LARGE_TEXT_SCALE=1.3`、`largeTextScale()`                             | VR の captionScale 初期値にも影響                    |
| reduced motion         | OS 設定（アプリ内トグルなし）                                                                           | `osReducedMotion()`、`a11y-reduced-motion` body class                               | gaze confirmation を静止表示化、smooth move 警告など |
| キャプション           | 設定 Accessibility → Captions                                                                           | `enableCaptions`、`CaptionSystem`、`captionPanel`                                   | 既定 OFF                                             |
| キャプション保持時間   | 設定 Accessibility → Caption Hold                                                                       | `captionDuration`                                                                   | 2〜60 秒、2 秒刻み、初期 5                           |
| キャプションサイズ     | 設定 Accessibility → Caption Size                                                                       | `captionScale`                                                                      | 0.5x〜3.0x、0.25 刻み                                |
| キャプション高さ       | 設定 Accessibility → Caption Height                                                                     | `captionHeight`                                                                     | -0.85〜-0.25m、0.1m 刻み、初期 -0.55                 |
| コンフォート           | 設定 Movement & Comfort → Comfort                                                                       | `enableComfort`、`ComfortSystem.setEnabled`                                         | vignette/FOV の master switch                        |
| コンフォートプリセット | 設定 Movement & Comfort → Comfort cycle、デスクトップ `C`、音声 `comfort-preset` / `motion-sensitivity` | `motionSensitivity`、`COMFORT_PRESETS = sensitive/moderate/tolerant/disabled`       | 初期 moderate                                        |
| FFR                    | 設定 Display → Foveation、デスクトップ `F`                                                              | `enableFFR`、`ffrSystem`                                                            | sessionstart で 0.5 を有効化。sessionend で無効化    |
| 音量                   | 設定 Audio & Media → Sound Volume、音声 volume/mute 系                                                  | `masterVolume`、`SpatialAudio.setMasterVolume`                                      | 0〜100%、10% 刻み                                    |
| 通知の非視覚ミラー     | 自動                                                                                                    | `SemanticDOM.announceCaption/announceAlert`、`notifyCrossModal`                     | VR toast は caption/haptic/ARIA live にも送られる    |

### 2.8 音声コマンド / 読み上げ

| 機能               | 到達方法                                            | 識別子                                                                                          | 備考                                          |
| ------------------ | --------------------------------------------------- | ----------------------------------------------------------------------------------------------- | --------------------------------------------- |
| 音声コマンド有効化 | 設定 Accessibility → Voice Commands                 | `enableVoice`、`_onVoiceToggleChanged`、`VoiceCommands`                                         | 既定 OFF。初回は microphone permission が必要 |
| コマンド一覧       | 音声で「ヘルプ」「コマンド一覧」など                | `registerCommand('help')`                                                                       | scoped help は `scoped-help`                  |
| ブラウザ操作       | 音声で URL/ナビゲーション/スクロール/タブ操作を話す | `connectBrowser` 内の `navigate`、`back`、`refresh`、`scroll-down/up`、`new-tab`、多数の tab 系 | 正確な発話は各 `patterns`                     |
| 読み上げ           | 音声で読み上げ開始/停止/再開/速度変更を話す         | `read-aloud`、`stop-reading`、`pause-reading`、`resume-reading`、`speech-faster/slower`         | TTS 読み上げ                                  |
| 文書ナビゲーション | 音声で行/段落/文/単語/文字/見出し移動を話す         | `next-line/prev-line`、`next-paragraph/prev-paragraph`、`next-sentence/prev-sentence`、他多数   |                                               |
| 状態確認           | 音声で「どこ」「タブ状態」などを話す                | `where-am-i`、`tab-status`、`settings-status`、`privacy-status`、`loading-status`、他多数       |                                               |
| 音量/ミュート      | 音声で音量上下/ミュート/解除を話す                  | `onVolume`/`onMute` 配線。登録名は volume/mute 系 `registerCommand`                             | 設定 stepper と同じ masterVolume              |
| 映像操作           | 音声で動画再生/停止/シーク/状態確認を話す           | `video-toggle`、`video-stop`、`video-seek`、`video-status`                                      |                                               |
| 認識不能/失敗      | コマンドが解釈できない/実行失敗                     | `onCommandFailed`、speech message「コマンドが認識できませんでした」等                           |                                               |
| 音声の言語         | 自動/音声言語切替コマンド                           | `language-switch`、`language-status`                                                            | Web Speech API 依存                           |

重要な注意: `VoiceCommands.js` には説明文が "Would …" や "Honest answer …" のコマンドもある。機能名が登録されていることと、実際に対象機能が実装済みであることは同義ではない。再現前に該当 `action` が `tabManager`/settings/実 subsystem を呼んでいるか確認する。

### 2.9 没入 360°/180° 動画

| 機能          | UI での到達方法                                                    | 識別子                                                                        | 備考                                |
| ------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------- | ----------------------------------- |
| 動画を開く    | 設定 Audio & Media → 360° Video → VR キーボードで URL 入力 → Enter | `vr.settings.video360`、`_launchImmersiveVideo()`、`vr.prompt.videoUrl`       |                                     |
| 再生/一時停止 | カメラ追従 HUD の左ボタン、音声 `video-toggle`                     | `immersiveVideoControls`、button label `vr.video.play/pause`、`togglePause()` | autoplay 拒否時は Play のままになる |
| 終了          | HUD の右ボタン、音声 `video-stop`                                  | label `vr.video.exit`、`stop()`                                               |                                     |
| シーク        | 音声 `video-seek`（例: 秒数+戻る/進む系パターン）                  | `seek(deltaSeconds)`                                                          |                                     |
| フォーマット  | URL から自動判別                                                   | `detectVideoFormat`、`buildVideoSphereGeometry`、`eyeUVTransform`             | 360/180、mono/stereo                |
| 自動一時停止  | XR visibilitychange / document hidden                              | `ImmersiveVideo` の visibility 配線                                           |                                     |
| 失敗          | bad URL/CORS/codec                                                 | `onError`、`vr.error.videoLoadFailed`                                         | HUD Exit は残る                     |

### 2.10 パフォーマンス / 開発者向け

| 機能                   | 到達方法                                 | 識別子                                                                              | 備考                                   |
| ---------------------- | ---------------------------------------- | ----------------------------------------------------------------------------------- | -------------------------------------- |
| パフォーマンス monitor | デスクトップで `P`                       | `vrApp.togglePerfMonitor()`、`src/utils/PerformanceMonitor.js`、close `#perf-close` |                                        |
| FFR 切替               | デスクトップで `F`                       | `ffrSystem.enable(0.5)` / `disable()`                                               | 設定パネルからも可能                   |
| comfort preset cycle   | デスクトップで `C`                       | `motionSensitivity`                                                                 |                                        |
| アプリ dispose         | デスクトップで `Escape`                  | `vrApp.dispose()`                                                                   | 緊急 cleanup。通常 UX ではない         |
| DevTools               | DEV build で `F12` または `Ctrl+Shift+I` | `src/dev/DevTools.js`                                                               | 本番 build では無効/未到達の可能性あり |
| デバッグハンドル       | browser console                          | `window.QuiBrowser.getApp()`                                                        |                                        |

---

## 3. キーボード・ジェスチャ等のショートカット

### 3.1 デスクトップキーボード（`src/app.js`）

| キー           | 動作                                                            | 条件                           |
| -------------- | --------------------------------------------------------------- | ------------------------------ |
| `P`            | Performance monitor 表示/非表示                                 | `vrApp` 初期化済み             |
| `F`            | FFR ON/OFF                                                      | `vrApp.ffrSystem` あり         |
| `C`            | comfort preset を sensitive→moderate→tolerant→disabled で cycle | `vrApp.comfortSystem` あり     |
| `Escape`       | `VRApp.dispose()`（緊急 cleanup）                               | `vrApp` 初期化済み             |
| `F12`          | DevTools toggle                                                 | DEV build で `DevTools` 有効時 |
| `Ctrl+Shift+I` | DevTools toggle                                                 | 同上                           |

### 3.2 コントローラー

3.2 の表は §2.6 の「コントローラーボタン割当」を一次情報とする。`southpaw=true` のとき pointer/utility が左右逆になる。

### 3.3 ハンドジェスチャ

| ジェスチャ | 検出 | 現行の接続                      |
| ---------- | ---- | ------------------------------- |
| pinch      | あり | spatial audio `click` + haptic  |
| grab       | あり | impact haptic                   |
| point      | あり | debug のみ                      |
| open       | あり | 機能割当なし                    |
| fist       | あり | 機能割当なし（`grab` ではない） |
| peace      | あり | 機能割当なし                    |
| thumbsup   | あり | 機能割当なし                    |

### 3.4 ゲーズドウェル

`enableGazeDwell=true` のとき、全ての登録 interactable を見つめるだけで選択できる。進行は `gazeReticle` の fill disc、確定時は ring flash。非表示親配下の mesh は hit から除外される。

### 3.5 音声コマンド discovery

1. 設定 Accessibility → Voice Commands を ON。
2. マイク権限を許可。
3. 「ヘルプ」「コマンド一覧」「使い方」などで `help`。
4. セクション別は `scoped-help`。
5. 失敗時は「コマンドが認識できませんでした」等が読み上げられる。

---

## 4. 状態とモード

### 4.1 永続化キー

| キー                                          | 内容                                     | 主な読み書き                              |
| --------------------------------------------- | ---------------------------------------- | ----------------------------------------- |
| `qui-browser:settings`                        | VRApp settings の persisted subset       | `loadPersistedSettings` / `updateSetting` |
| `qui-browser:a11y`                            | `{highContrast, largeText}`              | `src/a11y/accessibility.js`               |
| `qui-browser:lang`                            | 2D/VR UI の言語選択                      | `src/i18n/i18n.js`                        |
| `qui-browser:tabSession`                      | 復元用 tab session。private 除外、最大 8 | `src/vr/browser/tabSession.js`            |
| `quiBrowser_bookmarks` / `quiBrowser_history` | bookmarks/history。history 最大 200 件   | `src/utils/BookmarkStore.js`              |

### 4.2 VRApp settings の主要初期値

| key                     | 初期値                      | UI/到達方法                                           |
| ----------------------- | --------------------------- | ----------------------------------------------------- |
| `targetFPS`             | `90`                        | 直接 UI 未確認。`updateSetting('targetFPS')` 経路のみ |
| `motionSensitivity`     | `'moderate'`                | Movement & Comfort cycle / `C` / voice                |
| `enableFFR`             | `true`                      | Display / `F`                                         |
| `enableComfort`         | `true`                      | Movement & Comfort                                    |
| `enableHomeEnvironment` | `true`                      | Display                                               |
| `enableTeleport`        | `true`                      | Movement & Comfort                                    |
| `enableSnapTurn`        | `true`                      | Movement & Comfort                                    |
| `snapTurnAngle`         | `30`                        | 15〜90°、15° 刻み                                     |
| `enableSmoothMove`      | `false`                     | Movement & Comfort / voice                            |
| `smoothMoveSpeed`       | `1.8`                       | 0.5〜4.0 m/s、0.5 刻み                                |
| `controllerDeadZone`    | `0.15`                      | 0〜0.5、0.05 刻み                                     |
| `southpaw`              | `false`                     | Movement & Comfort / voice                            |
| `openSettingsSections`  | `['settings.section.a11y']` | 設定タブ選択で更新                                    |
| `enableGazeDwell`       | `false`                     | Accessibility                                         |
| `gazeDwellTime`         | `1500`                      | 500〜3000ms                                           |
| `gazeGraceTime`         | `300`                       | 0〜600ms                                              |
| `enableHaptics`         | `true`                      | Accessibility                                         |
| `enableCaptions`        | `false`                     | Accessibility                                         |
| `captionDuration`       | `5`                         | 2〜60s                                                |
| `captionScale`          | `1.0`                       | 0.5〜3.0x。OS large text で初期補正あり               |
| `captionHeight`         | `-0.55`                     | -0.85〜-0.25m                                         |
| `masterVolume`          | `100`                       | 0〜100%                                               |
| `enableWebPanel`        | `true`                      | Browsing                                              |
| `readerProxyUrl`        | `''`                        | Browsing → Reader Proxy                               |
| `searchEngine`          | `'duckduckgo'`              | Browsing cycle                                        |
| `privateMode`           | `false`                     | Browsing / voice                                      |
| `restoreTabs`           | `true`                      | Browsing                                              |
| `readerTextScale`       | `1.0`                       | 0.5〜2.0x                                             |
| `enableWindowFollow`    | `false`                     | Display                                               |
| `windowDistance`        | `2.0`                       | 0.6〜6.0m                                             |
| `enableCurvedPanel`     | `false`                     | Display                                               |
| `enableVoice`           | `false`                     | Accessibility                                         |
| `highContrast`          | 2D a11y store に同期        | 2D/#a11yContrast、Accessibility、voice                |

### 4.3 セッション遷移

| 状態                        | 入口                                | 主な副作用                                                                                                 |
| --------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 2D ランディング             | `/` 初回表示                        | loading screen が約 500ms で hidden。service worker 登録                                                   |
| VR セッション開始           | `enter-vr` → WebXR `sessionstart`   | FFR 0.5、LayersSystem 初期化、hand tracking 初期化、`baseFOV=90`、`vrReady` caption                        |
| VR セッション終了           | WebXR `sessionend`                  | FFR disable、layers detach、hand tracking dispose など                                                     |
| PWA standalone              | OS ホーム画面から起動               | WebXR 対応なら自動 `enter-vr` を best effort で発火                                                        |
| private browsing            | `privateMode=true`                  | 新規タブが private。strip に PRIVATE chip、history/session persistence 除外                                |
| hand tracking               | session 中に hand tracking 利用可能 | tracked/lost は 600ms debounce で caption。pinch/point callback 配線。grab callback は登録のみで発火未確認 |
| WebGL context lost/restored | GPU/context イベント                | cross-modal 通知（caption + haptic/toast）                                                                 |

---

## 5. 再現時の注意 / 到達不能・未確認になりやすい点

1. **ブラウザ表示は実ブラウザエンジンではない。** `WebPanel` は hidden iframe を持つが、VR 内にはページ画像を合成しない。再現報告で「Web ページが見えない」を語る前に、リーダー状態 `empty/loading/reader/unavailable/stopped` と `readerProxyUrl` を確認する。
2. **マルチプレイヤー/AI レコメンドは現行実装なし。** ランディングカードと削除前ドキュメントには言及があるが、実行可能な UI 到達方法は確認できなかった。
3. **「12 種ジェスチャ」は宣伝文と実装が一致しない。** 実装の `detectGesture` は `pinch/point/open/fist/peace/thumbsup` の 6 種で、さらに open/fist/peace/thumbsup には機能割当がない。
4. **`grab` ジェスチャは到達未確認。** `onGesture('grab')` の登録はあるが、現行 `detectGesture` が返す値に `grab` は含まれない。
5. **音声コマンド登録名 ≠ 発話文字列。** 再現には `src/vr/input/VoiceCommands.js` の対応 `registerCommand('<id>')` 内 `patterns` を読む。300 件以上あり、中には正直に未対応を返す honest/stub コマンドもある。
6. **VR 内 UI は DOM 検査できないことが多い。** mesh 名（`settingsPanel` など）と hidden SemanticDOM の補助領域はあるが、canvas 上の個別ボタンは DOM ノードではない。
7. **VR 退場ボタンはアプリ内に未確認。** OS/headset 側で終了する前提。`Escape` は開発/デスクトップ向け dispose で、ユーザー向け exit UI ではない。
8. **`targetFPS` の直接 UI は未確認。** 設定値と override ロジックはあるが、設定パネル/音声の到達経路は確認できなかった。
9. **DevTools は DEV build 条件付き。** 本番で `F12` が効かないこと自体はバグとは限らない。
