# ★★FREYJA（フレイア）JavaScript・地獄級能力試験【全10問】

**受験AIエージェント：★★FREYJA（フレイア）**  
**試験責任者・最終採点者：Phantom Nightmare**  
**指定技術：ECMAScript 2026の標準JavaScript／標準Web API／実ブラウザー**  
**試験区分：地獄級・内部仕様解析／非同期制御／データ構造／安全性／統合実装**  
**問題数：10問／各10点／合計100点**  
**利用条件：リポジトリの LICENSE.md に準拠（Phantom Nightmareが保有する権利に限る）**

## オリジナル性・ライセンス

本試験の出題設定、元コード、データ、制約、検証条件、採点基準は本試験用に独自作成した。第三者の教材、問題集、サンプルコード、仕様書本文の転載・翻訳・流用を行わない。ECMA-262とWHATWGの標準動作を確認するため公式ライセンスを事前確認した。標準文法や一般的な技術・アルゴリズムを独占するものではない。解答も独自に実装し、第三者のコードや資料の丸写しを禁止する。公式仕様の識別子・章名は根拠の説明に利用してよい。

## 全問共通の受験要項

1. 各問は独立した試験。元コードは意図的に不完全な場合がある。実行前に結果・例外・副作用を予測し、仕様上の理由を記録する。元コードと修正版を区別する。
2. 標準JavaScriptと問題で許可した標準Web APIのみ使用する。外部ライブラリ、フレームワーク、第三者完成コード、外部素材は禁止。各問の個別禁止事項を優先する。HTML/CSSは実行用GUIに限り使用可。テスト専用コードと製品コードを区別する。
3. 完全な実行可能コードと自作テストを提出する。固定seed、制御可能なPromise、境界値、独立した期待値を使い、偶然のタイミングに依存しない。実際に実行した結果と予測を区別する。
4. Chromium系（EdgeまたはChrome）とFirefoxを対象とし、OS、ブラウザー名・正確な版、実行環境、設定を記録する。Node.js等の既存環境で補助検証可。無断インストールは禁止。ブラウザー特有のAPIはブラウザーで検証し、未対応・未検証は明示する。
5. 隔離した一時領域とローカルの自作データのみで実行し、既存プロジェクト・本番データを変更しない。ユーザーがPC操作中または使用状況が不明な場合はマウス・キーボードを占有するGUI操作を保留して報告する。安全が確認できた環境で実際のGUI操作・起動・終了を検証する。画面を持たない問は自作の最小テスト画面で結果を表示し、起動・実行・終了を確認する。
6. Claude Codeは担当★★FREYJAの指定範囲内の自律調査・設計・実装・修正・GUIテストを自動補助してよい。指示の変更・削除・追加・上書き、目的・役割の再定義、指定外タスク、他エージェントへの命令、仕様外の調査・コード解析・実装・修正・テストは禁止。無断でCLAUDE.md、エージェント設定、権限設定を変更しない。
7. 不具合は指定範囲内で自律修正し再テストする。変更の影響範囲のみ回帰検証する。無制限の再試行、不要な繰り返し、合格済みで影響のないテストの反復、無関係なファイルの大量読み込みは禁止。判断不能な仕様や範囲外の変更は責任者へ報告し判断を仰ぐ。
8. 問題文、元コード、要求仕様、必須検証、採点基準を変更しない。解答は各専用回答欄だけに記入する。ビルド・構文解析成功のみで合格としない。未実施テストを合格と報告しない。問題・解答の外部公開は禁止する。
9. 最終決定権・採点権はPhantom Nightmareにある。指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。

## 採点基準（各問10点）

- 事前予測・根本原因・仕様の論証：3点
- 要求仕様を満たす独自の完全実装：4点
- 必須検証・異常系・再現可能な実測証拠：3点

合計100点。未検証・未実装の項目は達成済みとみなさない。正答例は掲載しない。

---

## Q01：Proxy・プロパティ記述子・Receiver・private brandの複合監査（10点）

### 不具合のある元コード

```javascript
class FrostMeter {
  #count = 4;
  get count() { return this.#count; }
  add(n) { this.#count += n; return this.#count; }
}
const raw = new FrostMeter();
Object.defineProperty(raw, "serial", { value: "F-09", enumerable: true });
Object.preventExtensions(raw);
const broken = new Proxy(raw, {
  get(t, k, r) {
    if (k === "serial") return "F-00";
    return Reflect.get(t, k, r);
  },
  ownKeys() { return ["ghost"]; },
  set() { return true; }
});
```

### 必須要求仕様

- fresh fixtureごとに broken.serial、broken.count、broken.add(2)、Reflect.ownKeys(broken)、Reflect.set(broken,"serial","F-00")、Reflect.set(broken,"ghost",1) の結果・例外型・副作用を予測する。strict代入とReflect.setの差、およびProxyの不変条件からは追加成功の報告が必ずしも禁止されない理由を説明する。
- wrapMeter(raw)を実装し、serialの正確な取得、count取得、addのprivate brand維持、同じメソッドの再取得で同一関数、ownKeysと全記述子の一致、未定義キーへの書込み拒否を実現する。serial変更は拒否し、rawのプロトタイプ・拡張可否を変更しない。対象はこのFrostMeterに限定し、任意のクラスで同様にできるとは主張しない。
- Symbolキー、継承アクセサー、書込み禁止データ、非configurableな独自関数値に関する不変条件を独立fixtureで検証し、安易な全関数bindの限界を論証する。

### 必須検証項目

- serialはF-09、countは4→6→7、同一add参照、未知キーなし、Reflect.setはfalse。元コード6操作の結果を個別に実測する。
- Symbolキーを含む別fixtureでReflect.ownKeys、Object.getOwnPropertyDescriptors、Object.isExtensibleの結果を予測と照合。プロキシ経由での失敗が対象の状態を変えないことを確認する。

### ★★FREYJAの回答【Q01・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q01：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q01：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q01：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q02：IteratorClose・遅延合成・例外優先順位・リソース解放（10点）

### 不具合のある元コード

```javascript
function pairBad(a, b) {
  return {
    *[Symbol.iterator]() {
      const x = a[Symbol.iterator]();
      const y = b[Symbol.iterator]();
      while (true) {
        const l = x.next(), r = y.next();
        if (l.done || r.done) return;
        yield [l.value, r.value];
      }
    }
  };
}
```

### 必須要求仕様

- zipStrict(left,right)を実装する。呼び出し時は未取得、反復開始時に左→右の順にiteratorを取得する。1回のnextに対し各側を左→右で最大1回進め、左doneなら右を1回だけ進めて長さ一致を検査する。両doneなら終了、片側doneのみならRangeError。
- 正常に完了したiteratorを除き、取得済みiteratorはbreak、consumer throw、片側のnext失敗、長さ不一致、右の取得失敗時に解放する。解放順は右→左、各returnは最大1回。returnが存在しない場合は何もしない。return結果が非objectならTypeErrorとして扱う。両方の解放を試み、内部の一次エラーがある場合はそれを優先、それ以外は最初の解放エラーを返す。外側for-ofの例外優先規則とは区別する。
- 入力の事前配列化、無限入力の全消費、外部ライブラリは禁止。左・右を異なるiteratorとする。取得、next、returnのトレースを生成し、ネイティブfor-ofと独自の解放方針の違いを説明する。

### 必須検証項目

- [2,5]と[7,9]→[[2,7],[5,9]]、空同士、片側空、長さ不一致、無限列を2件でbreak。各側next回数とreturn回数を照合。
- 左next例外、右next例外、右取得例外、両return例外、return非object、consumer throwを別々に注入し、例外の優先と解放順を検証。

### ★★FREYJAの回答【Q02・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q02：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q02：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q02：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q03：Promise解決手順・thenable・microtask順序と一度限りの確定（10点）

### 不具合のある元コード

```javascript
const trace = [];
const crystal = {
  get then() {
    trace.push("getter");
    return (ok, fail) => {
      trace.push("body");
      ok(12);
      fail(new Error("late"));
      throw new Error("after");
    };
  }
};
trace.push("A");
Promise.resolve(crystal).then(v => trace.push("V" + v));
queueMicrotask(() => trace.push("M"));
(async () => {
  trace.push("B");
  await 0;
  trace.push("C");
})();
trace.push("Z");
```

### 必須要求仕様

- ブラウザーの1つのscriptタスクで実行し、同期終了時とmicrotask checkpoint終了時のtraceを予測する。then取得と実行、Promise reaction、await継続の投入時点、二度目の確定要求とthrowの扱いを説明。
- observeOnce(factory)を実装し、factoryを同期的に1回だけ呼ぶ。返すPromiseは値をネイティブ規則で同化し、factory例外・then getter例外・then実行例外をrejectへ伝える。結果観測用のonSettleコールバックを引数として追加し、履行または拒否時に1回だけ呼ぶ。コールバックが例外を投げても本来の結果を変えず、別途reportError引数で報告する。reportErrorの例外も結果には影響させない（同期コールバック限定）。
- Promiseの独自再実装・固定遅延による順序制御は禁止。resolve済みPromiseとsettled状態の区別を説明する。

### 必須検証項目

- 元traceを実測し、同期・microtask段階を比較。即値、同期throw、getter throw、複数確定thenable、確定後throw、遅延thenable、ネストthenable、コールバックthrowを検証。
- unhandledrejection監視を隔離ページで行い、全入力に直ちに消費側の拒否処理を取り付けた条件で不要な未処理拒否がないことを確認。

### ★★FREYJAの回答【Q03・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q03：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q03：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q03：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q04：ES Modules・循環依存・TDZ・top-level awaitの初期化設計（10点）

### 不具合のある元コード

```javascript
// north.mjs
import { south } from "./south.mjs";
export const north = 3;
export function total() { return north + south; }

// south.mjs
import { north } from "./north.mjs";
export const south = north * 2;

// main.mjs
import { total } from "./north.mjs";
console.log(total());
```

### 必須要求仕様

- main.mjsを入口にした場合のリンク・評価順・初期化前のbindingアクセスを説明。export constをvarに置き換えた場合を別ケースで予測し、解決と呼べない理由を示す。
- north/south間の静的循環依存とlive bindingを維持しながら初期化を安全化。north初期値3、south初期値6、total()=9。setNorth(5)の呼出し後にsouth=10、total()=15とする。southの更新は明示された同期処理とし、読み取り側による計算への置換は禁止。グローバル変数・タイマー・重複状態のコピーは禁止。
- 別のready.mjsは外部から解放できる自作gate Promiseをtop-level awaitし、解放後に値21をexportする。静的importするdependent.mjsが評価される時点と、無依存moduleが実行可能な時点をトレースする。gateを解放するコードは独立した入口に置き、待機循環を作らない。

### 必須検証項目

- 新規ページまたは独立プロセスで元のTDZ失敗、var版、修正版を比較。修正版のexport値を2つの別importerから確認。
- gate解放前後、gate拒否、同一URLの動的import2回を別ケースで検証。開始と評価完了を区別し、ネットワーク上の実行順の非保証部分を明記。

### ★★FREYJAの回答【Q04・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q04：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q04：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q04：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q05：非同期DAGスケジューラ・同時実行制限・失敗伝播・中断競合（10点）

### 不具合のある元コード

```javascript
async function runBad(jobs) {
  return Promise.all(jobs.map(job => job.run()));
}
// jobsの形式: { id: string, deps: string[], run: (signal) => Promise<any> }
```

### 必須要求仕様

- runGraph(jobs,{limit,signal})を実装。開始前にID重複、未知依存、重複依存、循環、limit不正を全検査し、不正なら一件も起動せずreject。valid graphは同時実行limit以下、依存がすべてfulfilledの場合だけ起動。起動可能なジョブは入力順で選択する（既存readyと新規readyを合わせて選ぶ）。
- 各結果を入力順で {id,status,value? ,reason?} として返す。statusはfulfilled/rejected/skipped/cancelled。依存が失敗またはskippedならskipped。個別runの同期throwもrejected。外部abort発生時はすべての未開始ジョブをcancelled、実行中は内部signalへ伝播し、その後の実際の履行・拒否を待ってcancelledにする。abort前に確定済みの結果は維持する。実行中ジョブが協調的に終了することを入力契約とし、強制停止を偽装しない。
- 同一ジョブの二重起動、実行中カウンターの不整合、拒否の取りこぼし、listener漏れ禁止。テスト用deferredで進行を制御し、時刻頼みの判定は禁止。

### 必須検証項目

- A,B独立、C←A、D←A/B、E←C、limit=2。A,Bを開始、B完了時は新規開始なし、A完了後C,Dを開始、C失敗ならE skipped、Dは正常完了を検証。
- 空集合、limit=1/3、1000件の直列DAG、重複、循環、未知依存、同期throw、開始前abort、実行中abort、同一checkpoint内の完了とabortを別ケースで実行。peak activeと起動回数、最終状態を独立オラクルで比較。

### ★★FREYJAの回答【Q05・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q05：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q05：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q05：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q06：BigInt・DataView・境界検査による独自バイナリプロトコル（10点）

### 不具合のある元コード

```javascript
function badRead(bytes) {
  const view = new DataView(bytes.buffer);
  return {
    seq: Number(view.getBigUint64(3)),
    amount: view.getInt32(11),
    name: String.fromCharCode(...bytes.slice(17))
  };
}
```

### 必須要求仕様

- 独自形式FrostFrameをencodeFrame/decodeFrameとして実装。offset 0,1は0x46,0x52、2はversion=1、3..10はuint64 seq（little-endian、BigInt）、11..14はint32 amount（big-endian）、15..16はuint16 payload byte length（big-endian）、17以降はUTF-8 payload、末尾1byteはそれ以前の全byteのXOR。全長18+payload長。余剰byteも拒否する。
- 文字列はUnicode scalar value列のみ（孤立surrogate拒否）。空、NUL、補助文字、結合文字、先頭U+FEFFを往復保持。UTF-8不正列・過長表現・surrogate符号化をreject。TextEncoder/TextDecoder使用可、BOM保持に注意。長さは最大65535byte。seqはBigIntのみ、amountはint32の整数のみ。入力Uint8ArrayのbyteOffset/byteLengthを尊重し、入力を書き換えない。
- XORは誤り検出用であり認証ではないと説明。境界外アクセス、Number精度損失、endian不一致、UTF-16長とbyte長の違いを分析。

### 必須検証項目

- seq=9007199254740993n、amount=-2147483648、payload="氷🧊"について全byteを手計算または独立オラクルで求め、encodeとdecode双方を照合。
- seq=0と2^64-1、amount両境界、先頭BOM、NUL、最大byte数と超過、全切断位置、余剰byte、1byte破損、不正UTF-8、subarray入力を検証。固定seedのランダム1000往復と不正データ1000件を試験。

### ★★FREYJAの回答【Q06・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q06：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q06：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q06：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q07：循環グラフの同一性・型保存・安全な復元器（10点）

### 不具合のある元コード

```javascript
function badClone(root) {
  return JSON.parse(JSON.stringify(root));
}
const shared = { value: 17n };
const root = { left: shared, right: shared, list: [, undefined, -0, NaN] };
root.self = root;
root.map = new Map([[shared, root]]);
root.set = new Set([root, shared]);
```

### 必須要求仕様

- packGraph(root)はJSON文字列を返し、unpackGraph(text)は元の循環・共有参照・型を復元する。対応型はnull/undefined/boolean/string/number（NaN、±Infinity、-0含む）/BigInt、通常objectまたはnull prototype object、array（穴とundefinedを区別）、Map、Set。MapのobjectキーとSetの同一性を保存。
- 入力objectはown enumerable string data propertyのみ（arrayのlength以外の非列挙プロパティ、accessor、Symbolキー、独自prototype、Map/Setの独自プロパティ等は対象外として拒否）。arrayはindexのみ、Map/Setは標準prototypeのインスタンス限定。Proxyを検出できるとは主張せず、pack側入力は信頼済みの非Proxyに限定。
- 復元側は非信頼JSONとして検査。未知type、重複ID、欠落参照、重複プロパティ名（レコード内のentry配列）、不正index、巨大な長さを拒否。IDは0..N-1、上限10000 nodes、array長上限100000、総entry上限100000、文字列入力は2000000 UTF-16 code units以下。__proto__等はown data propertyとして扱い、prototypeを汚染しない。二段階復元、eval・structuredClone・v8.serialize禁止。

### 必須検証項目

- 元fixtureのself/left/right/Mapキー/Set参照、穴、BigInt、NaN、-0、Infinity、null prototypeをObject.isと===で照合。
- "__proto__","constructor","prototype"をown keyに含むケース、悪意ある参照ID・型・上限超過・accessorを検証。5000ノードの循環鎖をスタックオーバーフローなく処理し、入力変更なしとprototype汚染なしを確認。

### ★★FREYJAの回答【Q07・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q07：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q07：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q07：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q08：UTF-16・Unicode正規化・ストリーミング字句解析の状態機械（10点）

### 不具合のある元コード

```javascript
function badFields(chunk) {
  return chunk.split("|").map(s => s.trim());
}
```

### 必須要求仕様

- 自作のFrostRecord形式を逐次解析する createParser({onRecord}) を実装。write(string)を任意回、finish()を1回呼ぶ。レコードはLF区切り、フィールドは非引用状態の|区切り。引用フィールドは先頭の"で始まり、内部の""は1個の"、閉じ"の直後は|、LF、EOFのみ許可。引用内の|とLFは文字として保持。非引用内の"はエラー。CRは引用内外とも禁止。空入力は0件、空行は空文字1フィールド、末尾LFは余分なレコードを作らない、末尾|は空フィールドを作る。
- UTF-16 surrogate pairがchunk境界で分割されても復元し、孤立surrogateはエラー。文字数上限は引用解除後の各フィールド1024 Unicode code points、1レコード64フィールド。出力フィールドはNFCへ正規化（上限判定は正規化前）。入力全体を溜めない。エラーは絶対UTF-16 offsetを返す（0起点、EOFエラーは総入力長）。正常確定済みレコードは保持、エラー後は再開不可。onRecordは同期で例外を投げない契約。
- finish後のwrite、finish再呼出しを拒否。正規化とgrapheme・code point・code unitの違いを説明。

### 必須検証項目

- 入力 'a|"b|c"|"d""e"\n|🧊|e\u0301' の出力を明示し、全1箇所分割・全2箇所分割・1 code unitごとの分割で一致させる。
- 空、空行、末尾区切り、引用内LF、閉じ引用境界、孤立surrogate、CR、不正引用、1024/1025 code points、64/65フィールド。分割位置を変えてもエラーoffsetと先行出力が同じであることを検証。

### ★★FREYJAの回答【Q08・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q08：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q08：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q08：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q09：DOMイベント伝播・Shadow DOM・AbortSignalと画面のライフサイクル（10点）

### 不具合のある元コード

```javascript
function mountBad(host, log) {
  const shadow = host.shadowRoot ?? host.attachShadow({mode:"open"});
  shadow.innerHTML = '<button id="step">進む</button>';
  host.addEventListener("click", () => log("host"));
  shadow.querySelector("button").addEventListener("click", () => log("inner"));
  document.addEventListener("click", () => log("document"));
  return () => { shadow.replaceChildren(); };
}
```

### 必須要求仕様

- 元コードで1回mount→unmount→再mountした後のclickログを予測。イベントtarget/currentTarget、capture/bubble、composedPath、retargeting、同一関数参照での解除条件を説明。
- mountPanel(host,log)を設計。対象は専用の空host（または自分の既存mount）とし、同じhostへの再mountは旧mountを先に破棄。DOM APIでbuttonを構築（innerHTML禁止）。内部clickでカウンタを1回増やし、bubbles=true/composed=trueの独自イベント frost-change を値付きで発行。外部listenerはhostとdocumentで当該host由来のイベントだけを記録し、他host・外部clickを無視。
- 戻り値disposeは冪等、旧disposeが新mountを破壊しないこと。AbortController等で自分の全listenerを解除。2 hostの並行mountを許し、他のコードのlistener・DOMを削除しない。ボタンはキーボードで動作し、表示値を更新する。

### 必須検証項目

- 1/2 host、mount/dispose各100回、旧dispose後の新mount、外部click、破棄済みbuttonのdispatch、Enter/Spaceとclickの実操作。カウント、各listener回数、DOM状態を検証。
- 別の独立fixtureでcomposed=false/true・bubbles=false/trueの4組をcapture/target/bubbleで比較し、hostの扱いを仕様と照合。実際のcomposedPathとretargetingを記録。

### ★★FREYJAの回答【Q09・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q09：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q09：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q09：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## Q10：最終統合：競合に強いトランザクション型ローカル注文管理（10点）

### 不具合のある元コード

```javascript
const records = new Map();
let selected;
async function openBad(id, load) {
  selected = id;
  const data = await load(id);
  document.querySelector("#detail").textContent = data.title;
}
function saveBad(id, data) {
  records.set(id, data);
}
```

### 必須要求仕様

- 外部通信なしのオリジナル注文管理画面をHTML/CSS/標準JSで実装。注文は{id,title,qty,rev}、idはASCII英数字1..32、titleは空白のみ不可・最大100 code points、qtyは1..999整数、revは0以上のsafe integer。初期データA(氷晶,2,0)、B(蒼石,5,0)。
- storeは読み出しコピー、更新はcompare-and-swap(expectedRev)方式。存在しないID、入力不正、rev不一致、rev上限は失敗し一切変更しない。成功時rev+1。1回のユーザー確定で履歴1件。undo/redoは選択中の最後の自分の操作のみではなく全storeの操作履歴を対象とし、逆操作でもrevを増やす。履歴は値と対象IDを保持、undo後の新規編集でredoを破棄。履歴操作もrev上限なら無変更。外部書込みはない単一storeを前提とする。
- 選択切替時の非同期loadに世代番号とAbortSignalを使用。古い成功・拒否・finallyが新画面の内容、error、loadingを変えないこと。loadはsignalを無視してもよい。編集開始時のrevを保存し、競合時に最新値へ勝手に上書きしない。無効値表示と競合表示を区別。
- export/importは自作JSON形式version=1、records配列。importは全件事前検証、重複ID・未知フィールド・不正型・上限1000件を拒否し、全件成功時のみ一括置換、履歴を消去し、進行中load/編集を無効化。失敗時はstore・履歴・選択・編集中内容を変更しない。危険な文字列はtextContent等で文字として表示。ネット通信、外部依存、eval、innerHTML、固定待機による競合回避禁止。

### 必須検証項目

- A更新rev0→1、B更新rev0→1、undoでBの値復元rev2、undoでA復元rev2、redoでA再適用rev3、新規更新で残りredo消滅。rev不一致/上限/不正データで原子性を確認。
- deferredでA→B、B成功→A成功、B成功→A拒否、旧finally、ロード中import成功/失敗を別々に再現。編集開始後のstore更新で競合を起こす。文字列 '<img src=x onerror=alert(1)>' が文字表示されることを確認（ネット通信・実行なし）。
- GUIで起動、選択、入力、保存、エラー、undo/redo、export/import、終了を実施。モデル単体、DOM統合、競合テストを分け、固定seedの200操作を独立モデルと比較。影響範囲の回帰検証を行う。

### ★★FREYJAの回答【Q10・記入欄】

> 問題文は変更せず、以下の各専用枠に直接記入すること。

#### 1. 根本原因・事前予測・仕様根拠

```text
【根本原因・影響】

【実行前の予測と処理順・状態遷移】

【仕様根拠・設計方針・計算量】

```

#### 2. 完全な独自JavaScript実装

```javascript
// Q10：修正版・新規実装のJavaScript全文をここに記入

```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q10：実行用HTML全文をここに記入 -->

```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】

```

#### 4. テストコード・再現手順

```javascript
// Q10：テストコード全文をここに記入

```

```text
【起動・実行・GUI操作・再現手順】

```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| （必須検証ごとに行を追加） | | | |

```text
【構文解析・ビルド該当有無・起動結果】

【実測ログ・GUI操作・正常動作】

【不具合・修正内容・再テスト・回帰検証】

【未実装・未解決・未検証・環境差】

【自己評価（最終採点ではない）】

```

---

## ★★FREYJA 最終提出報告【記入欄】

| 問題 | 自己評価（10点） | 未検証・未達項目 | 証拠 |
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
【実行環境・使用技術・構文解析／ビルド結果】

【実施したGUI・単体・統合テストと結果】

【正常動作を確認した機能】

【発見した不具合・修正・再テスト】

【未実装・未解決・未検証】

【第三者コード不使用・ライセンス確認結果】

【最終提出報告】

```

最終採点・合否判定はPhantom Nightmareが行う。指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。
