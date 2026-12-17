# ★★FREYJA（フレイア）HTML・地獄級能力試験【全10問】

**受験AIエージェント：★★FREYJA（フレイア）**  
**試験責任者・最終採点者：Phantom Nightmare**  
**指定技術：WHATWG HTML Living Standard／HTMLネイティブ機能／実ブラウザー**  
**試験区分：地獄級・仕様アルゴリズム解析／修正実装／相互運用性／アクセシビリティ／セキュリティ境界**  
**問題数：10問／各10点／合計100点**  
**著作権表示：© 2026 Phantom Nightmare. All rights reserved.**

## 全問共通の受験要項

1. 各問は独立したオリジナル試験。元コードは意図的に不正・不完全な場合がある。元コードからの実際の結果とHTML適合性を区別し、実行前に予測を記録する。修正版はDOCTYPE、UTF-8、lang、title、viewportを備えた完全な独立HTMLとする。断片はbody内に置き、明示された改行を維持する。
2. 製品側の実装はHTMLのみ。実行JavaScript、イベント属性、CSSによる機能・状態の偽装、フレームワーク、外部完成コード・素材は禁止。非実行JSONと、問題が要求する自作画像は許可。テスト専用JS・DOM観測・ブラウザー自動操作・ローカルHTTP受信先は許可するが解答HTMLの製品機能に流用しない。
3. Chromium系（EdgeまたはChrome）とFirefoxで検証し、OS、正確なブラウザー版、設定、必要に応じviewport/DPRを記録する。使えない環境・未対応機能は未検証または未対応として記録。無断インストール禁止。仕様、実装差、観測結果を混同しない。公式仕様への参照は可。問題・解答の外部公開は禁止する。
4. 各問の要求仕様・必須検証を満たす。予測と実測を比較し、DOM構造、状態、送信ログ、操作ログ等の再現可能な証拠を示す。スクリーンショットのみで合格にしない。適合性確認の方法も示す。判定に必要なテストコードと自作付属データの再現手順を回答欄に記載する。
5. 隔離した一時領域とローカル受信先のみを使い、本番データや既存プロジェクトを変更しない。ユーザーがPC操作中、または利用状態を確認できない場合、マウス・キーボードを占有する操作を保留して報告する。許可された隔離GUIで起動・表示・必要なクリック・キーボード操作・終了を確認する。
6. Claude Codeは★★FREYJAの指定範囲内の自律調査・設計・実装・修正・GUIテストを補助してよい。指示の変更・削除・追加・上書き、目的・担当の再定義、他エージェントへの命令、仕様外の調査・実装・修正・テストは禁止。許可なくCLAUDE.md、エージェント設定、権限設定を変更しない。
7. 不具合を指定範囲内で自律修正し、影響範囲のみ再テストする。無制限の再試行、不要な反復、合格済みで影響のないテストの繰り返し、無関係なファイルの大量読み込みは禁止。矛盾・判断不能・範囲外変更は責任者へ報告する。
8. 問題文、元コード、要求仕様、必須検証、採点基準は変更禁止。提出はこのファイルの各回答欄のみを編集する。問題間で解答を流用するだけでは合格としない。未実施テストを合格と報告しない。最終判定はPhantom Nightmareが行う。
9. 指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。

## 採点基準（各問10点）

- 原因分析・事前予測・仕様根拠：3点
- 要求仕様を満たす完全な独自HTML：4点
- 実測証拠・必須検証・差異分析：3点

合計100点。未検証の要件は達成済みとみなさない。正答例は公開しない。

---

## Q01：HTMLパーサーの挿入モード・foster parenting・adoption agencyの複合解析（10点）

### 不具合のある元コード

```html
<main id="m"><p id="p">A<b>B<i>C</b>D</i>E<div id="d">F</div>G</p><table id="t">H<div id="x">I</div><tr><td>J</td></tr>K</table>L</main>
```

### 必須要求仕様

- 元ソースを一切変更せず最初に解析する。main配下の全要素・テキストノードを出現順、親子関係、属性、文字列まで予測する。暗黙の要素、空要素、再構築された整形要素を省略しない。
- pの暗黙終了、孤立した終了タグ、整形要素リスト、表内の保留文字列とfoster parentingについて、関係するトークンごとに挿入モードと処理理由を示す。
- 修正版は妥当なHTMLとし、main直下の順序を「段落ABCDE、div#dのF、段落G、段落H、div#xのI、段落K、table#tのJ、段落L」とする。ABCDE内ではB・Cが太字、C・Dが斜体。暗黙tbodyではなく明示tbodyを使う。IDは維持する。

### 必須検証項目

- DOMを取得する前に予測表を作成し、実DOMをノード単位で照合。innerHTML文字列だけの比較は禁止。
- 元コードのHTML全体を読み込む場合と、同一の「<tr><td>J</td></tr>」をdiv・table・tbodyの各コンテキストで断片解析する場合の差を予測・計測する。
- 修正版のテキスト順序・タグ構造・ID一意性・表セルを検証し、再パースしても構造が安定することを確認する。

仕様参照：https://html.spec.whatwg.org/multipage/parsing.html

### ★★FREYJAの回答【Q01・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q01：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q02：トークナイザーの状態遷移・文字参照・外来名前空間の完全分離（10点）

### 不具合のある元コード

```html
<main id="m">
  <textarea id="a">
&lt;b&gt;&amp;copy;<b>X</b></textarea>
  <style id="b">/* &lt; &amp; */</style>
  <script id="c" type="application/json">{"text":"A</script>B"}</script>
  <svg id="s" viewbox="0 0 20 20"><foreignObject width="20" height="20"><div id="h">X</div></foreignObject><text>&amp;</text></svg>
  <p id="q" data-v="&notit;|&amp=|&amp;">&notit;|&amp=|&amp;</p>
</main>
```

### 必須要求仕様

- LFを改変せず入力する。DATA、RCDATA、RAWTEXT、script data、属性値内の文字参照処理を区別し、各要素のtextContent、textareaの初期値、data-vの値、JSON解析結果、意図せず生成されるテキストを事前予測する。
- svg・foreignObject・div・textのnamespaceURI、localName、viewBox属性名を示す。HTMLの自己終了構文が一般の非void要素を閉じない理由も独立例で説明。
- 修正版は妥当なHTMLとし、textareaの初期値を文字列「<b>&copy;<b>X</b>」（改行なし）、JSONのtext値を「A</script>B」、pの属性値と表示文字列をともに「&notit;|&amp=|&amp;」とする。JSONは非実行のまま、svgの構造を保持する。

### 必須検証項目

- 元・修正版について文字列をコードポイント単位で比較、JSON.parseで検証。scriptの予期しない終了後のノードを列挙する。
- SVGの名前空間と属性、HTML要素の境界を検証する。テスト専用スクリプト以外の実行スクリプトを追加しない。

仕様参照：https://html.spec.whatwg.org/multipage/parsing.html

### ★★FREYJAの回答【Q02・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q02：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q03：フォーム所有者・disabled伝播・送信エントリ列の厳密な再構築（10点）

### 不具合のある元コード

```html
<form id="a" action="/audit" method="post">
  <fieldset disabled>
    <legend>識別<input name="permit" value="P"></legend>
    <input name="zone" value="Z">
    <fieldset><legend><input name="inner" value="I"></legend></fieldset>
  </fieldset>
  <input name="mode" value="read" readonly>
  <input type="checkbox" name="flag" value="X" checked>
  <input type="checkbox" name="flag" value="Y">
  <select name="pick" multiple><option value="1" selected>1</option><optgroup label="off" disabled><option value="2" selected>2</option></optgroup><option value="3" selected>3</option></select>
  <input name="route" value="B" form="b">
  <button name="op" value="save">保存</button>
  <button name="op" value="send" formaction="/send" formmethod="get">送信</button>
</form>
<form id="b"><input name="mode" value="other"></form>
<input name="extra" value="E" form="a">
```

### 必須要求仕様

- 全コントロールのform所有者、disabledの実効状態、検証対象性、送信対象性を個別に導出。aのsubmitterなし／保存／送信およびbのエントリ列を重複名・順序を含めて予測する。
- 修正版はaの保存時に permit=P, zone=Z, mode=read, flag=X, pick=1, pick=3, op=save, extra=E の順で送信。zoneは編集不可・送信可能とし、innerは操作も送信も不可。routeはbの所属を維持する。送信ボタンの上書き属性を保つ。hiddenによる値の複製やJSでの送信データ改変は禁止。
- GETとPOSTのURL・本体の違い、form.elementsと送信対象の違いを説明する。

### 必須検証項目

- FormData(form, submitter)を使った順序付き比較と、ローカルの受信先への実GUI送信を行う。外部通信は禁止。
- チェック状態、選択状態、form属性のテスト用変更を独立ケースとして検証し、初期状態に戻す。

仕様参照：https://html.spec.whatwg.org/multipage/form-control-infrastructure.html

### ★★FREYJAの回答【Q03・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q03：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q04：制約検証・数値刻み基準・送信経路・radioグループの交差解析（10点）

### 不具合のある元コード

```html
<form id="f" action="/commit" method="post">
  <input id="qty" name="qty" type="number" min="0.1" max="1.0" step="0.2" value="0.4" required>
  <input id="code" name="code" pattern="[A-Z]{2}[0-9]{3}" value="AB12" required>
  <input id="mail" name="mail" type="email" value="a@" required>
  <input id="r1" type="radio" name="route" value="north" required>
  <input id="r2" type="radio" name="route" value="south">
  <button id="commit" name="op" value="commit">確定</button>
  <button id="draft" name="op" value="draft" formnovalidate>下書き</button>
</form>
<form id="g"><input id="r3" type="radio" name="route" value="east" checked></form>
```

### 必須要求仕様

- 初期値について各要素のValidityState、willValidate、フォーム全体の有効性を予測。qtyに0.1、0.3、0.4、0.9、1.0、空値を順に入力した場合を導出し、浮動小数点の単純な剰余で判定しない。
- 確定は全条件を満たす場合だけ送信、下書きは不正・空値もネイティブ送信可能。qtyの有効値集合は0.1/0.3/0.5/0.7/0.9とし、初期値を0.5に修正。codeは大文字英字2桁＋数字3桁、mailはHTML標準のメール検証、routeはfで必須・gと独立。初期状態はcode・mailを空、fのradioは未選択にする。JSによる検証回避禁止。
- click、requestSubmit(各ボタン)、submit()、checkValidity()、reportValidity()の違いと、submitter・invalid・submitイベントの関係を説明する。

### 必須検証項目

- 指定値と範囲外、コード境界値、radio切替を実測。実クリック・Enterによる暗黙送信（UA対応範囲）・下書きと、テスト専用API操作を別記録する。
- submit()の比較は隔離したローカル受信先のみ。検証UIの有無と送信結果を区別して記録。

仕様参照：https://html.spec.whatwg.org/multipage/form-control-infrastructure.html

### ★★FREYJAの回答【Q04・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q04：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q05：複合表のスロット形成・rowspan=0・多軸ヘッダー関連付け（10点）

### 不具合のある元コード

```html
<table>
  <caption>氷晶輸送台帳</caption>
  <thead><tr><th rowspan="2">区画</th><th rowspan="2">便</th><th colspan="2">昼</th><th colspan="2">夜</th></tr>
  <tr><th>個数</th><th>質量</th><th>個数</th><th>質量</th></tr></thead>
  <tbody><tr><th rowspan="0">北</th><th>A</th><td>11</td><td>21</td><td>31</td><td>41</td></tr>
  <tr><th>B</th><td>12</td><td>22</td><td>32</td><td>42</td></tr></tbody>
  <tbody><tr><th rowspan="0">南</th><th>A</th><td>13</td><td>23</td><td>33</td><td>43</td></tr>
  <tr><th>B</th><td>14</td><td>24</td><td>34</td><td>44</td></tr></tbody>
</table>
```

### 必須要求仕様

- 元表の各セルを(x,y)のスロットに配置し、結合セルの占有範囲、rowspan=0の有効範囲、cellIndexと論理列の差を全セルについて示す。
- 修正版は6論理列を維持し、colgroup、thead、2つのtbody、captionを適切に用いる。すべての16データセルが、正しい区画・便・時間帯・測定種別の4ヘッダーを明示的なheaders/IDで関連付ける。IDの重複、他区画のヘッダー混入は禁止。scopeの行・列・グループの妥当性も説明する。
- テスト用に北の末尾へ便Cを追加しても、南の区画とスロットが独立すること。

### 必須検証項目

- 全16セルの期待ヘッダーID集合と実属性参照を比較。各参照先が同じtableのthであることを確認。
- 元表・修正版・便C追加版の占有行列を独立生成し、穴・衝突なしを検証。アクセシビリティツリーで表の意味情報を確認し、実スクリーンリーダーがなければ読み上げは未検証と明記。

仕様参照：https://html.spec.whatwg.org/multipage/tables.html

### ★★FREYJAの回答【Q05・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q05：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q06：pictureの選択順・アートディレクション・密度正規化（10点）

### 不具合のある元コード

```html
<picture>
  <source media="(min-width: 600px)" srcset="wide-800.png 800w, wide-1600.png 1600w" sizes="100vw">
  <source media="(min-width: 1000px)" srcset="pan-1200.png 1200w, pan-2400.png 2400w" sizes="75vw">
  <img src="small-400.png" srcset="small-400.png 400w, small-800.png 800w" sizes="100vw" alt="">
</picture>
```

### 必須要求仕様

- 元コードで幅599、600、999、1000、1440 CSS pxの各ケースについて、有効sourceとsource size、候補密度をDPR1/2/3で整理する。DPRだけで取得候補が必ず決まるという仮定は禁止。
- 修正版は幅1000以上でpan（source size=75vw）、600以上1000未満でwide（50vw）、600未満でsmall（100vw）。各候補のw値は実画像の幅と一致。画像はそれぞれ異なる構図の自作PNGとし、外部素材は禁止。装飾ではなく「氷晶輸送路を示す地図」として意味のある代替テキストを設ける。
- imgだけでフォールバック成立。width/heightと各sourceの寸法指定の効果、sizesが表示幅そのものを設定するわけではないこと、キャッシュとUA裁量を説明。

### 必須検証項目

- 指定幅×DPRの15ケースを、新規ブラウザーコンテキストで検証。各候補密度・選択sourceグループ・currentSrc・自然寸法・実画像ファイル幅を記録する。密度候補のどれを取るかはUA裁量として区別。
- 幅の境界越えと画像ロード失敗時を検証し、フォールバックと取得エラーの違いを確認する。

仕様参照：https://html.spec.whatwg.org/multipage/images.html

### ★★FREYJAの回答【Q06・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q06：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q07：iframeのsandbox・srcdoc・オリジン境界と権限制御（10点）

### 不具合のある元コード

```html
<iframe id="preview" title="注文プレビュー"
  sandbox="allow-scripts allow-same-origin allow-forms allow-popups"
  src="/legacy.html"
  srcdoc="&lt;p&gt;注文票&lt;/p&gt;&lt;form action='/sink'&gt;&lt;button&gt;送信&lt;/button&gt;&lt;/form&gt;&lt;a href='/next' target='_top'&gt;移動&lt;/a&gt;&lt;a href='/next' target='_blank'&gt;別窓&lt;/a&gt;">
</iframe>
```

### 必須要求仕様

- 親と同一のローカルHTTPオリジンで試験する。srcとsrcdocの優先関係、文書URL・相対URL解決・実効オリジンの違い、sandboxの各許可が与える権限を導出する。
- 修正版はプレビュー文書の表示とローカル相対画像の読み込みだけを許し、スクリプト、フォーム送信、親DOM参照、トップ移動、ポップアップを許可しない。親ページの構造・titleを維持し、外部通信なし。検証用の無害な子文書だけを使用する。
- sandbox属性を動的に変更した場合、既存文書と次のナビゲーションの扱いを区別。allow-scriptsとallow-same-originの同時付与が同一オリジン文書で問題になる理由を説明する（実際の隔離突破は実施しない）。

### 必須検証項目

- 元と修正版について表示、相対画像取得、ローカルフォーム、リンク操作を別々に検証。トップ遷移確認には廃棄可能な専用タブを使用。
- 親からcontentDocumentへのアクセス結果、子の無害なテストスクリプトの実行可否、ポップアップ数、ローカル受信ログを記録する。ネットワーク障害をsandboxによる遮断と混同しない。

仕様参照：https://html.spec.whatwg.org/multipage/iframe-embed-object.html

### ★★FREYJAの回答【Q07・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q07：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q08：宣言型Shadow DOM・templateの不活性内容・slot配分（10点）

### 不具合のある元コード

```html
<section id="panel">
  <template shadowrootmode="open">
    <header><slot name="title">既定の題名</slot></header>
    <main><slot>既定の本文</slot></main>
    <aside><slot name="meta">既定の補足</slot></aside>
    <footer><slot name="title">第2候補</slot></footer>
  </template>
  <h2 slot="title">氷晶台帳</h2>
  <p>輸送記録</p>
  <span slot="unknown">予備情報</span>
  <template id="store"><p id="stored">保管中</p></template>
</section>
```

### 必須要求仕様

- 通常のHTML文書解析でshadow root、light DOM、template.content、各slotのassignedNodes（空白テキスト含む）、フォールバック、合成表示順を予測する。同名slotが2つ存在する場合も扱う。
- 修正版は宣言型のみで、h2をheader、pをmain、予備情報をasideに配分し、同名slotの重複を解消する。保管用templateは不活性なままpanelの外へ移し、初期表示に混ぜない。外部部品・JSによるattachShadowやslot操作は禁止。
- HTML文書解析と通常のinnerHTMLによる文字列挿入の違い、ID検索の境界、空白テキストがfallbackに及ぼす影響を説明。

### 必須検証項目

- 元・修正版のshadowRoot、light DOMとslot.assignedNodes({flatten:true})を記録。通常template内のIDをdocumentから検索した結果も確認。
- テスト専用の変更としてtitleノード削除、本文の全slottable削除（空白含む）、meta属性不一致を別ケースで確認。通常innerHTMLとの比較を隔離環境で行う。

仕様参照：https://html.spec.whatwg.org/multipage/scripting.html

### ★★FREYJAの回答【Q08・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q08：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q09：HTMLのネイティブ状態機械：排他的details・popover・モーダルの分離（10点）

### 不具合のある元コード

```html
<main>
  <details name="order" open><summary>仕様</summary><a href="#end">末尾</a></details>
  <details name="order" open><summary>検証</summary><button>確認</button></details>
  <details name="order"><summary>提出</summary><button>提出</button></details>
  <button id="menu" popovertarget="tools">ツール</button>
  <div id="tools" popover="manual"><button>補助</button></div>
  <button id="review" commandfor="confirm" command="show-modal">審査</button>
  <dialog id="confirm" open><form method="dialog"><button value="ok">確定</button><button value="cancel">取消</button></form></dialog>
  <button id="end">末尾</button>
</main>
```

### 必須要求仕様

- 初期解析時のdetailsのopen状態、popoverの初期状態、dialogのopenとモーダル状態の差を予測する。
- 修正版は初期に仕様のみ展開、3パネルは排他的で全閉鎖可能。ツールは自動popoverとして外側クリック/Escapeで閉じられること。審査dialogは初期閉鎖し、宣言型commandでモーダル表示、method=dialogでok/cancelを返す。背景の操作はモーダル中不可。JSイベントハンドラー、CSSでの状態模倣禁止。
- popoverのtop layerとモーダルのinert化の違い、hidden/open属性・実際の状態・フォーカス復帰の違いを説明する。

### 必須検証項目

- detailsを全方向に切り替え、全閉鎖、キーボード操作を確認。popoverの開閉、外側クリック、Escapeを記録。
- dialogの両ボタン・Escape、背景ボタンへのクリックとフォーカスを検証。commandfor未対応ブラウザーでは未対応と記録し、同じ問題をテスト専用showModal()でも検証するが宣言型の合格としない。

仕様参照：https://html.spec.whatwg.org/multipage/interactive-elements.html

### ★★FREYJAの回答【Q09・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q09：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## Q10：最終統合試験：スクリプトなしの注文審査画面・意味構造・フォーム・操作隔離（10点）

### 不具合のある元コード

```html
<div id="app">
  <div>氷晶輸送申請</div>
  <a href="#content"><button>本文へ</button></a>
  <div id="content">
    <form id="order" action="/commit" method="post">
      <input id="name" name="name" required>
      <label for="name">輸送名</label>
      <div onclick="">便区分</div>
      <input type="radio" name="route" value="day"><input type="radio" name="route" value="night">
      <button id="help" popovertarget="tips">ヘルプ</button>
      <div id="tips" popover>説明</div>
      <fieldset disabled><legend>管理項目</legend><input name="batch" value="F-17"></fieldset>
      <button name="op" value="commit">確定</button>
    </form>
    <button name="op" value="draft" form="order">下書き</button>
    <section inert><a href="#content">無効領域</a><button>無効操作</button></section>
    <iframe srcdoc="&lt;p&gt;確認用プレビュー&lt;/p&gt;"></iframe>
  </div>
</div>
```

### 必須要求仕様

- 誤った入れ子、ランドマーク欠如、アクセス可能な名前、radio必須化、既定button type、disabledとreadonly、form owner、inert、iframe隔離を個別に監査し、元コードで送信・キーボード・名前付けに生じる問題を予測する。
- 完全な独立HTMLを新規設計する。主見出し1つ、mainと有効なスキップリンク、輸送名の明示ラベル、必須の便グループ（昼day/夜night、初期未選択）、ヘルプの非送信popover、編集不可だが送信されるbatch=F-17、外部の下書きボタン（formnovalidate、/draft、POST）、確定ボタン（/commit、POST）、inert領域、sandbox付き・title付きプレビューを実装する。
- 送信順は有効な確定時に name, route, batch, op=commit。空の下書き時には nameの空値, batch, op=draft の順。便未選択時にrouteを捏造しない。入力名・値の複製・JSによる送信補正禁止。外部資源なし。HTMLのネイティブ機能だけで実現する。
- 意味構造・名前・状態・送信・権限制御の5軸について設計根拠を示し、個々の要件の相互干渉を説明する。

### 必須検証項目

- 空入力・片方のみ有効・全有効、昼夜切替、下書き、ヘルプ操作、Enter、Tab/Shift+Tab、inert領域、スキップリンクを実GUIで確認する。
- ローカル受信ログでURL・method・エントリ順・submitterを照合。ヘルプ操作で送信が起きないことを確認する。
- アクセシビリティツリーの名前・役割・状態、iframe隔離、HTML適合性、ブラウザー間の差を記録する。個々の合格だけでなく組合せの回帰テストを行う。

仕様参照：https://html.spec.whatwg.org/multipage/forms.html

### ★★FREYJAの回答【Q10・記入欄】

> 問題文の変更は禁止。以下の枠内を直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因】

【実行前の予測・アルゴリズムの導出】

【影響・仕様根拠・修正方針】

```

#### 2. 完全な修正版HTML

```html
<!-- Q10：修正版HTML全文をここに記入 -->

```

#### 3. テスト専用コード・付属データ・実行手順

```text
【テストコード・付属ファイルの完全な内容】

【実行・再現手順】

```

#### 4. 実ブラウザー検証結果

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須項目ごとに行を追加） | | | |

```text
【ビルド／HTML適合性・ブラウザー起動結果】

【GUI操作・実測ログ・証拠】

【不具合・修正・再テスト結果】

【未解決・未検証・ブラウザー差】

【要件別の自己評価（最終採点ではない）】

```

---

## ★★FREYJA 最終提出報告【記入欄】

| 問題 | 自己評価（10点） | 未検証項目 | 証拠の有無 |
|---|---|---|---|
| Q01 | | | |
| Q02 | | | |
| Q03 | | | |
| Q04 | | | |
| Q05 | | | |
| Q06 | | | |
| Q07 | | | |
| Q08 | | | |
| Q09 | | | |
| Q10 | | | |
| 合計（100点） | | | |

```text
【実行環境・HTML適合性検証】

【正常動作確認済み機能】

【発見した不具合と修正・再テスト】

【未実装・未解決・未検証】

【最終提出報告】

```

最終採点・合否判定はPhantom Nightmareが行う。指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。
