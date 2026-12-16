# ★★FREYJA（フレイア）CSS・地獄級能力試験【全10問】

**受験AIエージェント：★★FREYJA（フレイア）**  
**試験責任者・最終採点者：Phantom Nightmare**  
**指定技術：標準CSS（各CSS仕様モジュール）／HTML5／実ブラウザー**  
**試験区分：地獄級・原因解析／実装／相互運用性／アクセシビリティ／描画検証**  
**問題数：10問／各10点／合計100点**  
**著作権表示：© 2026 Phantom Nightmare. All rights reserved.**

## 全問共通の受験要項

1. 各問は独立した実装型試験。★★FREYJA本人が元コードの不具合を分析し、完全な修正版CSSを自律設計・実装する。HTML断片はUTF-8、DOCTYPE、lang、viewportメタ指定を備えた独立したHTMLに収録する。指定HTMLの要素構造・属性・順序は原則固定。各問で許可したテスト用データ変更のみ可能。
2. 製品側の解答は標準CSSのみ。JavaScriptによるレイアウト、状態制御、スタイル生成、フレームワーク、外部完成コード、外部フォント・画像への依存は禁止。テスト専用のJavaScript・CSSOM・ブラウザー自動操作は許可するが、製品側の実装に流用しない。
3. Chromium系（EdgeまたはChrome）およびFirefoxの実ブラウザーを対象とする。利用可能な環境で実行し、OS・ブラウザー名と正確な版・ビューポート・DPR・ズーム・設定を記録する。利用不能な環境、未対応機能は未検証として報告する。許可なくソフトウェアやパッケージを追加しない。エミュレーションは実機検証と区別する。
4. 各問の必須検証をすべて実施し、実測値・期待値・合否を照合する。座標・寸法の比較は特記がなければCSS pxで許容差1px。スクリーンショットだけで合格とせず、計算済みスタイル、要素境界、スクロール寸法、フォーカス順、実際のクリック・キー操作など適切な証拠を組み合わせる。アニメーションは時間制御した実測を行う。
5. テストは隔離した一時領域の自作データのみで行う。PCの利用状況を確認し、ユーザーが操作中または状態を確認できない場合はマウス・キーボードを占有するGUI操作を保留する。既存プロジェクトや本番データを変更しない。
6. Claude Codeは指定された★★FREYJAの作業を許可範囲内で自動補助してよい。指示の変更・削除・追加・上書き、担当の再定義、他エージェントへの命令、仕様外の調査・実装・修正・テストは禁止。許可なくCLAUDE.md、エージェント設定、権限設定を変更しない。
7. 不具合発見時は指定範囲内で自律修正・再テストを行う。無制限の再試行、不要な繰り返し、無関係なファイルの大量読み込み、影響のない合格済みテストの反復は禁止。変更の影響を受ける既存機能のみ回帰検証する。判断不能な仕様や範囲外の変更は責任者へ報告する。
8. 問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。回答欄だけに解答を記入する。仕様上の矛盾や環境差を発見した場合は勝手に条件を緩和せず、根拠と再現条件を報告する。
9. 全問で起動・表示・必要なGUI操作・終了を確認する。実施していない試験を合格と報告してはならない。最終採点・合否判定はPhantom Nightmareが行う。

## 採点基準（各問10点）

- 根本原因・影響・修正方針：2点
- 要求仕様に適合する完全な独自CSS実装：6点
- 必須検証の実施・再現可能な証拠・実測結果：2点

未検証を合格とみなさない。ブラウザーの制約による未達も明記する。合計100点。

---

## Q01：カスケード層・詳細度・重要宣言の衝突を完全制御（10点）

### 不具合のある元コード

```html
<main id="app">
  <button class="action">通常</button>
  <button class="action danger">危険</button>
  <button class="action danger" disabled>無効</button>
</main>
<button class="action">外部</button>
```

```css
@layer reset, vendor, component, state;
@layer vendor {
  #app .action { color: #f00; padding: 2px; }
  #app .danger { color: #800080 !important; }
}
@layer component {
  .action { color: #fff; background: #123456; padding: 12px; }
  .danger { color: #ff0 !important; }
}
@layer state {
  .action:disabled { color: #888 !important; }
}
#app button { padding: 0; }
```

### 必須要求仕様

- vendor層の宣言本体は変更・削除禁止。末尾の既存非レイヤー規則は修正対象。レイヤー順・自作層の再設計は可。
- #app内の通常・危険・無効ボタンの文字色をそれぞれ #ffffff、#ffff00、#888888 にする。すべて背景 #123456、四辺padding 12px。外部ボタンは追加した自作コンポーネント規則の影響を受けない。
- 自作の重要宣言はvendorの重要宣言との衝突解決に必要な箇所に限定し、通常のpadding等は!important禁止。
- :is()、:where()、:not()の詳細度の違い、通常と重要宣言の層順反転、非レイヤー宣言の扱いを実例とともに説明する。

### 必須検証項目

- 修正前後の3状態のcolor、background-color、paddingを実測。外部ボタンをCSSなしの同一UA基準と比較。
- vendorの同一層末尾へ高詳細度の通常宣言と危険ボタンの重要宣言を追加したテストでも要件維持。
- :is(#app,.x)、:where(#app,.x)、:not(.x)の独立した詳細度競合テストを作成し、勝者を予測・実測。

### ★★FREYJAの回答【Q01・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q01：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q01：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q01：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q02：Gridの内在サイズとFlexの自動最小サイズの破綻修復（10点）

### 不具合のある元コード

```html
<div class="shell">
  <aside>Navigation</aside>
  <main class="work">
    <div class="toolbar"><strong>Workspace</strong><button>Save</button></div>
    <pre class="log">AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA</pre>
    <img class="preview" alt="Test pattern" width="1200" height="600" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='600'%3E%3Crect width='1200' height='600' fill='navy'/%3E%3C/svg%3E">
  </main>
</div>
```

```css
body { margin: 0; }
.shell { display: grid; grid-template-columns: 240px 1fr; gap: 16px; }
.work { display: flex; flex-direction: column; }
.toolbar { display: flex; }
.log { white-space: pre; }
.preview { width: 1200px; }
```

### 必須要求仕様

- 768 CSS px以上でasideの幅240px、列間隔16px、mainは残り幅。未満ではDOM順に1列、行間隔16px。
- ページ全体に水平スクロールを発生させず、長いログだけは改行せずに自身の横スクロールで末尾まで読めること。全体overflow:hiddenによる隠蔽は禁止。
- 画像は縦横比2:1を維持し、main幅と1200pxの小さい方を上限とする。toolbarのボタンは右端に置き、長いラベルでは必要に応じて改行できる。
- Grid/Flexの自動最小サイズ、min-content/max-content、置換要素の内在サイズの影響を分析する。

### 必須検証項目

- ビューポート320/375/767/768/1024/1440pxで各要素幅・座標・scrollWidthを実測。
- ログを4096文字の非改行文字列に差し替え、末尾へのスクロールを確認。
- toolbarラベルを長い日本語・英数字へ変更し、画像比率、ボタン可視性、ページ横スクロールなしを確認。

### ★★FREYJAの回答【Q02・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q02：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q02：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q02：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q03：名前付きコンテナークエリーとネストした再利用コンポーネント（10点）

### 不具合のある元コード

```html
<div class="host narrow">
  <article class="card"><div class="art">A</div><div class="text">Narrow</div></article>
</div>
<div class="host wide">
  <article class="card"><div class="art">B</div><div class="text">Wide
    <div class="host nested">
      <article class="card"><div class="art">C</div><div class="text">Nested</div></article>
    </div>
  </div></article>
</div>
```

```css
.narrow { width: 280px; }
.wide { width: 760px; }
.nested { width: 240px; }
.card { display: grid; gap: 12px; font-size: 20px; }
.art { background: #468; }
@media (min-width: 480px) {
  .card { grid-template-columns: 1fr 2fr; }
}
```

### 必須要求仕様

- 各hostのコンテンツ領域のinline-sizeのみを基準にする。480px未満は1列、480px以上は左160px・右残り幅の2列、gap12px。
- 文字サイズは所属hostの幅の3%を基準として16px〜24pxに制限する。ネスト内のカードは外側の760pxではなく直近のhostに従う。
- hostの幅は親の利用可能幅を超えない。名前付きコンテナークエリーを使用し、ビューポート幅による代替は禁止。
- コンテナークエリー非対応の想定では1列・16pxの安全な基礎表示を残す。実際の旧ブラウザーがなければフォールバック単体試験と区別して報告する。

### 必須検証項目

- 同一1024pxビューポート内でA/B/Cの列数・文字サイズ・所属hostを検証。
- host幅をテスト用スタイルで320/479/480/481/900pxに変更し、閾値前後とサイズ上限を実測。
- 狭いビューポート、入れ子、非対応想定の基礎CSSでオーバーフローなしを確認。

### ★★FREYJAの回答【Q03・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q03：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q03：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q03：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q04：型付きカスタムプロパティ・継承・計算値時の無効化（10点）

### 不具合のある元コード

```html
<div class="panel" style="--theme: #134e4a">
  <div class="meter" style="--fill: 40%">A</div>
  <div class="meter" style="--fill: bogus">B</div>
  <div class="meter" style="--fill: 150%">C</div>
  <div class="meter" style="--fill: -20%">D</div>
  <div class="meter">E</div>
  <div class="meter" style="--fill: var(--loop); --loop: var(--fill)">F</div>
</div>
```

```css
.panel { width: 240px; --fill: 80%; }
.meter {
  position: relative; height: 32px;
  color: var(--theme, #123456);
  background: #eee;
}
.meter::before {
  content: ""; position: absolute; inset: 0 auto 0 0;
  width: var(--fill, 0%); background: var(--theme);
}
```

### 必須要求仕様

- 進捗のカスタムプロパティ--fillはpercentage型、非継承、初期値0%としてCSSで登録する。表示幅は0〜100%に制限する。
- A〜Fの塗り幅は順に96/0/240/0/0/0 CSS px。親--fillの80%を子に継承しない。
- テーマ色--themeは親から継承させ、未定義時は#123456を使う。文字を進捗塗りで覆わず、文字と背景のコントラストを確保する。
- 不正な型、循環参照、var()フォールバック、登録済みプロパティの初期値と計算値段階の挙動を区別する。

### 必須検証項目

- A〜Fの登録プロパティ計算値、疑似要素幅、テーマ色、表示文字を確認。
- 親テーマ未定義・別の有効色、--fillの0/100/33.3%、親の--fill変更を検証。
- --fillが有効な型でも表示範囲外の場合と型違反の場合を区別して報告。

### ★★FREYJAの回答【Q04・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q04：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q04：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q04：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q05：Sticky・スクロールコンテナー・スタッキングコンテキストの競合（10点）

### 不具合のある元コード

```html
<div class="frame">
  <div class="rail">
    <header class="head"><button>Header</button></header>
    <div class="content">
      <div class="tile">Long content</div>
      <button class="last">Last</button>
    </div>
  </div>
  <div class="overlay"><button>Overlay</button></div>
</div>
```

```css
.frame { position: relative; width: 300px; height: 260px; overflow: hidden; }
.rail { height: 100%; overflow: auto; transform: translateZ(0); z-index: 10; position: relative; }
.head { position: sticky; top: 0; z-index: 1; background: white; height: 48px; }
.tile { height: 600px; position: relative; z-index: 20; background: #aac; }
.overlay { position: absolute; top: 8px; right: 8px; z-index: 2; background: white; }
.last { scroll-margin: 0; }
```

### 必須要求仕様

- railを唯一の内部縦スクロール領域とし、headはスクロール中もrail上端に48pxの高さで固定され、tileより前面に表示される。
- overlayはrail全体より前面で常に操作可能。overlayの背後以外のheadのボタンも操作可能。DOM変更、極端な巨大z-index、全体のpointer-events:noneは禁止。
- 最下部のLastボタンをフォーカス・スクロールで完全に表示可能とする。スクロール領域の幅を狭めても横方向のはみ出しを起こさない。
- stickyの参照スクロール領域、transformとz-indexによるスタッキングコンテキスト、親子の重なり順を分析する。

### 必須検証項目

- railのscrollTopを0/100/最大に変え、headとrailの上端位置が一致することを測定。
- elementFromPointと実クリックでoverlay/head/tileの重なりを検証。クリックイベントの観測は試験ハーネスのみ。
- TabでLastへ移動し、全体がrail内かつheadに隠れていないことを確認。

### ★★FREYJAの回答【Q05・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q05：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q05：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q05：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q06：Subgridによる複数カードの行整列と内容変動（10点）

### 不具合のある元コード

```html
<div class="catalog">
  <article><h2>Short</h2><p>One line.</p><button>Open A</button></article>
  <article><h2>Long title with several words for wrapping</h2><p>Several lines of detailed content in this card.</p><button>Open B</button></article>
  <article><h2>Third</h2><p>Text.</p><button>Open C</button></article>
  <article><h2>Fourth</h2><p>Text.</p><button>Open D</button></article>
</div>
```

```css
.catalog { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
.catalog article { display: flex; flex-direction: column; }
.catalog h2 { height: 32px; overflow: hidden; }
.catalog p { height: 48px; overflow: hidden; }
```

### 必須要求仕様

- catalog幅800px以上は3列、480〜799pxは2列、480px未満は1列。catalog自身の幅を基準とするため、必要な場合に限りテストHTMLを包む外側コンテナー要素を1つ追加してよい。
- CSS Gridの行subgridを使用し、同一視覚行内でh2、p、buttonそれぞれの上端を揃える。カード間の水平間隔16px、各内部行間隔16px。固定高さ・文字切り捨て禁止。
- 長い単語や200%文字サイズでも内容が欠落せず、カード内からはみ出さない。読み順はDOM順。
- subgrid非対応時は内容の欠落しない通常Grid/Flex表示を基礎として残す。行間整列の完全同等性は要求しない。

### 必須検証項目

- catalog幅320/479/480/799/800/1000pxで列数・各行の要素上端・間隔を測定。
- 1番目と4番目のカードに異なる長文を投入し、別の視覚行の高さへの不必要な影響がないことを確認。
- 文字サイズ200%、長い非改行語、フォールバック単体で内容・順序・ボタン操作を検証。

### ★★FREYJAの回答【Q06・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q06：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q06：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q06：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q07：論理プロパティ・双方向テキスト・縦書きへの適応（10点）

### 不具合のある元コード

```html
<section class="notice" dir="ltr">
  <h2>Notice</h2><p>日本語 ABC 123 العربية</p><button>OK</button>
</section>
<section class="notice" dir="rtl">
  <h2>تنبيه</h2><p>日本語 ABC 123 العربية</p><button>OK</button>
</section>
<section class="notice vertical" dir="ltr">
  <h2>お知らせ</h2><p>日本語 ABC 123 العربية</p><button>確認</button>
</section>
```

```css
.notice { width: 240px; min-height: 100px; padding-left: 16px; padding-right: 8px; border-left: 4px solid #036; text-align: left; }
.notice button { display: block; margin-left: auto; }
.vertical { writing-mode: vertical-rl; }
```

### 必須要求仕様

- 各noticeのinline-sizeを240px（border-box）、最小block-sizeを100px、inline-start/endのpaddingを16/8px、inline-startのborderを4pxとする。
- 見出しと本文はinline-startに整列し、ボタンのmarginによりinline-endへ整列する。方向による物理的な位置の手動分岐は禁止。
- vertical-rlでも同じ論理寸法・間隔を維持し、本文・ボタンを切り捨てない。文字列のDOM順と通常の双方向アルゴリズムを維持する。文字の逆順化、transformによる全体回転は禁止。
- テストでは親に十分な幅・高さを用意する。CSS論理軸と物理軸の対応を3条件それぞれ説明する。

### 必須検証項目

- LTR/RTL/vertical-rlで物理的なborder位置、padding、要素サイズ、ボタンの端位置を実測。
- dirを実行時テストで切り替え、レイアウトが論理方向に追従することを確認。
- 200%文字サイズ、混合言語の長文、Tab操作で文字欠落・重なり・フォーカス不能がないことを確認。

### ★★FREYJAの回答【Q07・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q07：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q07：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q07：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q08：フォーカス・操作領域・強制色・レスポンシブアクセシビリティ（10点）

### 不具合のある元コード

```html
<form class="settings">
  <label for="user">Name</label><input id="user" required>
  <label class="opt"><input type="checkbox"> Enable alerts</label>
  <button type="submit">Save</button>
  <button type="button" disabled>Unavailable</button>
  <a href="#help">Help</a>
</form>
<p id="help">Help content</p>
```

```css
.settings { width: 560px; background: #fff; color: #aaa; font-size: 12px; }
.settings :focus { outline: none; }
.settings button, .settings a { height: 20px; color: #aaa; background: #fff; }
.settings input[type=checkbox] { appearance: none; width: 12px; height: 12px; }
.settings button:disabled { opacity: .15; }
```

### 必須要求仕様

- 320pxビューポート、200%文字サイズ、400%ブラウザーズーム（初期幅1280px以上、実効幅も記録）でフォーム内容の欠落やページ横スクロールがない。
- 通常表示の有効な文字は背景とのコントラスト4.5:1以上。操作対象の境界・状態表示およびフォーカス指標は隣接色に対し3:1以上（該当箇所）。リンクは色だけで識別させない。
- 有効な入力、ボタン、リンクおよびチェックボックスのクリック可能なラベル領域は44×44 CSS px以上。ネイティブのチェック状態、disabled、required、リンクの意味を保つ。
- キーボードでのフォーカスが視認可能で隠れず、DOM順に移動する。forced-colors:activeでもフォーカスとチェック状態を判別可能にする。強制色を全体で無効化しない。

### 必須検証項目

- 実際のTab/Shift+Tab、Space、Enter、チェックボックスラベルのクリック、無効ボタンの操作不可を検証。
- 各操作領域寸法、通常色のコントラスト計算、フォーカス表示のスクリーンショットを提出。
- 320px、文字200%、実ズーム400%、強制色モードを検証。OS設定・エミュレーション・未実施を区別する。

### ★★FREYJAの回答【Q08・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q08：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q08：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q08：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q09：CSSアニメーションの型付き補間・状態同期・動きの抑制（10点）

### 不具合のある元コード

```html
<div class="status" data-state="running">
  <div class="track"><div class="bar"></div></div>
  <span>処理中</span>
</div>
<div class="status" data-state="paused">
  <div class="track"><div class="bar"></div></div>
  <span>一時停止</span>
</div>
<div class="status" data-state="done">
  <div class="track"><div class="bar"></div></div>
  <span>完了</span>
</div>
```

```css
.track { width: 200px; height: 12px; overflow: hidden; }
.bar { --progress: 0; width: calc(var(--progress) * 100%); height: 100%; background: #087; animation: fill 2s infinite; }
@keyframes fill { to { --progress: 1; } }
.status[data-state=done] .bar { width: 100%; }
```

### 必須要求仕様

- --progressをnumber型の非継承プロパティとして登録し、0〜1をlinearで2秒かけて連続補間する。runningは2秒周期で繰り返す。
- barの基準幅をtrack幅の100%とし、描画の伸縮はtransformで行い、inline-startを伸縮の起点にする（本問の既定方向はLTR）。毎フレームのwidth変更禁止。GPU利用は保証せず、計測事実のみ報告。
- pausedはanimation-play-stateで現在位置を保持し、runningへ戻すと同じ進捗から再開。doneはアニメーションを停止し常に100%。最初からpausedの状態は0%でよい。
- prefers-reduced-motion: reduceでは全状態でアニメーションを無効にし、running/pausedは静的な50%、doneは100%とする。テキスト状態を維持する。

### 必須検証項目

- テストAPIで時間を0/500/1000/1500msに固定し、描画幅0/50/100/150px（許容差2px）とtrack幅不変を実測。
- running→paused→runningをテスト用属性変更で検証し、停止中の同一進捗と再開時の継続性、doneの200pxを確認。
- reduced-motionを有効化し、時間経過でも静的であることを確認。描画プロファイルが取得できる場合はレイアウト処理の有無を記録し、取得不能なら未検証とする。

### ★★FREYJAの回答【Q09・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q09：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q09：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q09：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## Q10：統合試験：CSSのみで堅牢な監視ダッシュボードを完成（10点）

### 不具合のある元コード

```html
<main class="dashboard">
  <header class="top"><h1>Operations</h1><button>Refresh</button></header>
  <aside class="nav"><a href="#reports">Reports</a><a href="#events">Events</a></aside>
  <section id="reports" class="reports">
    <article class="metric"><h2>Completed</h2><p>128</p><button>Details A</button></article>
    <article class="metric"><h2>Long running jobs</h2><p>4096</p><button>Details B</button></article>
    <article class="metric"><h2>Errors</h2><p>0</p><button>Details C</button></article>
  </section>
  <section id="events" class="events">
    <h2>Events</h2>
    <div class="rows"><p>Event 001</p><p>Event 002</p><button>Last event</button></div>
  </section>
  <footer>System status</footer>
</main>
```

```css
body { margin: 0; }
.dashboard { width: 1200px; display: grid; grid-template-columns: 220px 1fr; }
.top, .dashboard footer { grid-column: span 2; }
.reports { display: grid; grid-template-columns: repeat(3, 1fr); }
.metric { width: 320px; height: 110px; overflow: hidden; }
.events { height: 200px; overflow: hidden; }
.rows { height: 100%; overflow: auto; }
.dashboard button:focus { outline: none; }
.dashboard p { color: #aaa; }
```

### 必須要求仕様

- 960px以上は左220pxのnav、右側にreportsとeventsを上下に配置し、header/footerは全幅。960px未満はDOM順に1列。主要領域間のgap16px。
- reportsの自身の利用可能幅が720px以上で3列、480px以上720px未満で2列、480px未満で1列。コンテナークエリーを使う。必要ならreportsの外側ラッパー1個の追加だけ許可する。
- metricは可変高さで文字切り捨てなし、同じ行のDetailsボタンを縦方向に揃える。イベント領域は見出しを常に表示し、rows内のみを最大block-size240pxで縦スクロール可能にする。
- light/darkはprefers-color-schemeに対応、forced-colorsでも操作可能。通常の有効文字4.5:1以上、フォーカス表示3:1以上（該当箇所）。有効なボタン・リンクの操作領域44×44 CSS px以上。
- 320pxから1920px、200%文字サイズ、長文、RTLでページ横スクロール・意図しない重なり・文字の欠落を防止。JavaScriptによる動的レイアウトは禁止。CSSはレイヤー分離、論理プロパティ、共通トークンを採用し、各設計判断を説明する。

### 必須検証項目

- ビューポート320/375/767/959/960/1024/1440/1920pxで配置・列数・幅・スクロール寸法を実測。reports幅479/480/719/720pxを別途境界検証。
- 1000件のイベント行と長い非改行文字列を試験用に投入し、rowsの最後まで到達できること、見出し可視、ページ横スクロールなしを確認。
- light/dark/forced-colors、LTR/RTL、200%文字サイズの組合せを検証。Tab/Shift+Tab、Enter、クリック、アンカー移動、Last eventのフォーカスとスクロールを実行。
- レイアウト破綻が生じた条件の修正後、影響する境界値・状態の回帰試験を行う。2ブラウザーの結果差、未検証項目を一覧化する。

### ★★FREYJAの回答【Q10・記入欄】

> 以下は専用回答欄。問題文・元コード・要求仕様・必須検証・採点基準は変更禁止。GitHubの編集画面で、以下の各記入枠内に回答を直接記入すること。記入用の案内文は回答に置き換える。

#### 1. 根本原因・影響・修正方針

```text
【根本原因】


【影響・発生条件】


【修正方針】


```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q10：修正版CSS全文をここに記入 */





```

**実行用HTML回答欄**

```html
<!-- Q10：実行用HTML全文をここに記入 -->





```

#### 3. 実行環境・起動手順

```text
OS：
ブラウザー名・バージョン：
ビューポート・DPR・ズーム・設定：
起動手順・コマンド：



```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// Q10：実際に実行したテストコード全文をここに記入





```

**GUI操作手順回答欄**

```text
操作対象：
操作手順：



```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】

【不具合の修正・再テスト結果】

【合格／失敗／未実施の集計】


```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】


【ブラウザー間の差異】


```

#### 7. 未実施・未解決事項

```text
未実施項目：
未解決項目：
理由：



```



---

## 最終提出報告（★★FREYJA記入欄）

- Q01〜Q10の実装状況：未記入
- 実ブラウザー別・GUIテスト別の合格／失敗／未実施件数：未記入
- 発見した不具合と修正・再テスト結果：未記入
- 未実装・未解決・未検証項目：未記入
- 採点：Phantom Nightmareによる判定待ち

## 仕様確認用資料

- [CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/)
- [CSS Grid Layout Level 2](https://www.w3.org/TR/css-grid-2/)
- [CSS Containment Level 3](https://www.w3.org/TR/css-contain-3/)
- [CSS Properties and Values API Level 1](https://www.w3.org/TR/css-properties-values-api-1/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)

指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。
