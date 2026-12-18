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
元コードの broken プロキシには、次の4つの欠陥がある。
(1) get トラップの serial
 serial に対して "F-00" を返している。しかし対象 raw の serial は、enumerable のみ指定の defineProperty で作られている。このため writable:false・configurable:false のデータプロパティで、値は "F-09" である。
 → Proxy の [[Get]] 不変条件（値が一致しなければならない）に違反し、TypeError になる。
(2) Receiver
 Reflect.get(t, k, r) に Receiver としてプロキシ r を渡している。
 → 継承アクセサー count の getter と add メソッドが this=Proxy で実行される。Proxy は #count を持たないため、PrivateGet が TypeError になる。
 → private brand は Proxy を通過しない。転送しても brand は得られない。
(3) ownKeys トラップ
 ["ghost"] を返している。
 → 非 configurable の "serial" が欠けているため TypeError。さらに対象は拡張不可なので、対象のキー集合と完全に一致する必要もある。
(4) set トラップ
 常に true を返している。
 → serial（書込不可・非 configurable で値が異なる）では、不変条件違反の TypeError。
 → 存在しない ghost では「成功」と報告するが、何も保存されない。偽の成功である。
影響：serial・count・add・ownKeys がすべて例外になる。書込みは失敗を隠すか、例外になる。

【実行前の予測と処理順・状態遷移】
元コードの6操作。いずれも新しい fixture で1回ずつ実行した。
① broken.serial → TypeError（get 不変条件）。副作用なし。
② broken.count → TypeError（getter の this=Proxy で #count を読めない）。副作用なし。
③ broken.add(2) → TypeError（add 内の this.#count が Proxy に対して失敗）。#count は 4 のまま。
④ Reflect.ownKeys(broken) → TypeError（"serial" の欠落と、拡張不可の対象への余分な "ghost"）。
⑤ Reflect.set(broken,"serial","F-00") → TypeError（trap は true だが、対象の固定値 "F-09" と異なる）。
⑥ Reflect.set(broken,"ghost",1) → true。raw に ghost は作られず、拡張可否も変わらない。
・strict 代入との差：
 Reflect.set は trap の真偽値をそのまま返す。
 strict モードの代入 broken.ghost = 1 は、[[Set]] が false を返したときだけ TypeError になる。trap が true を返すので例外にならず、黙って何も起きない。
 broken.serial = "F-00" は、[[Set]] 内部の不変条件検査で TypeError になる。
・追加の「成功」報告が禁止されない理由：
 Proxy の [[Set]] が結果を検査するのは、対象が当該キーを「自前の非 configurable プロパティ」として持つ場合だけである。対象は (a) 書込不可で値が異なるデータ、または (b) setter のないアクセサーのとき違反になる。
 "ghost" は対象に存在しないので、検査そのものが行われない。拡張不可の制約は [[DefineOwnProperty]]／[[GetOwnProperty]]／[[OwnPropertyKeys]] の不変条件で検査されるもので、[[Set]] の戻り値には及ばない。
・状態遷移：wrapMeter 経由では count が 4 → add(2)=6 → add(1)=7。add は raw の #count を直接更新し、別ラッパーからも同じ値が見える。
・実測：6操作すべて予測どおり（Edge・Chrome・Node）。V8 の例外メッセージは次の通りで、Edge と Chrome は同じエンジン。
 serial：'get' on proxy: property 'serial' is a read-only and non-configurable data property on the proxy target but the proxy did not return its actual value (expected 'F-09' but got 'F-00')
 count／add：Cannot read private member #count from an object whose class did not declare it
 ownKeys：'ownKeys' on proxy: trap result did not include 'serial'
 set serial：'set' on proxy: trap returned truish for property 'serial' which exists in the proxy target as a non-configurable and non-writable data property with a different value

【仕様根拠・設計方針・計算量】
仕様根拠：ECMA-262（2027 ドラフト。2026-12-19 に目次で確認）
・10.5.8 [[Get]]：自前の非 configurable・書込不可データは同値を返す必要がある。setter・getter のない非 configurable アクセサーは undefined を返す必要がある。
・10.5.9 [[Set]]：trap が true を返したときの検査は、上記の自前非 configurable プロパティに限られる。
・10.5.11 [[OwnPropertyKeys]]：非 configurable キーを必ず含める。対象が拡張不可なら、対象のキーと完全に一致させる。
・10.5.5 [[GetOwnProperty]]
・7.3.30 PrivateGet ／ 7.3.26 PrivateElementFind：private 名は、その要素を持つオブジェクト自身にしか見つからない。Proxy は透過しない。
設計：
・get：Reflect.get(t, k, t) とし、Receiver を raw に固定する。これで継承 getter の count が brand を持つ this で動く。
・brand が必要なメソッド：FrostMeter.prototype の自前メソッド（constructor を除く）だけを対象にする。元の関数ごとに、raw へ固定した代理関数を1つだけ作り、Map にキャッシュする。再取得しても同じ参照になる。constructor は包まないので m.constructor === FrostMeter が保たれる。
・対象に自前の非 configurable・書込不可の関数値がある場合、不変条件により同じ値を返す義務がある。そのため包まない（防御）。
・set／defineProperty は常に false を返す。serial の変更、未定義キーの追加、count への代入をすべて拒否し、strict 代入は TypeError になる。
・deleteProperty は自前キーなら false。setPrototypeOf は false。
・ownKeys／getOwnPropertyDescriptor／has／getPrototypeOf／isExtensible はトラップを置かず、既定の転送にする。これで記述子と拡張可否が raw と完全に一致し、raw は一切変更されない。
・wrap 時に brand を確認する。Object.getPrototypeOf(raw) === FrostMeter.prototype であることと、count の getter を raw で呼んで TypeError にならないことを確認する。
・対象範囲：このFrostMeter 専用である。任意のクラスへの一般化は主張しない。理由は次の通り。メソッドが this を返す・比較する、static メソッド、他の private 名、getter が this を外へ出す、など一般には何を包むべきか決められない。
安易な全関数 bind の限界（独立 fixture で実測）：
・自前の非 configurable・書込不可の関数値を bind して返すと、[[Get]] 不変条件違反で TypeError になる。
・アクセスのたびに新しい関数ができ、同一性が失われる（naive.add !== naive.add）。
・constructor まで bind され、元のクラスと一致しなくなる。
・自前で固定された add を持つ FrostMeter は、そもそも代理関数に置き換えられない。wrapMeter は同値を返す義務を守り、呼び出し時の brand 失敗（TypeError）として表面化させる。
・継承アクセサーは不変条件の対象外なので、任意の値に偽装できる。プロキシの不変条件は「自前の固定プロパティ」しか守らない。
計算量：各操作 O(1)。キャッシュは対象メソッド数（1件）。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q01：修正版・新規実装のJavaScript全文をここに記入
// Q01 製品コード（★★FREYJA 独自実装）
// FrostMeter と元コードの fixture 生成、および修正版 wrapMeter。
export class FrostMeter {
  #count = 4;
  get count() { return this.#count; }
  add(n) { this.#count += n; return this.#count; }
}

// 元コードの fixture（呼び出しごとに新しい raw と broken を作る）
export function makeOriginal() {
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
  return { raw, broken };
}

const COUNT_GETTER = Object.getOwnPropertyDescriptor(FrostMeter.prototype, "count").get;
// FrostMeter.prototype が持つ自前メソッド（constructor を除く）。private brand が必要なのはこれらだけ。
const BRANDED_METHODS = new Set(
  Reflect.ownKeys(FrostMeter.prototype).filter((k) => k !== "constructor" &&
    typeof Object.getOwnPropertyDescriptor(FrostMeter.prototype, k).value === "function")
    .map((k) => FrostMeter.prototype[k])
);

// wrapMeter：このFrostMeter専用の読み取り専用ビュー。
// ・get は Receiver を raw に固定して private brand を持つ this で getter を呼ぶ
// ・brand が必要なメソッドは raw に固定した代理関数を返し、元関数ごとに1つだけ作ってキャッシュ（同一参照）
// ・ownKeys / getOwnPropertyDescriptor / has / getPrototypeOf / isExtensible は既定動作（raw へそのまま転送）
// ・set / defineProperty は常に false（serial 変更・未定義キー追加・count 代入を拒否）
// ・raw のプロトタイプと拡張可否は一切変更しない
export function wrapMeter(raw) {
  if (Object.getPrototypeOf(raw) !== FrostMeter.prototype) throw new TypeError("wrapMeter: FrostMeter の直接のインスタンスではない");
  try { Reflect.apply(COUNT_GETTER, raw, []); } // private brand の確認（#count を持たなければ TypeError）
  catch { throw new TypeError("wrapMeter: #count を持たない（FrostMeter の brand がない）"); }
  const cache = new Map(); // 元の関数 → raw に固定した代理関数
  const handler = {
    get(t, k) {
      const value = Reflect.get(t, k, t);
      if (typeof value !== "function" || !BRANDED_METHODS.has(value)) return value;
      // 自前の書込み不可・再定義不可データプロパティなら同じ値を返す義務がある（FrostMeterには存在しないが防御）
      const own = Reflect.getOwnPropertyDescriptor(t, k);
      if (own && !own.configurable && "value" in own && !own.writable) return value;
      let bound = cache.get(value);
      if (!bound) {
        bound = { [value.name]: function (...args) { return Reflect.apply(value, t, args); } }[value.name];
        cache.set(value, bound);
      }
      return bound;
    },
    set() { return false; },
    defineProperty() { return false; },
    deleteProperty(t, k) { return !Object.hasOwn(t, k); }, // 自前キーの削除は拒否、無いキーの削除は true（不変条件どおり）
    setPrototypeOf() { return false; },
    preventExtensions(t) { return Reflect.isExtensible(t) ? false : true; } // 既に拡張不可なので true（状態は変えない）
  };
  return new Proxy(raw, handler);
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q01：実行用HTML全文をここに記入 -->
<!-- ファイル：q01/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q01 最小テスト画面：Proxy・記述子・Receiver・private brand</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q01 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q01" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイル】
・q01/solution.mjs：製品コード。上の「完全な独自JavaScript実装」と同じ内容。
・共通テストハーネス：Q02～Q10 も同じものを使う。全文は以下の通り。

--- lib/cdp.mjs ---
// テスト専用：Chrome DevTools Protocol を使う最小クライアント（★★FREYJA 自作）。
// headless の Edge / Chrome を起動し、信頼された入力イベント（Input.dispatch*）で操作する。
// OS のマウス・キーボードは使わない。
import { spawn } from 'node:child_process';
import { mkdtempSync, rmSync } from 'node:fs';
import { tmpdir } from 'node:os';
import path from 'node:path';

export const BROWSERS = {
  edge: 'C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe',
  chrome: 'C:/Program Files/Google/Chrome/Application/chrome.exe',
};
export const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

class Conn {
  constructor(url) { this.url = url; this.id = 0; this.pending = new Map(); this.listeners = new Set(); }
  open() {
    return new Promise((res, rej) => {
      this.ws = new WebSocket(this.url);
      this.ws.onopen = () => res();
      this.ws.onerror = (e) => rej(new Error('ws error'));
      this.ws.onmessage = (ev) => {
        const m = JSON.parse(ev.data);
        if (m.id !== undefined) {
          const p = this.pending.get(m.id);
          if (p) { this.pending.delete(m.id); m.error ? p.rej(new Error(m.error.message + ' ' + (m.error.data || ''))) : p.res(m.result); }
        } else for (const l of [...this.listeners]) l(m);
      };
    });
  }
  send(method, params = {}, sessionId) {
    const id = ++this.id; const msg = { id, method, params };
    if (sessionId) msg.sessionId = sessionId;
    this.ws.send(JSON.stringify(msg));
    return new Promise((res, rej) => this.pending.set(id, { res, rej }));
  }
  on(fn) { this.listeners.add(fn); return () => this.listeners.delete(fn); }
  waitFor(pred, timeout = 10000) {
    return new Promise((res, rej) => {
      const t = setTimeout(() => { off(); rej(new Error('timeout')); }, timeout);
      const off = this.on((m) => { if (pred(m)) { clearTimeout(t); off(); res(m); } });
    });
  }
}

export async function launch(name, port) {
  const base = process.env.FX_TMP || tmpdir();
  const dir = mkdtempSync(path.join(base, `fx-${name}-`));
  const proc = spawn(BROWSERS[name], ['--headless=new', `--remote-debugging-port=${port}`, `--user-data-dir=${dir}`,
    '--no-first-run', '--no-default-browser-check', '--disable-extensions', '--disable-sync',
    '--disable-background-networking', '--disable-component-update', '--lang=ja', 'about:blank'], { stdio: 'ignore' });
  let ver;
  for (let i = 0; i < 150 && !ver; i++) {
    try { ver = await (await fetch(`http://127.0.0.1:${port}/json/version`)).json(); } catch { await sleep(100); }
  }
  if (!ver) { proc.kill(); throw new Error('browser did not start'); }
  const conn = new Conn(ver.webSocketDebuggerUrl); await conn.open();
  return {
    name, proc, conn, version: ver.Browser, userAgent: ver['User-Agent'],
    newPage: (o) => newPage(conn, o),
    async close() {
      try { await Promise.race([conn.send('Browser.close'), sleep(3000)]); } catch {}
      await Promise.race([new Promise((r) => proc.once('exit', r)), sleep(5000)]);
      if (proc.exitCode === null) proc.kill();
      await sleep(300);
      try { rmSync(dir, { recursive: true, force: true }); } catch {}
    },
  };
}

const KEYS = {
  Tab: { key: 'Tab', code: 'Tab', windowsVirtualKeyCode: 9 },
  Enter: { key: 'Enter', code: 'Enter', windowsVirtualKeyCode: 13, text: '\r' },
  Escape: { key: 'Escape', code: 'Escape', windowsVirtualKeyCode: 27 },
  Space: { key: ' ', code: 'Space', windowsVirtualKeyCode: 32, text: ' ' },
  Backspace: { key: 'Backspace', code: 'Backspace', windowsVirtualKeyCode: 8 },
  ArrowDown: { key: 'ArrowDown', code: 'ArrowDown', windowsVirtualKeyCode: 40 },
  ArrowUp: { key: 'ArrowUp', code: 'ArrowUp', windowsVirtualKeyCode: 38 },
};

export async function newPage(conn, { width = 1280, height = 800, dpr = 1, newContext = true, initScript } = {}) {
  let browserContextId;
  if (newContext) ({ browserContextId } = await conn.send('Target.createBrowserContext', { disposeOnDetach: true }));
  const { targetId } = await conn.send('Target.createTarget', { url: 'about:blank', browserContextId });
  const { sessionId } = await conn.send('Target.attachToTarget', { targetId, flatten: true });
  const p = new Page(conn, sessionId, targetId, browserContextId);
  p.logs = [];
  conn.on((m) => {
    if (m.sessionId !== sessionId) return;
    if (m.method === 'Log.entryAdded') p.logs.push(m.params.entry.text);
    if (m.method === 'Runtime.consoleAPICalled') p.logs.push('console:' + m.params.args.map((a) => a.value).join(' '));
    if (m.method === 'Runtime.exceptionThrown') p.logs.push('exception:' + m.params.exceptionDetails.exception?.description);
  });
  await p.send('Page.enable'); await p.send('Runtime.enable'); await p.send('Log.enable');
  await p.send('Emulation.setDeviceMetricsOverride', { width, height, deviceScaleFactor: dpr, mobile: false });
  if (initScript) await p.send('Page.addScriptToEvaluateOnNewDocument', { source: initScript });
  return p;
}

export class Page {
  constructor(c, sid, targetId, ctx) { this.c = c; this.sid = sid; this.targetId = targetId; this.ctx = ctx; }
  send(m, p) { return this.c.send(m, p, this.sid); }
  waitLoad(timeout = 10000) { return this.c.waitFor((m) => m.sessionId === this.sid && m.method === 'Page.loadEventFired', timeout); }
  async goto(url) { const l = this.waitLoad(); await this.send('Page.navigate', { url }); await l; await sleep(50); }
  async eval(expression, contextId) {
    const r = await this.send('Runtime.evaluate', { expression, awaitPromise: true, returnByValue: true, contextId });
    if (r.exceptionDetails) throw new Error('eval: ' + (r.exceptionDetails.exception?.description || r.exceptionDetails.text));
    return r.result.value;
  }
  async rect(sel, contextId) {
    return this.eval(`(()=>{const e=${sel.startsWith('(') ? sel : `document.querySelector(${JSON.stringify(sel)})`};e.scrollIntoView({block:'center'});const r=e.getBoundingClientRect();return {x:r.x+r.width/2,y:r.y+r.height/2,w:r.width,h:r.height}})()`, contextId);
  }
  async mouse(x, y, { button = 'left', clickCount = 1 } = {}) {
    await this.send('Input.dispatchMouseEvent', { type: 'mouseMoved', x, y });
    await this.send('Input.dispatchMouseEvent', { type: 'mousePressed', x, y, button, clickCount });
    await this.send('Input.dispatchMouseEvent', { type: 'mouseReleased', x, y, button, clickCount });
  }
  async click(sel) { const r = await this.rect(sel); await this.mouse(r.x, r.y); return r; }
  async key(name, modifiers = 0, extra = {}) {
    const k = KEYS[name]; if (!k) throw new Error('unknown key ' + name);
    const { text, ...rest } = k;
    await this.send('Input.dispatchKeyEvent', { type: text ? 'keyDown' : 'rawKeyDown', modifiers, ...rest, ...(text ? { text, unmodifiedText: text } : {}), ...extra });
    await this.send('Input.dispatchKeyEvent', { type: 'keyUp', modifiers, ...rest });
  }
  async selectAll() {
    await this.send('Input.dispatchKeyEvent', { type: 'rawKeyDown', modifiers: 2, key: 'a', code: 'KeyA', windowsVirtualKeyCode: 65, commands: ['selectAll'] });
    await this.send('Input.dispatchKeyEvent', { type: 'keyUp', modifiers: 2, key: 'a', code: 'KeyA', windowsVirtualKeyCode: 65 });
  }
  async type(text) { await this.send('Input.insertText', { text }); }
  async fill(sel, text) { await this.click(sel); await this.selectAll(); await this.key('Backspace'); if (text) await this.type(text); }
  // 操作後にナビゲーションが起きたかを判定する
  async actAndMaybeNav(fn, timeout = 1500) {
    let nav = false;
    const w = this.waitLoad(timeout).then(() => { nav = true; }).catch(() => {});
    await fn(); await w; await sleep(50); return nav;
  }
  async frameTree() { return (await this.send('Page.getFrameTree')).frameTree; }
  async isolated(frameId) { return (await this.send('Page.createIsolatedWorld', { frameId, worldName: 'fx-test' })).executionContextId; }
  async axTree() { return (await this.send('Accessibility.getFullAXTree')).nodes; }
  async close() {
    try { await this.c.send('Target.closeTarget', { targetId: this.targetId }); } catch {}
    if (this.ctx) try { await this.c.send('Target.disposeBrowserContext', { browserContextId: this.ctx }); } catch {}
  }
}

// 判定記録
export function makeChecker() {
  const checks = [];
  const fn = (id, expected, actual, note) => {
    const pass = JSON.stringify(expected) === JSON.stringify(actual);
    checks.push({ id, pass, expected, actual, ...(note ? { note } : {}) });
    return pass;
  };
  fn.list = checks;
  return fn;
}

--- lib/server.mjs ---
// テスト専用：127.0.0.1 だけで待ち受ける静的ファイル配信＋受信ログ（★★FREYJA 自作）。
// 外部へは一切通信しない。キャッシュの影響を避けるため Cache-Control: no-store を返す。
import http from 'node:http';
import { readFile } from 'node:fs/promises';
import path from 'node:path';

const TYPES = { '.html': 'text/html; charset=utf-8', '.png': 'image/png', '.js': 'text/javascript; charset=utf-8', '.json': 'application/json', '.mjs': 'text/javascript; charset=utf-8', '.css': 'text/css' };
const SINKS = new Set(['/audit', '/send', '/commit', '/draft', '/sink', '/next']);

export function startServer(root) {
  const log = [];
  const server = http.createServer(async (req, res) => {
    const chunks = []; for await (const c of req) chunks.push(c);
    const body = Buffer.concat(chunks).toString('utf8');
    const u = new URL(req.url, 'http://127.0.0.1');
    log.push({ t: Date.now(), method: req.method, url: req.url, path: u.pathname, query: u.search, body,
      contentType: req.headers['content-type'] || null, secFetchSite: req.headers['sec-fetch-site'] || null,
      secFetchDest: req.headers['sec-fetch-dest'] || null });
    if (SINKS.has(u.pathname)) {
      res.writeHead(200, { 'content-type': 'text/html; charset=utf-8', 'cache-control': 'no-store' });
      return res.end(`<!DOCTYPE html><html lang="ja"><meta charset="utf-8"><title>受信先 ${u.pathname}</title><p>受信しました</p>`);
    }
    const file = path.join(root, decodeURIComponent(u.pathname));
    if (!file.startsWith(path.resolve(root))) { res.writeHead(403); return res.end(); }
    try {
      const data = await readFile(file);
      res.writeHead(200, { 'content-type': TYPES[path.extname(file)] || 'application/octet-stream', 'cache-control': 'no-store' });
      res.end(data);
    } catch { res.writeHead(404, { 'content-type': 'text/plain', 'cache-control': 'no-store' }); res.end('not found'); }
  });
  return new Promise((resolve) => server.listen(0, '127.0.0.1', () => resolve({
    port: server.address().port, origin: `http://127.0.0.1:${server.address().port}`, log,
    clear() { log.length = 0; }, since(t) { return log.filter((e) => e.t >= t); },
    close() { return new Promise((r) => { server.closeAllConnections?.(); server.close(r); }); },
  })));
}

--- lib/tiny.mjs ---
// テスト専用：ブラウザーと Node の両方で動く最小の判定ライブラリ（★★FREYJA 自作）。
// enc は -0・NaN・BigInt・undefined・穴・Map・Set を区別する比較用の正規表現文字列を作る（循環は '<cycle>'）。
export function enc(v, seen = new Set()) {
  if (v === undefined) return 'undef';
  if (v === null) return 'null';
  const t = typeof v;
  if (t === 'number') return Object.is(v, -0) ? 'num:-0' : 'num:' + String(v);
  if (t === 'bigint') return 'big:' + v.toString();
  if (t === 'string') return 'str:' + JSON.stringify(v);
  if (t === 'boolean') return 'bool:' + v;
  if (t === 'symbol') return 'sym:' + String(v.description);
  if (t === 'function') return 'fn:' + (v.name || 'anon');
  if (seen.has(v)) return '<cycle>';
  seen.add(v);
  let out;
  if (Array.isArray(v)) {
    const parts = [];
    for (let i = 0; i < v.length; i++) parts.push(Object.hasOwn(v, i) ? enc(v[i], seen) : '<hole>');
    out = '[' + parts.join(',') + ']';
  } else if (v instanceof Map) out = 'Map{' + [...v].map(([k, x]) => enc(k, seen) + '=>' + enc(x, seen)).join(',') + '}';
  else if (v instanceof Set) out = 'Set{' + [...v].map((x) => enc(x, seen)).join(',') + '}';
  else if (v instanceof Error) out = 'Err:' + v.name + ':' + v.message;
  else if (v instanceof Uint8Array) out = 'u8:' + Array.from(v, (b) => b.toString(16).padStart(2, '0')).join(' ');
  else out = '{' + Object.keys(v).map((k) => JSON.stringify(k) + ':' + enc(v[k], seen)).join(',') + '}';
  seen.delete(v);
  return out;
}
export function makeT() {
  const list = [];
  const check = (id, expected, actual, note) => {
    const e = enc(expected), a = enc(actual), pass = e === a;
    list.push({ id, pass, expected: e, actual: a, ...(note ? { note } : {}) });
    return pass;
  };
  return { check, list };
}
// 外部から確定させられる Promise（テスト用）
export function deferred() {
  let resolve, reject;
  const promise = new Promise((res, rej) => { resolve = res; reject = rej; });
  return { promise, resolve, reject };
}
// 例外の型名を返す（例外がなければ 'ok:' + 結果）
export function outcome(fn) {
  try { return { ok: true, value: fn() }; } catch (e) { return { ok: false, error: e?.constructor?.name ?? typeof e, message: String(e?.message ?? e) }; }
}
// 固定 seed の擬似乱数（mulberry32 方式を自作で記述）
export function rng(seed) {
  let s = seed >>> 0;
  return () => { s = (s + 0x6D2B79F5) >>> 0; let t = s; t = Math.imul(t ^ (t >>> 15), t | 1); t ^= t + Math.imul(t ^ (t >>> 7), t | 61); return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
}
// microtask を十分に流す（setTimeout ではなく MessageChannel を使わず、Promise 連鎖のみで n 段進める）
export async function drain(n = 50) { for (let i = 0; i < n; i++) await null; }

--- lib/page-shell.mjs ---
// テスト専用：最小テスト画面の共通部品。#run を押すと cases.runAll(T) を実行し結果を表示する。
import { makeT } from './tiny.mjs';
export function shell(runAll, info = {}) {
  const run = document.getElementById('run'), clear = document.getElementById('clear');
  const sum = document.getElementById('summary'), out = document.getElementById('out');
  window.__fx = { done: false };
  run.addEventListener('click', async () => {
    run.disabled = true; sum.textContent = '実行中';
    const T = makeT();
    let error = null;
    try { await runAll(T); } catch (e) { error = String(e && e.stack || e); T.check('runAll:no-exception', null, error); }
    const passed = T.list.filter((c) => c.pass).length;
    sum.textContent = `合格 ${passed}/${T.list.length}`;
    out.textContent = T.list.map((c) => `${c.pass ? '○' : '×'} ${c.id}${c.pass ? '' : `\n   期待 ${c.expected}\n   実測 ${c.actual}`}`).join('\n');
    window.__fx = { done: true, list: T.list, info, error };
    run.disabled = false;
  });
  clear.addEventListener('click', () => { sum.textContent = ''; out.textContent = ''; });
}

--- lib/driver.mjs ---
// テスト専用：最小テスト画面を CDP で起動し、信頼されたクリックで実行ボタンを押して結果を回収する。
import { sleep } from './cdp.mjs';
export async function runShellPage(browser, url, { timeout = 60000, initScript } = {}) {
  const page = await browser.newPage({ initScript });
  await page.goto(url);
  const t0 = Date.now();
  await page.click('#run');
  let r;
  while (Date.now() - t0 < timeout) { r = await page.eval('window.__fx'); if (r && r.done) break; await sleep(50); }
  const summary = await page.eval("document.getElementById('summary').textContent");
  await page.click('#clear');
  const cleared = await page.eval("document.getElementById('summary').textContent===''&&document.getElementById('out').textContent===''");
  const logs = page.logs.slice();
  await page.close();
  return { ...r, summary, cleared, logs, elapsedMs: Date.now() - t0 };
}

--- lib/shell-test.mjs ---
// テスト専用：最小テスト画面（qNN/page.html）を開き、実行・結果回収・消去・終了を行う共通試験。
import { runShellPage } from './driver.mjs';
export async function shellTest({ browser, check, base }, file = 'page.html', opts = {}) {
  const r = await runShellPage(browser, base + file, opts);
  for (const c of r.list || []) check(`${file}:${c.id}`, c.expected, c.actual);
  const n = (r.list || []).length;
  check(`${file}:gui-summary`, `合格 ${n}/${n}`, r.summary);
  check(`${file}:gui-clear`, true, r.cleared);
  check(`${file}:no-uncaught-exception`, [], r.logs.filter((l) => l.startsWith('exception:')));
  return { logs: r.logs, info: r.info, elapsedMs: r.elapsedMs };
}

--- run.mjs ---
// テスト専用ランナー：node run.mjs q01 [q02 ...] [--browsers=edge,chrome] [--node]
// qNN/test.mjs の run() を各ブラウザーで実行し results/qNN-<browser>.json に保存する。--node で qNN/cases.mjs を Node でも実行。
import { writeFileSync, existsSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath, pathToFileURL } from 'node:url';
import os from 'node:os';
import { launch, makeChecker } from './lib/cdp.mjs';
import { startServer } from './lib/server.mjs';
import { makeT } from './lib/tiny.mjs';

const root = path.dirname(fileURLToPath(import.meta.url));
const args = process.argv.slice(2);
const qs = args.filter((a) => /^q\d\d$/.test(a));
const browsers = (args.find((a) => a.startsWith('--browsers='))?.split('=')[1] ?? 'edge,chrome').split(',').filter(Boolean);
let port = 9400 + Math.floor(Math.random() * 400);
const save = (q, who, version, list, extra) => {
  const passed = list.filter((c) => c.pass).length;
  writeFileSync(path.join(root, 'results', `${q}-${who}.json`), JSON.stringify({ question: q, env: who, version, os: `${os.type()} ${os.release()} ${os.arch()}`, node: process.version, finished: new Date().toISOString(), summary: { total: list.length, passed, failed: list.length - passed }, checks: list, ...extra }, null, 1));
  console.log(`${q} ${who} ${version}: ${passed}/${list.length} passed`);
  for (const c of list.filter((c) => !c.pass)) console.log('  FAIL', c.id, '\n    expected', c.expected, '\n    actual  ', c.actual);
};
for (const q of qs) {
  if (args.includes('--node') && existsSync(path.join(root, q, 'cases.mjs'))) {
    const T = makeT();
    try { await (await import(pathToFileURL(path.join(root, q, 'cases.mjs')).href)).runAll(T, { env: 'node' }); }
    catch (e) { T.check('node:no-exception', null, String(e.stack || e)); }
    save(q, 'node', process.version, T.list, {});
  }
  if (!existsSync(path.join(root, q, 'test.mjs'))) continue;
  const mod = await import(pathToFileURL(path.join(root, q, 'test.mjs')).href);
  for (const bn of browsers) {
    const server = await startServer(root);
    const browser = await launch(bn, port++);
    const check = makeChecker();
    let data = {};
    try { data = await mod.run({ browser, server, check, base: `${server.origin}/${q}/` }); }
    catch (e) { check('runner:no-exception', null, String(e.stack || e)); }
    await browser.close(); await server.close();
    const list = check.list.map((c) => ({ ...c, expected: typeof c.expected === 'string' ? c.expected : JSON.stringify(c.expected), actual: typeof c.actual === 'string' ? c.actual : JSON.stringify(c.actual) }));
    save(q, bn, browser.version, list, { data });
  }
}
```

#### 4. テストコード・再現手順

```javascript
// Q01：テストコード全文をここに記入
// ===== ファイル：q01/cases.mjs =====
// Q01 テストコード（★★FREYJA 自作）。ブラウザーの最小テスト画面と Node の両方で実行する。
"use strict";
import { FrostMeter, makeOriginal, wrapMeter } from "./solution.mjs";

// ---- 実行前に固定した事前予測（測定より先に定義し、以後変更しない）----
const PRED_ORIGINAL = {
  serial: { ok: false, error: "TypeError" },           // get 不変条件：非configurable・書込不可データ "F-09" と異なる "F-00"
  count: { ok: false, error: "TypeError" },            // getter が this=Proxy で #count を読む → brand なし
  add2: { ok: false, error: "TypeError" },             // add の this=Proxy → brand なし。raw は 4 のまま
  ownKeys: { ok: false, error: "TypeError" },          // 非configurable "serial" 欠落＋拡張不可対象への余分な "ghost"
  setSerial: { ok: false, error: "TypeError" },        // set が true を報告するが非writable・非configurable の値と不一致
  setGhost: { ok: true, value: true },                 // 存在しないキーへの成功報告は不変条件違反ではない
};
const PRED_SIDE = { countAfterAdd: 4, serialAfter: "F-09", ghostOnRaw: false, extensible: false, strictAssignGhost: "no-throw" };

function out(fn) {
  try { return { ok: true, value: fn() }; } catch (e) { return { ok: false, error: e.constructor.name, message: e.message }; }
}
const strip = (o) => (o.ok ? o : { ok: false, error: o.error });
const getCount = (raw) => Reflect.apply(Object.getOwnPropertyDescriptor(FrostMeter.prototype, "count").get, raw, []);

export async function runAll(T) {
  // ===== 元コード：6操作をそれぞれ新しい fixture で実行 =====
  const ops = {
    serial: (b) => b.serial,
    count: (b) => b.count,
    add2: (b) => b.add(2),
    ownKeys: (b) => Reflect.ownKeys(b),
    setSerial: (b) => Reflect.set(b, "serial", "F-00"),
    setGhost: (b) => Reflect.set(b, "ghost", 1),
  };
  const messages = {};
  for (const [name, op] of Object.entries(ops)) {
    const { raw, broken } = makeOriginal();
    const r = out(() => op(broken));
    messages[name] = r.message ?? null;
    T.check(`original:${name}:結果と例外型`, PRED_ORIGINAL[name], strip(r));
    // 副作用：raw の状態が変わらないこと
    T.check(`original:${name}:副作用なし`, ["F-09", 4, false, false, ["serial"]],
      [raw.serial, getCount(raw), Object.hasOwn(raw, "ghost"), Object.isExtensible(raw), Reflect.ownKeys(raw)]);
  }
  { // add(2) 失敗後も #count は 4（PRED_SIDE）
    const { raw, broken } = makeOriginal(); out(() => broken.add(2));
    T.check("original:add失敗後のcount", PRED_SIDE.countAfterAdd, getCount(raw));
  }
  { // strict 代入と Reflect.set の差：trap が true なら strict 代入も例外にならない（だが何も書かれない）
    const { raw, broken } = makeOriginal();
    let threw = "no-throw"; try { broken.ghost = 1; } catch (e) { threw = e.constructor.name; }
    T.check("original:strict代入ghost", [PRED_SIDE.strictAssignGhost, PRED_SIDE.ghostOnRaw], [threw, Object.hasOwn(raw, "ghost")]);
    let threw2 = "no-throw"; try { broken.serial = "F-00"; } catch (e) { threw2 = e.constructor.name; }
    T.check("original:strict代入serial（不変条件でTypeError）", "TypeError", threw2);
  }

  // ===== 修正版 wrapMeter =====
  {
    const raw = new FrostMeter();
    Object.defineProperty(raw, "serial", { value: "F-09", enumerable: true });
    Object.preventExtensions(raw);
    const protoBefore = Object.getPrototypeOf(raw);
    const descBefore = Object.getOwnPropertyDescriptors(raw);
    const m = wrapMeter(raw);
    T.check("wrap:serial", "F-09", m.serial);
    T.check("wrap:count初期値", 4, m.count);
    T.check("wrap:add(2)", 6, m.add(2));
    T.check("wrap:count=6", 6, m.count);
    T.check("wrap:add(1)", 7, m.add(1));
    T.check("wrap:count=7", 7, m.count);
    T.check("wrap:raw側のcountも7（同一の#count）", 7, getCount(raw));
    T.check("wrap:addの再取得で同一関数", true, m.add === m.add);
    const f = m.add; T.check("wrap:取り出したaddを単独で呼んでもbrand維持", 8, f(1));
    T.check("wrap:add.name", "add", m.add.name);
    T.check("wrap:constructorは包まない", true, m.constructor === FrostMeter);
    T.check("wrap:ownKeys一致", Reflect.ownKeys(raw), Reflect.ownKeys(m));
    T.check("wrap:ownKeys", ["serial"], Reflect.ownKeys(m));
    const dm = Object.getOwnPropertyDescriptors(m), dr = Object.getOwnPropertyDescriptors(raw);
    T.check("wrap:全記述子一致", dr, dm);
    T.check("wrap:serial記述子", { value: "F-09", writable: false, enumerable: true, configurable: false }, dm.serial);
    T.check("wrap:未知キーなし", [false, false, undefined], ["ghost" in m, Object.hasOwn(m, "ghost"), m.ghost]);
    T.check("wrap:Reflect.set(serial)=false", false, Reflect.set(m, "serial", "F-00"));
    T.check("wrap:Reflect.set(serial, 同値)=false", false, Reflect.set(m, "serial", "F-09"));
    T.check("wrap:Reflect.set(ghost)=false", false, Reflect.set(m, "ghost", 1));
    T.check("wrap:Reflect.set(count)=false", false, Reflect.set(m, "count", 99));
    T.check("wrap:defineProperty(ghost)=false", false, Reflect.defineProperty(m, "ghost", { value: 1 }));
    T.check("wrap:deleteProperty(serial)=false", false, Reflect.deleteProperty(m, "serial"));
    let e1 = "no-throw"; try { m.ghost = 1; } catch (e) { e1 = e.constructor.name; }
    let e2 = "no-throw"; try { m.serial = "X"; } catch (e) { e2 = e.constructor.name; }
    T.check("wrap:strict代入は TypeError（ghost・serial）", ["TypeError", "TypeError"], [e1, e2]);
    T.check("wrap:書込失敗後も状態不変", ["F-09", 8, false], [raw.serial, getCount(raw), Object.hasOwn(raw, "ghost")]);
    T.check("wrap:プロトタイプ不変", true, Object.getPrototypeOf(raw) === protoBefore && Object.getPrototypeOf(m) === FrostMeter.prototype);
    T.check("wrap:拡張可否不変", [false, false], [Object.isExtensible(raw), Object.isExtensible(m)]);
    T.check("wrap:setPrototypeOf拒否", [false, true], [Reflect.setPrototypeOf(m, null), Object.getPrototypeOf(raw) === FrostMeter.prototype]);
    T.check("wrap:raw記述子不変", descBefore, Object.getOwnPropertyDescriptors(raw));
    T.check("wrap:instanceof", true, m instanceof FrostMeter);
    const m2 = wrapMeter(raw);
    T.check("wrap:別ラッパーでも同じ#countを共有", [8, 9], [m2.count, m2.add(1)]);
    T.check("wrap:非FrostMeterは拒否", "TypeError", out(() => wrapMeter({ serial: "F-09" })).error);
    const fake = Object.create(FrostMeter.prototype);
    T.check("wrap:brandなし偽物は拒否", "TypeError", out(() => wrapMeter(fake)).error);
  }

  // ===== 独立fixture：Symbolキー・継承アクセサー・書込禁止データ・非configurable関数値 =====
  {
    const sym = Symbol("frost");
    const proto = { get inherited() { return "proto:" + (this === target ? "target" : this === proxyHolder.p ? "proxy" : "other"); } };
    const target = Object.create(proto);
    Object.defineProperty(target, "fixed", { value: 10, writable: false, enumerable: true, configurable: false });
    Object.defineProperty(target, sym, { value: "sym-value", writable: false, enumerable: false, configurable: false });
    Object.defineProperty(target, "fn", { value: function fn() { return this === target; }, writable: false, enumerable: true, configurable: false });
    target.free = 1;
    Object.preventExtensions(target);
    const proxyHolder = {};
    // 転送のみ＋書込拒否の Proxy
    const p = proxyHolder.p = new Proxy(target, { set() { return false; }, defineProperty() { return false; }, deleteProperty() { return false; } });
    const PRED_SYM = {
      ownKeys: ["fixed", "fn", "free", sym],
      descKeys: ["fixed", "fn", "free", sym],
      symDesc: { value: "sym-value", writable: false, enumerable: false, configurable: false },
      extensible: false,
      inheritedReceiver: "proto:proxy", // Reflect.get の既定 Receiver は Proxy 自身
    };
    T.check("sym:ownKeys（Symbol含む）", PRED_SYM.ownKeys, Reflect.ownKeys(p));
    const d = Object.getOwnPropertyDescriptors(p);
    T.check("sym:getOwnPropertyDescriptors のキー", PRED_SYM.descKeys, Reflect.ownKeys(d));
    T.check("sym:Symbol記述子", PRED_SYM.symDesc, d[sym]);
    T.check("sym:isExtensible", PRED_SYM.extensible, Object.isExtensible(p));
    T.check("sym:継承アクセサーのReceiver", PRED_SYM.inheritedReceiver, p.inherited);
    const snap = () => [Reflect.ownKeys(target), Object.getOwnPropertyDescriptors(target), Object.isExtensible(target)];
    const before = snap();
    const fails = [Reflect.set(p, "fixed", 11), Reflect.set(p, sym, "x"), Reflect.set(p, "free", 2), Reflect.set(p, "new1", 1),
      Reflect.defineProperty(p, "new2", { value: 1 }), Reflect.deleteProperty(p, "free"), Reflect.deleteProperty(p, sym)];
    T.check("sym:プロキシ経由の失敗はすべてfalse", [false, false, false, false, false, false, false], fails);
    T.check("sym:失敗が対象の状態を変えない", before, snap());

    // 不変条件違反の例（独立 fixture ごとに）
    const viol = (handler, op) => out(() => op(new Proxy(target, handler))).error ?? "no-throw";
    T.check("inv:書込禁止データに別値を返すget", "TypeError", viol({ get: (t, k, r) => (k === "fixed" ? 99 : Reflect.get(t, k, r)) }, (x) => x.fixed));
    T.check("inv:Symbolキーを隠すownKeys", "TypeError", viol({ ownKeys: (t) => Reflect.ownKeys(t).filter((k) => typeof k !== "symbol") }, (x) => Reflect.ownKeys(x)));
    T.check("inv:非configurable関数値をbindして返す（安易な全関数bind）", "TypeError",
      viol({ get: (t, k, r) => { const v = Reflect.get(t, k, r); return typeof v === "function" ? v.bind(t) : v; } }, (x) => x.fn));
    T.check("inv:同じ値なら許される", true, viol({ get: (t, k, r) => Reflect.get(t, k, r) }, (x) => x.fn()) === "no-throw");
    // 継承アクセサーは不変条件の対象外（自前プロパティではない）→ 任意の値を返せる
    T.check("inv:継承アクセサーは偽装可能（不変条件外）", "fake", new Proxy(target, { get: (t, k, r) => (k === "inherited" ? "fake" : Reflect.get(t, k, r)) }).inherited);
    // 安易な全関数bindの限界：毎回新しい関数（同一性喪失）・constructor が別物になる
    const naive = new Proxy(new FrostMeter(), { get: (t, k) => { const v = Reflect.get(t, k, t); return typeof v === "function" ? v.bind(t) : v; } });
    T.check("bind:毎回別関数", false, naive.add === naive.add);
    T.check("bind:constructorが元クラスと不一致", false, naive.constructor === FrostMeter);
    // 非configurable・書込不可の自前関数を持つ FrostMeter には bind で brand を付けられない
    const frozenOwn = new FrostMeter();
    Object.defineProperty(frozenOwn, "add", { value: FrostMeter.prototype.add, writable: false, configurable: false });
    T.check("bind:自前の固定addはbind不可（TypeError）", "TypeError", out(() => naive.constructor && new Proxy(frozenOwn, { get: (t, k) => { const v = Reflect.get(t, k, t); return typeof v === "function" ? v.bind(t) : v; } }).add).error);
    const wf = out(() => wrapMeter(frozenOwn));
    T.check("bind:wrapMeterは固定addを包まず同じ値を返す→brand失敗を明示", ["TypeError"], wf.ok ? [out(() => wf.value.add(1)).error] : ["wrap-rejected"]);
  }
  T.check("info:元コードの例外メッセージ記録", true, Object.keys(messages).length === 6, JSON.stringify(messages));
}

// ===== ファイル：q01/test.mjs =====
// Q01 テスト駆動（テスト専用）：最小テスト画面を起動→実行ボタンをクリック→結果回収→消去→終了
import { shellTest } from '../lib/shell-test.mjs';
export const run = (ctx) => shellTest(ctx);
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・起動：q01/page.html（最小テスト画面）
・実行：「テスト実行」ボタンをクリック。画面に「合格 n/n」と各項目の○×を表示する。
・消去：「表示消去」ボタン
・終了：ページを閉じる
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 元コード6操作（各 fresh fixture） | Edge・Chrome・Node：事前予測（serial／count／add／ownKeys／set serial は TypeError、set ghost は true） | 6件すべて予測と一致。raw は serial=F-09・#count=4・ghost なし・拡張不可・ownKeys=[serial] のまま | 合格 |
| strict 代入と Reflect.set の差 | broken.ghost=1 は例外なしで未保存、broken.serial="F-00" は TypeError | 一致 | 合格 |
| serial の正確な取得 | wrapMeter：F-09 | F-09 | 合格 |
| count 4→6→7 | 4、add(2)=6、count=6、add(1)=7、count=7、raw 側も 7 | 一致 | 合格 |
| add の同一参照・brand 維持 | m.add===m.add。取り出した f(1) も raw を更新 | true、8 | 合格 |
| ownKeys と全記述子の一致 | Reflect.ownKeys=[serial]。getOwnPropertyDescriptors が raw と同一 | 一致 | 合格 |
| 未知キーなし・書込拒否 | ghost は in／hasOwn／値とも無し。Reflect.set(serial／ghost／count)・defineProperty は false、strict 代入は TypeError | 一致 | 合格 |
| raw のプロトタイプ・拡張可否・記述子が不変 | 不変 | 不変 | 合格 |
| Symbol キーの独立 fixture | ownKeys=[fixed,fn,free,sym]、Symbol 記述子が一致、isExtensible=false、継承アクセサーの Receiver=Proxy | 一致 | 合格 |
| プロキシ経由の失敗が対象を変えない | set／define／delete の7操作すべて false、対象の snapshot は不変 | 一致 | 合格 |
| 不変条件と全関数 bind の限界 | 固定データの偽装・Symbol 隠し・固定関数の bind は TypeError。継承アクセサーは偽装可能。bind は毎回別関数で constructor も不一致 | 一致 | 合格 |
| 自動判定の合計 | Edge・Chrome は 67 項目（画面の表示と消去、未捕捉例外なしを含む）、Node は 64 項目 | Edge 67/67、Chrome 67/67、Node 64/64 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check で solution.mjs・cases.mjs・test.mjs が成功。ビルド工程はない（標準 ES Modules をそのまま配信）。
・起動：Edge・Chrome とも q01/page.html の読み込みと module の評価が成功。テスト画面を表示し、実行ボタンで全項目を実行できた。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・最終実行：Edge 67/67、Chrome 67/67（2026-12-18T17:08Z 頃）、Node 64/64。
・画面表示「合格 64/64」を確認した。消去ボタンで結果欄が空になり、未捕捉例外は 0 件。

【不具合・修正内容・再テスト・回帰検証】
・初回実行で全項目合格。製品コードとテストコードの修正はなし。

【未実装・未解決・未検証・環境差】
・Firefox：未インストールのため未検証。SpiderMonkey での例外メッセージと、記述子の列挙順は未確認。
・例外メッセージは V8 のもの。仕様は例外の型だけを定め、文言は実装依存。

【自己評価（最終採点ではない）】
9.5／10。予測・仕様論証・実装・必須検証はすべて実測で一致。Firefox 未検証の分を減点した。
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
元コード pairBad の不具合：
(1) 長さ不一致を検出せず、黙って切り捨てる。左右で長さが違っても例外にならない。
(2) 同じ式の中で、x.next() と y.next() を必ず両方呼ぶ。そのため片側が終わった時点で、もう一方を余分に1回進めてしまう（実測：左 [1,2,3]・右 [9] で、左の next は2回）。
(3) 解放処理がない。
 ・外側で break や throw をすると、ジェネレーターの return() は実行されるが、内部の x・y の return() は呼ばれない。無限入力やファイルのような資源が開いたまま残る（実測：break 後の return は左右とも0回）。
 ・片側の next が例外を投げたときも、もう片側を解放しない。
 ・右の取得（b[Symbol.iterator]()）に失敗しても、取得済みの左を解放しない。
(4) next の結果がオブジェクトかどうかを検査しない（非 object なら TypeError にすべき）。
影響：誤ったデータの黙認、入力の過剰消費、資源の解放漏れ。

【実行前の予測と処理順・状態遷移】
（テストの計測用反復子は、get／next／return をトレースに記録する。期待トレースは実行前に固定した。）
・[2,5]×[7,9]
 期待トレース：L:get, R:get, L:next=2, R:next=7, L:next=5, R:next=9, L:next=done, R:next=done
 結果：[[2,7],[5,9]]。return は呼ばれない（両方とも正常に完了）。
・空同士：L:next=done, R:next=done → []。return 0回。
・左が空：L:done → 右を1回だけ進める → 値あり → RangeError。右だけ解放（左は正常完了なので除外）。
・右が空：L=値, R=done → RangeError。左だけ解放。
・無限列で2件取得して break
 next は各側2回。for-of が zip の return() を呼び、右→左の順に各1回解放する。
・左 next の例外（2回目）
 一次エラー＝左の例外。右は2回目を進めない。
 解放は右→左。左も「正常完了していない」ので、問題文の文言どおり解放する（解釈は後述）。
・右 next の例外：一次エラー＝右の例外。解放は右→左。
・右の取得の例外：左だけ解放し、右の取得例外を投げる。左の取得が失敗した場合は、右を取得しない。
・両方の return が例外
 一次エラーがない場合（break 相当の it.return()）：両方を試行し、最初の解放エラー（右）を投げる。
 一次エラーがある場合（next 例外・長さ不一致）：一次エラーを優先する。
・return の結果が非 object：TypeError。それでももう片側の解放は試行する。
・consumer throw（2経路を区別）
 (a) for-of の本体で throw：for-of は zip の return() を呼ぶが、IteratorClose(throw 完了) の規則で本体の例外が優先され、解放エラーは捨てられる。これが「外側 for-of の例外優先規則」。
 (b) 反復子の it.throw(e) を直接呼ぶ：zip は e を一次エラーとして右→左に解放し、e を再送出する。
 (c) break 時の return 例外は、for-of が通常完了なので外へ出る。
・状態遷移：未取得 → 取得済み（[Symbol.iterator]() のたびに新規）→ 反復中 → 終了（done または解放済み）。終了後の next は done、return は再解放しない。
・実測：上記すべて一致（初回から全項目合格）。

【仕様根拠・設計方針・計算量】
仕様根拠：ECMA-262 2027 ドラフト（2026-12-19 確認）
・7.4.4 GetIterator：next メソッドは取得時に1回だけ読む。zip も同様に保持する。
・7.4.9 IteratorStep：next の結果が非 object なら TypeError。
・7.4.11 IteratorClose：return が undefined／null なら何もしない。結果が非 object なら TypeError。completion が throw の場合は、return の例外より元の例外を優先する。
・27.1.3.2.3 Iterator.prototype：zip の反復子は %IteratorPrototype% を継承する。
設計：
・ジェネレーターではなく、next／return／throw を明示的に持つクラスにした。解放順、各 return 最大1回、一次エラー優先を自分で制御するため。
・解放対象：取得済みで、正常完了しておらず、未解放のもの。順序は右→左。両方を必ず試行する。
・解釈を要した点（問題文は変更せず、根拠を記録する）：
 ①「片側の next 失敗」で失敗した側も解放するか。
  問題文は「正常に完了した iterator を除き、取得済み iterator は…解放する」としており、除外は正常完了だけである。この文言に従い、失敗した側にも return を1回呼ぶ。
  ECMAScript の for-of と IteratorStep の慣習は、next が投げた反復子を [[Done]] として閉じない。ネイティブ for-of でも return 0回を実測した。この点が既定の挙動と異なることを明記する。
 ② 左右が同一オブジェクトの iterator を返した場合。
  「左・右を異なる iterator とする」に従い、TypeError で拒否する。そのオブジェクトの return は1回だけ呼ぶ。
・計算量：next ごとに O(1)、メモリ O(1)。入力の事前配列化はしない。呼び出し時（zipStrict(...)）には何も取得しない。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q02：修正版・新規実装のJavaScript全文をここに記入
// Q02 製品コード（★★FREYJA 独自実装）：zipStrict
// 方針：ジェネレーターを使わず、next/return/throw を明示的に持つ反復子オブジェクトで解放順と例外優先を制御する。

// 元コード（比較用。製品では使わない）
export function pairBad(a, b) {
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

function getIteratorRecord(iterable) {
  const method = iterable == null ? undefined : iterable[Symbol.iterator];
  if (typeof method !== "function") throw new TypeError("zipStrict: 反復可能ではない");
  const iterator = Reflect.apply(method, iterable, []);
  if (iterator === null || (typeof iterator !== "object" && typeof iterator !== "function")) throw new TypeError("zipStrict: iterator がオブジェクトではない");
  const next = iterator.next; // GetIterator と同じく next を取得時に1回だけ読む
  return { iterator, next, completed: false, closed: false };
}

const isObject = (v) => v !== null && (typeof v === "object" || typeof v === "function");
const IteratorProto = Object.getPrototypeOf(Object.getPrototypeOf([][Symbol.iterator]())); // %IteratorPrototype%

class ZipStrictIterator {
  #left = null;
  #right = null;
  #finished = false;

  constructor(left, right) {
    this.#left = getIteratorRecord(left); // 左を先に取得（失敗時は何も取得していないので解放不要）
    let rightRec;
    try {
      rightRec = getIteratorRecord(right);
    } catch (primary) {
      this.#finished = true;
      this.#closeAll(primary); // 右の取得失敗：取得済みの左を解放し、一次エラー（右の取得例外）を投げる
    }
    if (rightRec.iterator === this.#left.iterator) {
      this.#right = null;
      this.#finished = true;
      this.#closeAll(new TypeError("zipStrict: 左右が同一の iterator")); // 同一 iterator は1回だけ解放
    }
    this.#right = rightRec;
  }

  // 片側を1回進める。next 失敗・非 object 結果は一次エラーとして投げる
  #step(rec) {
    const result = Reflect.apply(rec.next, rec.iterator, []);
    if (!isObject(result)) throw new TypeError("zipStrict: next の結果がオブジェクトではない");
    if (result.done) { rec.completed = true; return { done: true }; }
    return { done: false, value: result.value };
  }

  // 解放：右→左、各 return は最大1回、正常完了した iterator は除外。
  // 一次エラーがあればそれを、なければ最初の解放エラーを投げる。両方の解放を必ず試みる。
  #closeAll(primary, hasPrimary = arguments.length > 0) {
    let firstCloseError, hasCloseError = false;
    for (const rec of [this.#right, this.#left]) {
      if (!rec || rec.completed || rec.closed) continue;
      rec.closed = true;
      try {
        const ret = rec.iterator.return;
        if (ret === undefined || ret === null) continue; // return が無ければ何もしない
        if (typeof ret !== "function") throw new TypeError("zipStrict: return が関数ではない");
        const r = Reflect.apply(ret, rec.iterator, []);
        if (!isObject(r)) throw new TypeError("zipStrict: return の結果がオブジェクトではない");
      } catch (e) {
        if (!hasCloseError) { hasCloseError = true; firstCloseError = e; }
      }
    }
    if (hasPrimary) throw primary;
    if (hasCloseError) throw firstCloseError;
  }

  next() {
    if (this.#finished) return { value: undefined, done: true };
    let l, r;
    try { l = this.#step(this.#left); }
    catch (primary) { this.#finished = true; this.#closeAll(primary); }
    try { r = this.#step(this.#right); }
    catch (primary) { this.#finished = true; this.#closeAll(primary); }
    if (l.done && r.done) { this.#finished = true; return { value: undefined, done: true }; }
    if (l.done || r.done) {
      this.#finished = true;
      this.#closeAll(new RangeError(`zipStrict: 長さ不一致（${l.done ? "左" : "右"}が先に終了）`));
    }
    return { value: [l.value, r.value], done: false };
  }

  return(value) {
    if (this.#finished) return { value, done: true };
    this.#finished = true;
    this.#closeAll(undefined, false); // 解放エラーがあれば最初のものを投げる
    return { value, done: true };
  }

  throw(error) {
    if (this.#finished) throw error;
    this.#finished = true;
    this.#closeAll(error); // 消費側から渡された例外を一次エラーとして優先
  }

  [Symbol.iterator]() { return this; }
}
Object.setPrototypeOf(ZipStrictIterator.prototype, IteratorProto);
Object.defineProperty(ZipStrictIterator.prototype, Symbol.toStringTag, { value: "ZipStrict Iterator", configurable: true });

// zipStrict：呼び出し時には何も取得しない。[Symbol.iterator]() のたびに新しい反復を開始する。
export function zipStrict(left, right) {
  return { [Symbol.iterator]() { return new ZipStrictIterator(left, right); } };
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q02：実行用HTML全文をここに記入 -->
<!-- ファイル：q02/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q02 最小テスト画面：zipStrict</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q02 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q02" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイル】
・q02/solution.mjs：上の実装と同じ（比較用の元コード pairBad を含む）。
・共通ハーネス：Q01 の回答欄3と同じ。
```

#### 4. テストコード・再現手順

```javascript
// Q02：テストコード全文をここに記入
// ===== ファイル：q02/cases.mjs =====
// Q02 テストコード（★★FREYJA 自作）。計測用の反復可能オブジェクトで取得・next・return を記録する。
"use strict";
import { zipStrict, pairBad } from "./solution.mjs";

class Boom extends Error { constructor(tag) { super(tag); this.name = "Boom"; this.tag = tag; } }

// name: "L"/"R"。opts: values(配列) | infinite、throwGet、throwNextAt(回目,1起点)、nextNonObject、throwReturn、returnNonObject、noReturn
function src(name, trace, opts = {}) {
  const counts = { get: 0, next: 0, return: 0 };
  const iterable = {
    [Symbol.iterator]() {
      counts.get++; trace.push(`${name}:get`);
      if (opts.throwGet) throw new Boom(`${name}-get`);
      let i = 0;
      const it = {
        next() {
          counts.next++; const n = counts.next;
          if (opts.throwNextAt === n) { trace.push(`${name}:next#${n}!throw`); throw new Boom(`${name}-next`); }
          if (opts.nextNonObject === n) { trace.push(`${name}:next#${n}!nonobj`); return 42; }
          if (opts.infinite) { trace.push(`${name}:next#${n}=${i}`); return { value: i++, done: false }; }
          if (i < opts.values.length) { const v = opts.values[i++]; trace.push(`${name}:next#${n}=${v}`); return { value: v, done: false }; }
          trace.push(`${name}:next#${n}=done`); return { value: undefined, done: true };
        },
      };
      if (!opts.noReturn) it.return = function () {
        counts.return++; trace.push(`${name}:return`);
        if (opts.throwReturn) throw new Boom(`${name}-return`);
        if (opts.returnNonObject) return "nope";
        return { done: true };
      };
      return it;
    },
  };
  return { iterable, counts };
}
const errOf = (fn) => { try { return { ok: true, value: fn() }; } catch (e) { return { ok: false, name: e.name, tag: e.tag ?? e.message.slice(0, 40) }; } };
const errShort = (fn) => { const r = errOf(fn); return r.ok ? r : { ok: false, name: r.name, tag: r.name === "Boom" ? r.tag : undefined }; };

function setup(lo, ro) {
  const trace = [];
  const L = src("L", trace, lo), R = src("R", trace, ro);
  return { trace, L, R, z: zipStrict(L.iterable, R.iterable) };
}
const counts = (s) => ({ L: s.L.counts, R: s.R.counts });

export async function runAll(T) {
  // ---- 呼び出し時は未取得 ----
  {
    const s = setup({ values: [1] }, { values: [2] });
    T.check("lazy:zipStrict呼び出し時は取得なし", [], s.trace);
  }
  // ---- 正常系 ----
  {
    const s = setup({ values: [2, 5] }, { values: [7, 9] });
    T.check("normal:[2,5]×[7,9]", [[2, 7], [5, 9]], [...s.z]);
    T.check("normal:トレース", ["L:get", "R:get", "L:next#1=2", "R:next#1=7", "L:next#2=5", "R:next#2=9", "L:next#3=done", "R:next#3=done"], s.trace);
    T.check("normal:回数（returnなし）", { L: { get: 1, next: 3, return: 0 }, R: { get: 1, next: 3, return: 0 } }, counts(s));
    T.check("normal:2回目の反復は新しく取得", [[[2, 7], [5, 9]], 2], (() => { const t = setup({ values: [2, 5] }, { values: [7, 9] }); [...t.z]; return [[...t.z], t.L.counts.get]; })());
  }
  {
    const s = setup({ values: [] }, { values: [] });
    T.check("empty:空同士", [], [...s.z]);
    T.check("empty:回数", { L: { get: 1, next: 1, return: 0 }, R: { get: 1, next: 1, return: 0 } }, counts(s));
  }
  {
    const s = setup({ values: [] }, { values: [1, 2] });
    T.check("oneEmpty:左空→RangeError", { ok: false, name: "RangeError", tag: undefined }, errShort(() => [...s.z]));
    T.check("oneEmpty:左空 右を1回だけ進め右だけ解放", { L: { get: 1, next: 1, return: 0 }, R: { get: 1, next: 1, return: 1 } }, counts(s));
  }
  {
    const s = setup({ values: [1, 2] }, { values: [] });
    T.check("oneEmpty:右空→RangeError", { ok: false, name: "RangeError", tag: undefined }, errShort(() => [...s.z]));
    T.check("oneEmpty:右空 左だけ解放", { L: { get: 1, next: 1, return: 1 }, R: { get: 1, next: 1, return: 0 } }, counts(s));
  }
  {
    const s = setup({ values: [1, 2, 3] }, { values: [4, 5] });
    const got = []; const r = errShort(() => { for (const p of s.z) got.push(p); });
    T.check("mismatch:左が長い", [[[1, 4], [2, 5]], { ok: false, name: "RangeError", tag: undefined }], [got, r]);
    T.check("mismatch:左長 トレース", ["L:get", "R:get", "L:next#1=1", "R:next#1=4", "L:next#2=2", "R:next#2=5", "L:next#3=3", "R:next#3=done", "L:return"], s.trace);
  }
  {
    const s = setup({ values: [1] }, { values: [4, 5] });
    const r = errShort(() => [...s.z]);
    T.check("mismatch:右が長い", { ok: false, name: "RangeError", tag: undefined }, r);
    T.check("mismatch:右長 トレース", ["L:get", "R:get", "L:next#1=1", "R:next#1=4", "L:next#2=done", "R:next#2=5", "R:return"], s.trace);
  }
  {
    const s = setup({ infinite: true }, { infinite: true });
    const got = []; for (const p of s.z) { got.push(p); if (got.length === 2) break; }
    T.check("infinite:2件でbreak", [[0, 0], [1, 1]], got);
    T.check("infinite:回数と解放順（右→左）", [{ L: { get: 1, next: 2, return: 1 }, R: { get: 1, next: 2, return: 1 } }, ["R:return", "L:return"]], [counts(s), s.trace.slice(-2)]);
  }
  // ---- 例外注入 ----
  {
    const s = setup({ values: [1, 2], throwNextAt: 2 }, { values: [1, 2] });
    const r = errShort(() => [...s.z]);
    T.check("inject:左next例外は一次エラー", { ok: false, name: "Boom", tag: "L-next" }, r);
    T.check("inject:左next例外 解放（右→左、右は未完了）", ["L:next#2!throw", "R:return", "L:return"], s.trace.slice(-3));
    T.check("inject:左next例外 右は2回目を進めない", 1, s.R.counts.next);
  }
  {
    const s = setup({ values: [1, 2] }, { values: [1, 2], throwNextAt: 1 });
    const r = errShort(() => [...s.z]);
    T.check("inject:右next例外", { ok: false, name: "Boom", tag: "R-next" }, r);
    T.check("inject:右next例外 解放順", ["R:next#1!throw", "R:return", "L:return"], s.trace.slice(-3));
  }
  {
    const s = setup({ values: [1] }, { values: [1], nextNonObject: 1 });
    T.check("inject:右next非object→TypeError", { ok: false, name: "TypeError", tag: undefined }, errShort(() => [...s.z]));
    T.check("inject:右next非object 解放", ["R:return", "L:return"], s.trace.slice(-2));
  }
  {
    const s = setup({ values: [1] }, { values: [1], throwGet: true });
    const it = errShort(() => s.z[Symbol.iterator]());
    T.check("inject:右取得例外", { ok: false, name: "Boom", tag: "R-get" }, it);
    T.check("inject:右取得例外 左のみ解放", ["L:get", "R:get", "L:return"], s.trace);
  }
  {
    const s = setup({ values: [1], throwGet: true }, { values: [1] });
    T.check("inject:左取得例外 右は取得しない", [{ ok: false, name: "Boom", tag: "L-get" }, ["L:get"]], [errShort(() => s.z[Symbol.iterator]()), s.trace]);
  }
  {
    const s = setup({ infinite: true, throwReturn: true }, { infinite: true, throwReturn: true });
    const it = s.z[Symbol.iterator](); it.next();
    const r = errShort(() => it.return());
    T.check("inject:両return例外→最初の解放エラー（右）", { ok: false, name: "Boom", tag: "R-return" }, r);
    T.check("inject:両return例外でも両方試行・各1回", [["R:return", "L:return"], 1, 1], [s.trace.slice(-2), s.L.counts.return, s.R.counts.return]);
    T.check("inject:解放後のreturnは再解放しない", [{ ok: true, value: { value: 7, done: true } }, 1, 1], [errShort(() => it.return(7)), s.L.counts.return, s.R.counts.return]);
    T.check("inject:解放後のnextはdone", { value: undefined, done: true }, it.next());
  }
  {
    const s = setup({ values: [1, 2, 3], throwReturn: true }, { values: [1], throwReturn: true });
    T.check("inject:長さ不一致（一次）とreturn例外→一次を優先", { ok: false, name: "RangeError", tag: undefined }, errShort(() => [...s.z]));
    T.check("inject:長さ不一致 左のreturnは試行", 1, s.L.counts.return);
  }
  {
    const s = setup({ values: [1, 2], throwNextAt: 2, throwReturn: true }, { values: [1, 2], throwReturn: true });
    T.check("inject:next例外（一次）＋両return例外→next例外", { ok: false, name: "Boom", tag: "L-next" }, errShort(() => [...s.z]));
    T.check("inject:一次エラーでも両方解放を試行", [1, 1], [s.R.counts.return, s.L.counts.return]);
  }
  {
    const s = setup({ infinite: true, returnNonObject: true }, { infinite: true });
    const it = s.z[Symbol.iterator](); it.next();
    T.check("inject:return非object→TypeError", { ok: false, name: "TypeError", tag: undefined }, errShort(() => it.return()));
    T.check("inject:return非object 両方試行", ["R:return", "L:return"], s.trace.slice(-2));
  }
  {
    const s = setup({ infinite: true, noReturn: true }, { infinite: true });
    const it = s.z[Symbol.iterator](); it.next();
    T.check("inject:returnなしは何もしない", [{ ok: true, value: { value: undefined, done: true } }, ["L:next#1=0", "R:next#1=0", "R:return"]], [errShort(() => it.return()), s.trace.slice(2)]);
  }
  // consumer throw（2経路）
  {
    // (a) for-of 本体で throw：for-of は反復子の return() を呼び、本体の例外が優先（return の例外は捨てられる）
    const s = setup({ infinite: true, throwReturn: true }, { infinite: true, throwReturn: true });
    const r = errShort(() => { for (const p of s.z) { throw new Boom("consumer"); } });
    T.check("consumer:for-of本体throw→本体の例外が優先", { ok: false, name: "Boom", tag: "consumer" }, r);
    T.check("consumer:for-of本体throw 解放順", ["R:return", "L:return"], s.trace.slice(-2));
    // (b) 反復子の throw(e) を直接呼ぶ：e を一次エラーとして解放後に再送出
    const s2 = setup({ infinite: true, throwReturn: true }, { infinite: true });
    const it = s2.z[Symbol.iterator](); it.next();
    T.check("consumer:it.throw(e)→e優先・解放順", [{ ok: false, name: "Boom", tag: "consumer2" }, ["R:return", "L:return"]], [errShort(() => it.throw(new Boom("consumer2"))), s2.trace.slice(-2)]);
    // (c) break 時に return が例外：for-of の通常完了なので解放エラーがそのまま外へ出る
    const s3 = setup({ infinite: true }, { infinite: true, throwReturn: true });
    T.check("consumer:break時のreturn例外は外へ出る", { ok: false, name: "Boom", tag: "R-return" }, errShort(() => { for (const p of s3.z) break; }));
  }
  {
    const trace = []; const L = src("L", trace, { values: [1, 2] });
    const it1 = L.iterable[Symbol.iterator]();
    const same = { [Symbol.iterator]: () => it1 };
    const r = errShort(() => zipStrict(same, same)[Symbol.iterator]());
    T.check("same:左右同一iteratorはTypeError・1回だけ解放", [{ ok: false, name: "TypeError", tag: undefined }, 1], [r, L.counts.return]);
  }
  // ---- 元コードとの差（比較）----
  {
    const s = { trace: [] }; const L = src("L", s.trace, { values: [1, 2, 3] }), R = src("R", s.trace, { values: [9] });
    T.check("bad:長さ不一致を黙って切り捨て", [[1, 9]], [...pairBad(L.iterable, R.iterable)]);
    T.check("bad:左を余分に1回進め・解放しない", [2, 0], [L.counts.next, L.counts.return]);
    const t2 = []; const L2 = src("L", t2, { infinite: true }), R2 = src("R", t2, { infinite: true });
    for (const p of pairBad(L2.iterable, R2.iterable)) break;
    T.check("bad:breakしても入力を解放しない", [0, 0], [L2.counts.return, R2.counts.return]);
  }
  // ---- ネイティブ for-of の解放方針（参考の実測）----
  {
    const t = []; const L = src("L", t, { infinite: true, throwReturn: true });
    T.check("native:for-of本体throwは本体例外優先", { ok: false, name: "Boom", tag: "body" }, errShort(() => { for (const v of L.iterable) throw new Boom("body"); }));
    const t2 = []; const L2 = src("L", t2, { values: [1], throwNextAt: 1 });
    errShort(() => { for (const v of L2.iterable); });
    T.check("native:nextが投げたiteratorをfor-ofは解放しない", 0, L2.counts.return);
  }
  T.check("proto:%IteratorPrototype%を継承", true, Object.getPrototypeOf(Object.getPrototypeOf(zipStrict([], [])[Symbol.iterator]())) === Object.getPrototypeOf(Object.getPrototypeOf([][Symbol.iterator]())));
}

// ===== ファイル：q02/test.mjs =====
// Q02 テスト駆動（テスト専用）：最小テスト画面を起動→実行ボタンをクリック→結果回収→消去→終了
import { shellTest } from '../lib/shell-test.mjs';
export const run = (ctx) => shellTest(ctx);
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・起動：q02/page.html（最小テスト画面）
・操作：「テスト実行」ボタンで全テストを実行し、○×を表示する。「表示消去」の後にページを閉じる。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 呼び出し時は未取得 | トレースが空 | 空 | 合格 |
| [2,5]×[7,9] | [[2,7],[5,9]]、トレースが期待どおり、各側 next 3回・return 0回 | 一致 | 合格 |
| 空同士・片側空 | []、左空・右空とも RangeError で正常完了側は除外して解放 | 一致 | 合格 |
| 長さ不一致（左長・右長） | RangeError。もう一方を1回だけ進める。未完了側だけ解放 | トレース一致 | 合格 |
| 無限列を2件で break | next 各2回、return 各1回（右→左） | 一致 | 合格 |
| 左 next 例外・右 next 例外・右 next 非 object | 一次エラー優先、右→左に解放、右は余分に進めない | 一致 | 合格 |
| 右取得例外・左取得例外 | 左のみ解放／右は未取得 | 一致 | 合格 |
| 両 return 例外 | 最初の解放エラー（R-return）。両方試行、各1回。再 return は解放しない | 一致 | 合格 |
| 一次エラー＋解放エラー | 長さ不一致 RangeError、next 例外を優先 | 一致 | 合格 |
| return 非 object・return なし | TypeError で両方試行／何もしない | 一致 | 合格 |
| consumer throw（for-of 本体／it.throw／break 時の return 例外） | 本体の例外優先／e 優先で右→左／R-return が外へ出る | 一致 | 合格 |
| 同一 iterator | TypeError、return 1回 | 一致 | 合格 |
| 元コードとの差・ネイティブ for-of | 切り捨て・余分な next・解放なし／for-of は next が投げた反復子を閉じない | 一致 | 合格 |
| 自動判定の合計 | Edge・Chrome 52、Node 49 | Edge 52/52、Chrome 52/52、Node 49/49 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・Edge・Chrome でテスト画面の起動、実行、表示、消去、終了が成功した。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:10Z 頃に実行。Edge 52/52、Chrome 52/52、Node 49/49。
・画面表示「合格 49/49」。未捕捉例外は 0 件。

【不具合・修正内容・再テスト・回帰検証】
・初回実行で全項目合格。修正はなし。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・解釈①（失敗した側も解放する）は、問題文の文言に従った判断である。採点者の意図が ECMAScript の慣習（閉じない）の場合、変更箇所は #closeAll の対象条件1か所だけで済む。

【自己評価（最終採点ではない）】
9.0／10。実装と検証は完了。解釈①の採否と Firefox 未検証の分を差し引いた。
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
元コードは「Promise の仕様上の動作」を観測するコードである。誤解しやすい点は次の通り。
(1) thenable の then は getter 経由で取得され、取得は同期的に行われる。
(2) then 本体の実行は microtask（PromiseResolveThenableJob）で行われる。
(3) ok(12) の後の fail と throw は、resolve 関数の alreadyResolved によって無視される。throw はジョブ内で捕捉され、reject に渡されるが無効になる。
(4) その結果、V12 の reaction は ok(12) の時点でキューの末尾に入り、M と C より後になる。
影響：「ok の後に throw しているから拒否される」「then の本体は同期で呼ばれる」と誤解すると、順序も結果も誤る。

【実行前の予測と処理順・状態遷移】
・同期終了時：A, getter, B, Z
 A → Promise.resolve(crystal)
  crystal は Promise ではないため、新しい Promise を作って resolve(crystal) を呼ぶ。ここで Get(then) → "getter" が同期で記録される。then は関数なので、NewPromiseResolveThenableJob を投入する（キュー：[T]）。
 → .then(V) は、まだ pending の Promise に reaction を登録するだけ。
 → queueMicrotask(M) を投入（キュー：[T, M]）。
 → async 関数が同期で "B" を記録し、await 0 で継続を投入（キュー：[T, M, C]）。
 → "Z"
・microtask checkpoint 終了時：A, getter, B, Z, body, M, C, V12
 T で "body"。ok(12) で履行し、V の reaction を末尾に投入する（キュー：[M, C, V]）。fail は alreadyResolved で無効。throw "after" はジョブが捕捉して reject に渡すが無効。
 その後 M、C、V12 の順。
・二度目の確定要求と throw は、どちらも結果に影響しない。未処理拒否も発生しない（拒否された Promise を作っていない）。
・実測：classic script 1つのタスク（original.html）、関数内での実行、Node のいずれも予測と完全に一致した。

【仕様根拠・設計方針・計算量】
仕様根拠：ECMA-262 2027 ドラフト（2026-12-19 確認）
・27.5.4.7 Promise.resolve ／ 27.5.4.7.1 PromiseResolve：引数が Promise でなければ新しい Promise を作って解決する。
・27.5.1.3 CreateResolvingFunctions：resolve／reject は alreadyResolved を共有し、2回目以降は何もしない。resolve(x) で x.then の取得が例外なら拒否。then が関数なら NewPromiseResolveThenableJob を投入する。
・27.5.2.2 NewPromiseResolveThenableJob：then 実行中の例外は捕捉して reject を呼ぶ。
・27.5.2.1 NewPromiseReactionJob ／ 27.5.5.4.1 PerformPromiseThen：確定時に reaction をジョブとして投入する。
・27.10.5.3 Await：await 0 は Promise を作り、継続を reaction として登録する（現行仕様では1 tick）。
・HTML Living Standard：script 実行後の「clean up after running script」で microtask checkpoint が行われる。未処理拒否は「notify about rejected promises」で、checkpoint の後に unhandledrejection を発火する（節名のみ。番号は未確認）。
observeOnce の設計：
・new Promise の executor 内で factory を同期的に1回だけ呼ぶ。factory の例外は reject。
・戻り値はネイティブの resolve に渡す。then getter の例外、then 実行中の例外、多重確定、確定後の throw、ネストした thenable は、すべてネイティブの規則のまま同化される。Promise を独自に再実装せず、固定遅延も使わない。
・onSettle：結果 Promise に then(onF, onR) を1組だけ付け、notified フラグで1回だけ同期呼び出しする。
・onSettle の例外：結果は変えずに reportError(e) へ渡す。reportError の例外も捕捉して結果に影響させない。観測用の派生 Promise は必ず履行で終わるため、新しい未処理拒否を作らない。
・reportError を省略した場合：globalThis.reportError（標準 Web API）を使う。無い環境では何もしない。
・呼び出し側には、本来の結果 Promise をそのまま返す。
resolve 済みと settled の区別：
・resolve 済み：resolve(thenable) が呼ばれて運命が thenable に固定された状態。以後の resolve／reject は無効だが、まだ pending のことがある。
・settled：fulfilled または rejected に確定した状態。
・実測：遅延 thenable では、resolve 済みの直後は pending で、onSettle も未呼出し。deferred を確定させた後に fulfilled 33 となり、onSettle は1回だけ呼ばれた。
計算量：O(1)。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q03：修正版・新規実装のJavaScript全文をここに記入
// Q03 製品コード（★★FREYJA 独自実装）：observeOnce
// ・factory を同期的に1回だけ呼ぶ（Promise executor 内で呼び、例外は reject へ）
// ・戻り値はネイティブの resolve 関数に渡して同化（then getter 例外・then 実行例外・多重確定は ECMAScript の規則どおり）
// ・onSettle は履行/拒否時に1回だけ同期呼び出し。onSettle の例外は reportError へ、reportError の例外は捨てずに
//   結果へも影響させない（観測用の派生 Promise は常に履行で終わるため未処理拒否を作らない）
export function observeOnce(factory, onSettle, reportError = globalThis.reportError) {
  if (typeof factory !== "function") throw new TypeError("observeOnce: factory は関数");
  if (onSettle !== undefined && typeof onSettle !== "function") throw new TypeError("observeOnce: onSettle は関数");
  if (reportError !== undefined && typeof reportError !== "function") throw new TypeError("observeOnce: reportError は関数");
  let factoryCalled = false;
  const result = new Promise((resolve, reject) => {
    if (factoryCalled) return; // executor は1回しか呼ばれないが念のため
    factoryCalled = true;
    let value;
    try { value = factory(); } catch (e) { reject(e); return; }
    resolve(value); // ネイティブの同化：then の取得は同期、then の呼び出しは PromiseResolveThenableJob（microtask）
  });
  let notified = false;
  const notify = (record) => {
    if (notified) return;
    notified = true;
    if (!onSettle) return;
    try { onSettle(record); } // 同期コールバック限定（戻り値は待たない）
    catch (callbackError) {
      try { if (reportError) reportError(callbackError); }
      catch { /* reportError 自体の例外は結果に影響させない（契約上これ以上の報告先がない） */ }
    }
  };
  // 観測用の派生 Promise：両方のハンドラーが例外を外へ出さないので常に履行で終わり、未処理拒否にならない
  result.then(
    (value) => notify({ status: "fulfilled", value }),
    (reason) => notify({ status: "rejected", reason })
  );
  return result; // 呼び出し側には本来の結果をそのまま返す
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q03：実行用HTML全文をここに記入 -->
<!-- ファイル：q03/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q03 最小テスト画面：observeOnce</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q03 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q03" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加の HTML・付属ファイル】
・q03/solution.mjs：上の実装と同じ。
・q03/original.html：元コードを1つの classic script タスクで実行し、同期終了時と次のタスク（checkpoint 後）の trace を表示する（全文は下記）。
・q03/unhandled.html：隔離ページ（新しいブラウザーコンテキスト）で unhandledrejection を監視する（全文は下記）。
・共通ハーネス：Q01 の回答欄3と同じ。

--- q03/original.html ---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q03 元コード実測（1つの classic script タスク）</title></head>
<body>
<h1>Q03 元コードの trace</h1>
<pre id="sync"></pre><pre id="final"></pre>
<script>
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
// ---- 以下は計測用（元コードの後に同じ script 内で同期的に記録）----
window.__syncEnd = trace.slice();
document.getElementById("sync").textContent = "同期終了時: " + window.__syncEnd.join(",");
setTimeout(() => { // 次のタスク＝直前の microtask checkpoint が終わった後
  window.__afterCheckpoint = trace.slice();
  document.getElementById("final").textContent = "checkpoint後: " + window.__afterCheckpoint.join(",");
}, 0);
</script>
</body>
</html>

--- q03/unhandled.html ---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q03 未処理拒否の監視（隔離ページ）</title></head>
<body>
<h1>Q03 unhandledrejection 監視</h1>
<p><button id="go" type="button">監視付きで全入力を実行</button> <output id="res"></output></p>
<script type="module">
import { observeOnce } from "./solution.mjs";
const events = [];
addEventListener("unhandledrejection", (e) => { events.push(String(e.reason && e.reason.message || e.reason)); e.preventDefault(); });
const nextTask = () => new Promise((r) => { const ch = new MessageChannel(); ch.port1.onmessage = () => r(); ch.port2.postMessage(0); });
document.getElementById("go").addEventListener("click", async () => {
  const reported = [];
  const inputs = [
    () => 42,
    () => { throw new Error("sync-throw"); },
    () => ({ get then() { throw new Error("getter-throw"); } }),
    () => ({ then(ok, fail) { ok(1); ok(2); fail(new Error("2nd")); } }),
    () => ({ then(ok) { ok(5); throw new Error("after"); } }),
    () => ({ then() { throw new Error("then-throw"); } }),
    () => ({ then(ok) { ok({ then(ok2) { ok2(7); } }); } }),
    () => Promise.reject(new Error("native-reject")),
  ];
  const cbs = [undefined, () => { throw new Error("cb"); }];
  for (const f of inputs) for (const cb of cbs) {
    // 消費側の拒否処理を直ちに取り付ける
    observeOnce(f, cb, (e) => { reported.push(e.message); throw new Error("report-throw"); }).catch(() => {});
  }
  // 陽性対照：わざと処理しない拒否を1件だけ作り、監視が機能していることを確認
  Promise.reject(new Error("control"));
  for (let i = 0; i < 5; i++) await nextTask();
  window.__unhandled = { events, reported };
  document.getElementById("res").textContent = JSON.stringify(window.__unhandled);
});
</script>
</body>
</html>
```

#### 4. テストコード・再現手順

```javascript
// Q03：テストコード全文をここに記入
// ===== ファイル：q03/cases.mjs =====
// Q03 テストコード（★★FREYJA 自作）
"use strict";
import { observeOnce } from "./solution.mjs";
import { deferred, drain } from "../lib/tiny.mjs";

// ---- 事前予測（測定前に固定）----
export const PRED_ORIGINAL = { syncEnd: ["A", "getter", "B", "Z"], final: ["A", "getter", "B", "Z", "body", "M", "C", "V12"] };

const nextTask = () => new Promise((r) => setTimeout(r, 0)); // テスト専用：checkpoint 完了を待つためだけに使用
// 状態の観測：then を付けて microtask を流し、確定していれば記録される
async function settleState(p) {
  let st = { status: "pending" };
  p.then((value) => { st = { status: "fulfilled", value }; }, (reason) => { st = { status: "rejected", reason: reason instanceof Error ? reason.message : reason }; });
  await drain(30);
  return st;
}
function harness(factory, { cbThrow = false, reportThrow = false } = {}) {
  const log = { factoryCalls: 0, settle: [], reported: [] };
  const p = observeOnce(() => { log.factoryCalls++; return factory(); },
    (rec) => { log.settle.push(rec.status === "fulfilled" ? ["fulfilled", rec.value] : ["rejected", rec.reason instanceof Error ? rec.reason.message : rec.reason]); if (cbThrow) throw new Error("cb-throw"); },
    (e) => { log.reported.push(e.message); if (reportThrow) throw new Error("report-throw"); });
  p.catch(() => {}); // 消費側の拒否処理を直ちに付ける
  return { p, log };
}

export async function runAll(T) {
  // ---- 元コード（関数として同じ順序で実行。authoritative な実測は original.html の classic script）----
  {
    const trace = [];
    const crystal = { get then() { trace.push("getter"); return (ok, fail) => { trace.push("body"); ok(12); fail(new Error("late")); throw new Error("after"); }; } };
    trace.push("A");
    Promise.resolve(crystal).then((v) => trace.push("V" + v));
    queueMicrotask(() => trace.push("M"));
    (async () => { trace.push("B"); await 0; trace.push("C"); })();
    trace.push("Z");
    const syncEnd = trace.slice();
    await nextTask();
    T.check("original(関数内):同期終了時", PRED_ORIGINAL.syncEnd, syncEnd);
    T.check("original(関数内):checkpoint後", PRED_ORIGINAL.final, trace);
  }
  // ---- observeOnce ----
  const cases = [
    ["即値", () => 42, { status: "fulfilled", value: 42 }],
    ["同期throw", () => { throw new Error("sync-throw"); }, { status: "rejected", reason: "sync-throw" }],
    ["then getter throw", () => ({ get then() { throw new Error("getter-throw"); } }), { status: "rejected", reason: "getter-throw" }],
    ["then実行throw", () => ({ then() { throw new Error("then-throw"); } }), { status: "rejected", reason: "then-throw" }],
    ["複数確定thenable", () => ({ then(ok, fail) { ok(1); ok(2); fail(new Error("2nd")); } }), { status: "fulfilled", value: 1 }],
    ["拒否が先の複数確定", () => ({ then(ok, fail) { fail(new Error("first")); ok(9); } }), { status: "rejected", reason: "first" }],
    ["確定後throw", () => ({ then(ok) { ok(5); throw new Error("after"); } }), { status: "fulfilled", value: 5 }],
    ["ネストthenable", () => ({ then(ok) { ok({ then(ok2) { ok2({ then(ok3) { ok3(7); } }); } }); } }), { status: "fulfilled", value: 7 }],
    ["ネイティブPromise", () => Promise.resolve(8), { status: "fulfilled", value: 8 }],
    ["ネイティブ拒否", () => Promise.reject(new Error("nr")), { status: "rejected", reason: "nr" }],
    ["非thenableオブジェクト", () => ({ then: 3 }), { status: "fulfilled", value: { then: 3 } }],
  ];
  for (const [name, f, expect] of cases) {
    const { p, log } = harness(f);
    T.check(`obs:${name}:factoryは同期1回`, 1, log.factoryCalls);
    T.check(`obs:${name}:結果`, expect, await settleState(p));
    T.check(`obs:${name}:onSettle1回`, [[expect.status, expect.status === "fulfilled" ? expect.value : expect.reason]], log.settle);
  }
  { // then の取得は同期、then の実行は microtask
    const order = [];
    const p = observeOnce(() => ({ get then() { order.push("get"); return (ok) => { order.push("call"); ok(1); }; } }), () => order.push("settle"));
    order.push("returned");
    await settleState(p);
    T.check("obs:then取得は同期・実行はmicrotask", ["get", "returned", "call", "settle"], order);
  }
  { // 遅延thenable：resolve 済み（then に固定）だが未確定
    const d = deferred();
    const { p, log } = harness(() => ({ then(ok, fail) { d.promise.then(ok, fail); } }));
    T.check("obs:遅延thenable:確定前はpending", { status: "pending" }, await settleState(p));
    T.check("obs:遅延thenable:確定前onSettleなし", [], log.settle);
    d.resolve(33);
    T.check("obs:遅延thenable:確定後", { status: "fulfilled", value: 33 }, await settleState(p));
    T.check("obs:遅延thenable:onSettle1回", [["fulfilled", 33]], log.settle);
  }
  { // コールバック throw は結果を変えず reportError へ
    const { p, log } = harness(() => 11, { cbThrow: true });
    T.check("cb:onSettle throwでも結果不変", { status: "fulfilled", value: 11 }, await settleState(p));
    T.check("cb:reportErrorへ1回報告", ["cb-throw"], log.reported);
    const r2 = harness(() => { throw new Error("orig"); }, { cbThrow: true, reportThrow: true });
    T.check("cb:reportErrorもthrow→結果不変(拒否)", { status: "rejected", reason: "orig" }, await settleState(r2.p));
    T.check("cb:reportError throw時も1回だけ", [["rejected", "orig"]], r2.log.settle);
  }
  { // onSettle の呼び出しは結果 Promise の他の消費者の後に影響しない（同一性）
    const { p } = harness(() => 1);
    T.check("obs:返り値はPromise", true, p instanceof Promise);
  }
  T.check("arg:factory非関数はTypeError", "TypeError", (() => { try { observeOnce(1); return "no"; } catch (e) { return e.constructor.name; } })());
}

// ===== ファイル：q03/test.mjs =====
// Q03 テスト駆動（テスト専用）
import { shellTest } from '../lib/shell-test.mjs';
import { sleep } from '../lib/cdp.mjs';
import { PRED_ORIGINAL } from './cases.mjs';
export async function run(ctx) {
  const { browser, check, base } = ctx;
  const data = {};
  // 元コード：1つの classic script タスクで実行した実測
  {
    const page = await browser.newPage();
    await page.goto(base + 'original.html');
    let r; for (let i = 0; i < 100; i++) { r = await page.eval('({s:window.__syncEnd,f:window.__afterCheckpoint})'); if (r.f) break; await sleep(50); }
    check('original(classic script):同期終了時', PRED_ORIGINAL.syncEnd, r.s);
    check('original(classic script):checkpoint後', PRED_ORIGINAL.final, r.f);
    check('original(classic script):画面表示', '同期終了時: A,getter,B,Z|checkpoint後: A,getter,B,Z,body,M,C,V12', await page.eval("document.getElementById('sync').textContent+'|'+document.getElementById('final').textContent"));
    check('original:未捕捉例外なし（after・lateは握られる）', [], page.logs.filter((l) => l.startsWith('exception:')));
    data.original = r; await page.close();
  }
  // 未処理拒否：隔離ページ（新しいブラウザーコンテキスト）でクリック実行
  {
    const page = await browser.newPage();
    await page.goto(base + 'unhandled.html');
    await page.click('#go');
    let u; for (let i = 0; i < 100; i++) { u = await page.eval('window.__unhandled'); if (u) break; await sleep(50); }
    check('unhandled:陽性対照のみ検出（不要な未処理拒否0件）', ['control'], u.events);
    check('unhandled:コールバック例外はreportErrorへ8件', 8, u.reported.length);
    data.unhandled = u; await page.close();
  }
  data.shell = await shellTest(ctx);
  return data;
}
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・q03/page.html：「テスト実行」→ 結果表示 →「表示消去」→ 終了。
・q03/original.html：開くだけ。画面に「同期終了時」と「checkpoint後」を表示する。
・q03/unhandled.html：「監視付きで全入力を実行」ボタンをクリックする。
 ・8種類の入力 × コールバック有無（例外あり）の16件に、直ちに .catch を付ける。
 ・陽性対照として、処理しない拒否を1件だけ作る。
 ・5回のタスク経過後に、検出結果を画面に表示する。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 元 trace（classic script・1タスク） | 同期：A,getter,B,Z ／ checkpoint 後：A,getter,B,Z,body,M,C,V12 | 一致（Edge・Chrome。画面表示も一致） | 合格 |
| 元 trace（関数内・Node） | 同上 | 一致 | 合格 |
| 即値・ネイティブ Promise・非 thenable | fulfilled 42／8／{then:3} | 一致 | 合格 |
| 同期 throw・getter throw・then 実行 throw・ネイティブ拒否 | rejected（各エラー） | 一致 | 合格 |
| 複数確定 thenable・拒否が先・確定後 throw | 1／first で拒否／5 | 一致 | 合格 |
| ネスト thenable（3段） | 7 | 7 | 合格 |
| 遅延 thenable | 確定前 pending・onSettle なし → 33・onSettle 1回 | 一致 | 合格 |
| factory 同期1回・then 取得は同期・実行は microtask | ["get","returned","call","settle"] | 一致 | 合格 |
| コールバック throw | 結果不変、reportError へ1回。reportError も throw で結果不変 | 一致 | 合格 |
| unhandledrejection（隔離ページ） | 陽性対照の "control" だけを検出。reportError 8件 | ['control']、8 | 合格 |
| 自動判定の合計 | Edge・Chrome 55、Node 46 | Edge 55/55、Chrome 55/55、Node 46/46 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・3つのページとも起動に成功した。original.html では after／late の未捕捉例外は 0 件（ジョブ内で捕捉される）。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:12Z 頃に実行。Edge 55/55、Chrome 55/55、Node 46/46。

【不具合・修正内容・再テスト・回帰検証】
・初回実行で全項目合格。修正はなし。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・await の tick 数は、現行仕様（await の最適化後）を前提にしている。古い実装では C と V12 の位置が変わり得る。

【自己評価（最終採点ではない）】
9.5／10。Firefox 未検証の分を減点した。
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
・元コード
 main.mjs → north.mjs → south.mjs → north.mjs（循環）の深さ優先・後順で評価される。south.mjs が先に評価され、まだ初期化されていない（TDZ の）const north を読む。
 → ReferenceError。main は評価されず、total() は呼ばれない。
・var 置換版
 var の binding は、モジュール環境の生成（InitializeEnvironment）の時点で undefined に初期化される。そのため例外は出ず、south = undefined*2 = NaN、total() = 3+NaN = NaN が出力される。
 → 例外は消えるが誤った値を黙って作るだけで、評価順の問題を隠したにすぎない。解決とは呼べない。

【実行前の予測と処理順・状態遷移】
・リンク：3モジュールともインスタンス化される。InitializeEnvironment で、関数宣言（total）は初期化済み、const／let は未初期化（TDZ）、var は undefined になる。
・評価順：north の評価中に south へ降り、south が先に完了し、その後 north、main の順。循環はひとつの強連結成分として一緒に評価される。
・元コード：ReferenceError（Cannot access 'north' before initialization）。console 出力なし。
・var 版：NaN を出力し、例外なし。
・修正版：main は 9 を出力。2つの別 importer（A：north 経由、B：south を先に import）で、north=3・south=6・total=9。setNorth(5) の後は、両 importer とも north=5・south=10・total=15。
・south を先に import する入口でも 3／6／9（評価順が逆になっても成立）。
・比較用の let 版：north を先に import すれば 9。south を先に import すると、north の評価中に syncSouth() が TDZ の let south へ代入して ReferenceError（不採用の理由）。
・ゲート（静的 import、static.html）：
 ・予測：解放前の trace は gate:eval, ready:start, free:eval, opener:eval。ready は top-level await で中断し、dependent は未評価。無依存の free は評価可能。
 ・解放後：gate:open, ready:done, dependent:eval value=21。
 ・拒否：dependent は未評価。モジュールスクリプトの評価エラーとして報告される。
・ゲート（dynamic import、dynamic.html）：
 ・予測（初回）：gate:eval, free:eval, opener:eval, import:requested, ready:start
  → この予測は誤り。実測は free:eval, gate:eval, opener:eval, …（理由は「不具合・修正内容」）。
 ・同一 URL の dynamic import 2回：両方とも同じ名前空間オブジェクトで、評価は1回。拒否時は2回とも同じエラーオブジェクトで、3回目の import も同じエラー（評価エラーはキャッシュされる）。

【仕様根拠・設計方針・計算量】
仕様根拠：ECMA-262 2027 ドラフト（2026-12-19 確認）
・16.2.1.7.3.1 InitializeEnvironment：var 名は undefined で作成・初期化し、関数宣言はインスタンス化する。let／const／class は未初期化のまま。
・16.2.1.6.1.3 Evaluate ／ 16.2.1.6.1.3.1 InnerModuleEvaluation：深さ優先で依存先を先に評価する。強連結成分の扱いもここ。
・16.2.1.6.1.3.2 ExecuteAsyncModule：top-level await を持つモジュールは非同期に評価され、依存側はその完了を待つ。
・16.2.1.10 HostLoadImportedModule：取得（fetch）の完了順はホストが決める。ネットワーク上の取得順は保証されない。
・HTML Living Standard：module script は既定で defer と同じく文書順に実行される。動的に挿入した script は async=false で挿入順になる（「list of scripts that will execute in order as soon as possible」）。評価の Promise が拒否されると「report the exception」になる（節名のみ）。
設計（修正版）：
・循環は維持する。north は south から { south, syncSouth } を import し、south は north から { north } を import する。
・south の値は、south.mjs の syncSouth() という明示的な同期処理でだけ更新する。読み取り側で計算に置き換えることはしない。
・north.mjs は、north の初期化の直後に syncSouth() を呼ぶ。setNorth(v) は v を検査して north を更新し、syncSouth() を呼ぶ。
・south の binding は var で宣言する。InitializeEnvironment で undefined に初期化済みになり TDZ を持たないため、どちらのモジュールが先に評価されても north 側から安全に代入できる。
 ・south.mjs の本体は north を読まない。export var south; は初期化子がないので、評価時に値を上書きしない。
 ・素朴な var 置換との違い：var 置換は TDZ を隠して NaN を作るだけである。修正版は値を作る時点（north の初期化後）を明示的に決めている。
 ・let では評価順の一方で必ず失敗することを、let 版の比較試験で示した。
・グローバル変数、タイマー、状態の重複コピーは使っていない。south の値は south.mjs の1つの binding だけが持ち、live binding で全 importer に見える。
・ゲート
 ・gate.mjs は自作の Promise ゲート。openGate／failGate で外部から確定でき、確定は1回だけ。
 ・ready.mjs は await gate の後に value=21 を export する。dependent.mjs は ready を静的 import する。
 ・解放コードは独立した入口 opener.mjs に置く。opener は ready／dependent を import しないので、待機の循環を作らない。
・開始と完了の区別：
 ・取得開始：サーバーの受信ログ（時刻・パス）
 ・評価開始：各モジュール先頭の mark
 ・評価完了：ready:done、dependent の評価、import() の確定
計算量：O(1)。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q04：修正版・新規実装のJavaScript全文をここに記入
// ===== ファイル：q04/fixed/north.mjs =====
// north.mjs（修正版・★★FREYJA 独自実装）
import { south, syncSouth } from "./south.mjs";
export let north = 3;
syncSouth(); // north の初期化が完了した直後に south を同期（関数宣言は環境生成時に初期化済みなので循環中でも呼べる）
export function total() { return north + south; }
export function setNorth(value) {
  if (typeof value !== "number" || !Number.isFinite(value)) throw new TypeError("setNorth: 有限の数値が必要");
  north = value;
  syncSouth(); // 明示的な同期処理で south を更新
}

// ===== ファイル：q04/fixed/south.mjs =====
// south.mjs（修正版・★★FREYJA 独自実装）
// north との静的循環依存を維持する。south は north から計算した値を「明示的な同期処理 syncSouth()」でだけ更新する。
// var 宣言の binding はモジュール環境の生成時（InitializeEnvironment）に undefined で初期化され TDZ を持たないため、
// どちらのモジュールが先に評価されても north 側から syncSouth() を安全に呼べる。
// south.mjs の本体は north を読まない（TDZ の north に触れない）。
import { north } from "./north.mjs";
export var south;
export function syncSouth() {
  south = north * 2; // 呼び出し時点の north（live binding）から更新する。読み取り側での再計算はしない
}

// ===== ファイル：q04/fixed/main.mjs =====
// main.mjs（修正版の入口）
import { total } from "./north.mjs";
console.log(total());

// ===== ファイル：q04/ready/gate.mjs =====
// gate.mjs（★★FREYJA 独自実装）：外部から解放・拒否できる自作ゲート
import { mark } from "./trace.mjs";
let openFn, failFn, state = "pending";
export const gate = new Promise((resolve, reject) => { openFn = resolve; failFn = reject; });
export function openGate() { if (state !== "pending") return false; state = "open"; mark("gate:open"); openFn(); return true; }
export function failGate(reason) { if (state !== "pending") return false; state = "failed"; mark("gate:fail"); failFn(reason); return true; }
export function gateState() { return state; }
mark("gate:eval");

// ===== ファイル：q04/ready/ready.mjs =====
// ready.mjs（★★FREYJA 独自実装）：ゲート解放を top-level await してから 21 を export
import { gate } from "./gate.mjs";
import { mark } from "./trace.mjs";
mark("ready:start");
await gate;
mark("ready:done");
export const value = 21;

// ===== ファイル：q04/ready/dependent.mjs =====
// dependent.mjs：ready.mjs を静的 import（ready の評価完了まで評価されない）
import { value } from "./ready.mjs";
import { mark } from "./trace.mjs";
mark("dependent:eval value=" + value);
export const seen = value;

// ===== ファイル：q04/ready/free.mjs =====
// free.mjs：依存のない module（ready の待機とは無関係に評価できる）
import { mark } from "./trace.mjs";
mark("free:eval");

// ===== ファイル：q04/ready/opener.mjs =====
// opener.mjs：独立した入口。ゲートを解放するボタンを持つ（ready/dependent を import しないので待機循環を作らない）
import { openGate, failGate, gateState } from "./gate.mjs";
import { mark, trace } from "./trace.mjs";
mark("opener:eval");
const show = () => { document.getElementById("trace").textContent = trace.join("\n"); document.getElementById("state").textContent = gateState(); };
document.getElementById("open").addEventListener("click", () => { openGate(); queueMicrotask(show); setTimeout(show, 0); });
document.getElementById("fail").addEventListener("click", () => { failGate(new Error("gate-rejected")); setTimeout(show, 0); });
document.getElementById("refresh").addEventListener("click", show);
show();
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q04：実行用HTML全文をここに記入 -->
<!-- ファイル：q04/cycle.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q04 最小テスト画面：循環依存の評価</title>
<script>
// テスト専用：console.log と未捕捉例外を記録し、?entry= のモジュールを順序付きで読み込む
window.__q04 = { logs: [], errors: [], snap: {} };
const origLog = console.log;
console.log = (...a) => { window.__q04.logs.push(a.map(String).join(" ")); origLog.apply(console, a); };
addEventListener("error", (e) => { window.__q04.errors.push((e.error && e.error.constructor.name) + ":" + (e.error && e.error.message)); });
for (const src of new URLSearchParams(location.search).getAll("entry")) {
  const s = document.createElement("script"); s.type = "module"; s.src = src; s.async = false; document.head.append(s);
}
addEventListener("load", () => { document.getElementById("res").textContent = JSON.stringify(window.__q04, null, 1); });
</script>
</head>
<body>
<h1>Q04 循環依存の評価結果</h1>
<p><button id="show" type="button" onclick="document.getElementById('res').textContent=JSON.stringify(window.__q04,null,1)">結果を再表示</button></p>
<pre id="res"></pre>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイルのファイル名と全文】（パスは q04/ 配下）

（letalt/north.mjs は fixed/north.mjs と同一内容のコピー。importerA／B・check・checkB・trace・controller はテスト専用）

--- q04/static.html ---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q04 最小テスト画面：top-level await ゲート（静的import）</title></head>
<body>
<h1>Q04 ゲート（静的 import）</h1>
<p><button id="open" type="button">ゲート解放</button> <button id="fail" type="button">ゲート拒否</button> <button id="refresh" type="button">再表示</button> 状態：<output id="state"></output></p>
<pre id="trace"></pre>
<script>window.__errors = []; addEventListener("error", (e) => window.__errors.push((e.error && e.error.message) || e.message));</script>
<script type="module" src="ready/dependent.mjs"></script>
<script type="module" src="ready/free.mjs"></script>
<script type="module" src="ready/opener.mjs"></script>
</body>
</html>

--- q04/dynamic.html ---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q04 最小テスト画面：top-level await ゲート（dynamic import）</title></head>
<body>
<h1>Q04 ゲート（同一URLの dynamic import 2回）</h1>
<p><button id="import2" type="button">dependent を2回 import</button> <button id="open" type="button">ゲート解放</button> <button id="fail" type="button">ゲート拒否</button> <button id="refresh" type="button">再表示</button> 状態：<output id="state"></output></p>
<pre id="trace"></pre>
<script>window.__errors = []; addEventListener("error", (e) => window.__errors.push((e.error && e.error.message) || e.message)); addEventListener("unhandledrejection", (e) => window.__errors.push("unhandled:" + (e.reason && e.reason.message)));</script>
<script type="module" src="ready/controller.mjs"></script>
<script type="module" src="ready/free.mjs"></script>
<script type="module" src="ready/opener.mjs"></script>
</body>
</html>

--- q04/orig/north.mjs ---
// north.mjs（元コードそのまま）
import { south } from "./south.mjs";
export const north = 3;
export function total() { return north + south; }

--- q04/orig/south.mjs ---
// south.mjs（元コードそのまま）
import { north } from "./north.mjs";
export const south = north * 2;

--- q04/orig/main.mjs ---
// main.mjs（元コードそのまま）
import { total } from "./north.mjs";
console.log(total());

--- q04/var/north.mjs ---
// north.mjs（var 置換版）
import { south } from "./south.mjs";
export var north = 3;
export function total() { return north + south; }

--- q04/var/south.mjs ---
// south.mjs（var 置換版）
import { north } from "./north.mjs";
export var south = north * 2;

--- q04/var/main.mjs ---
// main.mjs（var 置換版）
import { total } from "./north.mjs";
console.log(total());

--- q04/letalt/south.mjs ---
// 比較用（不採用案）：south を let にした版
import { north } from "./north.mjs";
export let south;
export function syncSouth() { south = north * 2; }

--- q04/letalt/north.mjs ---
// north.mjs（修正版・★★FREYJA 独自実装）
import { south, syncSouth } from "./south.mjs";
export let north = 3;
syncSouth(); // north の初期化が完了した直後に south を同期（関数宣言は環境生成時に初期化済みなので循環中でも呼べる）
export function total() { return north + south; }
export function setNorth(value) {
  if (typeof value !== "number" || !Number.isFinite(value)) throw new TypeError("setNorth: 有限の数値が必要");
  north = value;
  syncSouth(); // 明示的な同期処理で south を更新
}

--- q04/letalt/entryNorthFirst.mjs ---
import { total } from "./north.mjs";
window.__q04.snap.letNorthFirst = total();

--- q04/letalt/entrySouthFirst.mjs ---
import { south } from "./south.mjs";
import { total } from "./north.mjs";
window.__q04.snap.letSouthFirst = total();

--- q04/fixed/importerA.mjs ---
// テスト専用 importer A：north.mjs から値と関数を受け取る
import { north, total, setNorth } from "./north.mjs";
import { south } from "./south.mjs";
export function snapshotA() { return { north, south, total: total() }; }
export { setNorth };

--- q04/fixed/importerB.mjs ---
// テスト専用 importer B：south.mjs を先に import する（評価順が逆になる入口）
import { south } from "./south.mjs";
import { north, total } from "./north.mjs";
export function snapshotB() { return { north, south, total: total() }; }

--- q04/fixed/check.mjs ---
// テスト専用：2つの別 importer から export 値を確認し、setNorth(5) 後の live binding を確認する
import { snapshotA, setNorth } from "./importerA.mjs";
import { snapshotB } from "./importerB.mjs";
const s = window.__q04.snap;
s.before = { A: snapshotA(), B: snapshotB() };
setNorth(5);
s.after = { A: snapshotA(), B: snapshotB() };
try { setNorth(Number.NaN); s.invalid = "accepted"; } catch (e) { s.invalid = e.constructor.name; }
s.afterInvalid = snapshotA();

--- q04/fixed/checkB.mjs ---
// テスト専用：south.mjs を先に import する入口（評価順が north→south の逆順になる）
import { snapshotB } from "./importerB.mjs";
window.__q04.snap.southFirst = snapshotB();

--- q04/ready/trace.mjs ---
// テスト専用：評価の開始・完了を記録する（ページ内で共有される1つのモジュールインスタンス）
export const trace = [];
export function mark(e) { trace.push(e); }

--- q04/ready/controller.mjs ---
// テスト専用 controller：dependent.mjs を同一URLで2回 dynamic import し、結果を記録
import { mark, trace } from "./trace.mjs";
const results = [];
export const state = { p1: null, p2: null, results };
document.getElementById("import2").addEventListener("click", () => {
  mark("import:requested");
  const url = new URL("./dependent.mjs", import.meta.url).href;
  state.p1 = import(url); state.p2 = import(url);
  const rec = (i) => (r) => results.push([i, r]);
  state.p1.then((ns) => { mark("import1:fulfilled"); rec(1)("fulfilled"); state.ns1 = ns; }, (e) => { mark("import1:rejected"); rec(1)("rejected:" + e.message); state.e1 = e; });
  state.p2.then((ns) => { mark("import2:fulfilled"); rec(2)("fulfilled"); state.ns2 = ns; }, (e) => { mark("import2:rejected"); rec(2)("rejected:" + e.message); state.e2 = e; });
});
export function summary() {
  return { trace: trace.slice(), results: results.slice(), sameNamespace: !!state.ns1 && state.ns1 === state.ns2, sameError: !!state.e1 && state.e1 === state.e2, seen: state.ns1 ? state.ns1.seen : null };
}
```

#### 4. テストコード・再現手順

```javascript
// Q04：テストコード全文をここに記入
// Q04 テスト駆動（テスト専用）。各ケースを新しいブラウザーコンテキスト（＝新しい module map）で実行する。
import { sleep } from '../lib/cdp.mjs';
// ---- 事前予測（測定前に固定）----
const PRED = {
  orig: { logs: [], errorType: 'ReferenceError' },               // south.mjs が先に評価され、TDZ の north を読む
  var: { logs: ['NaN'], errors: [] },                           // var north は undefined で初期化済み → south=NaN、total()=3+NaN
  fixed: { logs: ['9'], before: { north: 3, south: 6, total: 9 }, after: { north: 5, south: 10, total: 15 }, invalid: 'TypeError' },
  southFirst: { north: 3, south: 6, total: 9 },
  letNorthFirst: 9,
  letSouthFirstError: 'ReferenceError',                         // north 先評価で syncSouth() が TDZ の let south へ代入
  staticBefore: ['gate:eval', 'ready:start', 'free:eval', 'opener:eval'],
  staticAfterOpen: ['gate:eval', 'ready:start', 'free:eval', 'opener:eval', 'gate:open', 'ready:done', 'dependent:eval value=21'],
};
async function waitFor(page, expr, ms = 5000) { const t = Date.now(); let v; while (Date.now() - t < ms) { v = await page.eval(expr); if (v) return v; await sleep(30); } return v; }
const TR = "import('/q04/ready/trace.mjs').then(m=>m.trace.slice())";

export async function run({ browser, server, check, base }) {
  const data = {};
  const cycle = async (name, entries) => {
    const page = await browser.newPage();
    await page.goto(base + 'cycle.html?' + entries.map((e) => 'entry=' + encodeURIComponent(e)).join('&'));
    await sleep(300);
    const r = await page.eval('window.__q04');
    r.screen = await page.eval("document.getElementById('res').textContent.length>0");
    await page.close(); data[name] = r; return r;
  };
  const o = await cycle('orig', ['orig/main.mjs']);
  check('orig:console出力なし', PRED.orig.logs, o.logs);
  check('orig:TDZでReferenceError', PRED.orig.errorType, o.errors.map((e) => e.split(':')[0])[0]);
  const v = await cycle('var', ['var/main.mjs']);
  check('var:NaNを出力（解決ではない）', PRED.var.logs, v.logs);
  check('var:例外なし', PRED.var.errors, v.errors);
  const f = await cycle('fixed', ['fixed/main.mjs', 'fixed/check.mjs']);
  check('fixed:main.mjsが9を出力', PRED.fixed.logs, f.logs);
  check('fixed:importerA 初期値', PRED.fixed.before, f.snap.before.A);
  check('fixed:importerB 初期値', PRED.fixed.before, f.snap.before.B);
  check('fixed:setNorth(5)後 importerA', PRED.fixed.after, f.snap.after.A);
  check('fixed:setNorth(5)後 importerB', PRED.fixed.after, f.snap.after.B);
  check('fixed:不正値は拒否し状態不変', [PRED.fixed.invalid, PRED.fixed.after], [f.snap.invalid, f.snap.afterInvalid]);
  check('fixed:例外なし', [], f.errors);
  check('fixed:結果を画面に表示', true, f.screen);
  const sf = await cycle('southFirst', ['fixed/checkB.mjs']);
  check('fixed:south.mjsを先にimportしても3/6/9', PRED.southFirst, sf.snap.southFirst);
  check('fixed:south先でも例外なし', [], sf.errors);
  const ln = await cycle('letNorthFirst', ['letalt/entryNorthFirst.mjs']);
  check('let案:north先なら9', PRED.letNorthFirst, ln.snap.letNorthFirst);
  const ls = await cycle('letSouthFirst', ['letalt/entrySouthFirst.mjs']);
  check('let案:south先ではTDZでReferenceError（不採用理由）', PRED.letSouthFirstError, ls.errors.map((e) => e.split(':')[0])[0]);

  // ---- top-level await：静的 import ----
  {
    const page = await browser.newPage(); const t0 = Date.now();
    await page.goto(base + 'static.html'); await sleep(300);
    const before = await page.eval(TR);
    check('static:解放前 dependent未評価・freeは評価済み', PRED.staticBefore, before);
    await page.click('#refresh');
    check('static:画面に状態pending', 'pending', await page.eval("document.getElementById('state').textContent"));
    await page.click('#open');
    const after = await waitFor(page, `${TR}.then(t=>t.includes('dependent:eval value=21')&&t)`);
    check('static:解放後 ready完了→dependent評価（value=21）', PRED.staticAfterOpen, after);
    check('static:画面表示に反映', true, await waitFor(page, "document.getElementById('trace').textContent.includes('dependent:eval value=21')"));
    check('static:エラーなし', [], await page.eval('window.__errors'));
    data.staticFetch = server.since(t0).filter((e) => e.path.startsWith('/q04/')).map((e) => [e.t - t0, e.path]);
    await page.close();
  }
  {
    const page = await browser.newPage();
    await page.goto(base + 'static.html'); await sleep(300);
    await page.click('#fail'); await sleep(200);
    const tr = await page.eval(TR);
    check('static:拒否 dependent未評価', false, tr.some((x) => x.startsWith('dependent')));
    check('static:拒否 ready:done なし', false, tr.includes('ready:done'));
    check('static:拒否はモジュールスクリプトのエラーとして報告', ['gate-rejected'], await page.eval('window.__errors'));
    await page.close();
  }
  // ---- dynamic import 2回 ----
  // 同一URLへの並行 dynamic import 2件の確定順序は仕様で保証されない（HostLoadImportedModule の完了通知順はホスト依存）。
  // 初回試験は順序まで比較していたため試験側の誤り。集合として比較し、実際の順序は記録だけする。
  const norm = (r) => r.map(([i, x]) => [i, x]).sort((a, b) => a[0] - b[0]);
  const dyn = async (steps) => {
    const page = await browser.newPage();
    await page.goto(base + 'dynamic.html'); await sleep(200);
    const snaps = [];
    for (const s of steps) { await page.click('#' + s); await sleep(150); snaps.push(await page.eval("import('/q04/ready/controller.mjs').then(m=>m.summary())")); }
    const extra = await page.eval("import('/q04/ready/dependent.mjs').then(()=> 'fulfilled', e => 'rejected:'+e.message)");
    const errors = await page.eval('window.__errors');
    await page.close(); return { snaps, extra, errors };
  };
  {
    const d = await dyn(['import2', 'open']);
    // 初回予測 ['gate:eval','free:eval','opener:eval',…] は誤り：dynamic.html では gate.mjs を import するのは3番目の opener.mjs だけ。
    // module script は文書順に評価されるため free:eval → gate:eval → opener:eval が仕様どおりの順序（修正後の理解）。
    check('dyn:解放前 2回とも未確定・ready開始済み', [[], ['free:eval', 'gate:eval', 'opener:eval', 'import:requested', 'ready:start']], [d.snaps[0].results, d.snaps[0].trace]);
    check('dyn:解放後 両方fulfilled・同一名前空間・評価1回', [[[1, 'fulfilled'], [2, 'fulfilled']], true, 21, 1],
      [norm(d.snaps[1].results), d.snaps[1].sameNamespace, d.snaps[1].seen, d.snaps[1].trace.filter((x) => x.startsWith('dependent:eval')).length]);
    check('dyn:3回目のimportも同じ結果', 'fulfilled', d.extra);
    check('dyn:エラーなし', [], d.errors);
    data.dynOpenAfter = d;
  }
  {
    const d = await dyn(['open', 'import2']);
    check('dyn:解放済みゲートならimportだけで完了', [[[1, 'fulfilled'], [2, 'fulfilled']], true],
      [norm(d.snaps[1].results), d.snaps[1].trace.includes('dependent:eval value=21')]);
    data.dynOpenBefore = d;
  }
  {
    const d = await dyn(['import2', 'fail']);
    check('dyn:拒否 両方rejected・同一エラー', [[[1, 'rejected:gate-rejected'], [2, 'rejected:gate-rejected']], true], [norm(d.snaps[1].results), d.snaps[1].sameError]);
    check('dyn:拒否 dependent未評価', false, d.snaps[1].trace.some((x) => x.startsWith('dependent')));
    check('dyn:拒否後の再importも同じエラー（評価エラーはキャッシュ）', 'rejected:gate-rejected', d.extra);
    check('dyn:未処理拒否なし（両方に拒否処理）', [], d.errors);
    data.dynFail = d;
  }
  return data;
}
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・cycle.html?entry=…：指定したモジュールを順序付きで読み込み、console 出力・未捕捉例外・各 importer の snapshot を画面に表示する。ケースごとに新しいブラウザーコンテキストを使う（モジュールマップが独立する）。
 ・entry=orig/main.mjs
 ・entry=var/main.mjs
 ・entry=fixed/main.mjs と entry=fixed/check.mjs
 ・entry=fixed/checkB.mjs
 ・entry=letalt/entryNorthFirst.mjs
 ・entry=letalt/entrySouthFirst.mjs
・static.html：読み込み後に「再表示」で状態（pending）を確認し、「ゲート解放」または「ゲート拒否」をクリックする。
・dynamic.html：「dependent を2回 import」と「ゲート解放」または「ゲート拒否」の順番を変えた3ケース。
・Node の補助検証：node q04/orig/main.mjs、node q04/var/main.mjs、node q04/fixed/main.mjs ほか。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 元コード（TDZ） | ReferenceError、出力なし | ReferenceError: Cannot access 'north' before initialization（Edge・Chrome・Node） | 合格 |
| var 置換版 | NaN を出力、例外なし | NaN（3環境） | 合格 |
| 修正版 main | 9 | 9（3環境） | 合格 |
| 2つの別 importer（初期値） | A・B とも 3／6／9 | 一致 | 合格 |
| setNorth(5) 後の live binding | A・B とも 5／10／15。不正値 NaN は TypeError で状態不変 | 一致 | 合格 |
| south 先の評価順 | 3／6／9 | 一致（Node でも 3 6 9 → 5 10 15） | 合格 |
| let 案（比較） | north 先は 9、south 先は ReferenceError | 一致 | 合格 |
| 静的 import：解放前 | gate:eval, ready:start, free:eval, opener:eval（dependent 未評価） | 一致 | 合格 |
| 静的 import：解放後 | …, gate:open, ready:done, dependent:eval value=21（画面にも反映） | 一致 | 合格 |
| 静的 import：拒否 | dependent 未評価、ready:done なし、評価エラーは gate-rejected で報告 | 一致 | 合格 |
| dynamic 2回：解放後 | 両方 fulfilled、同一名前空間、評価1回、3回目も fulfilled | 一致 | 合格 |
| dynamic：解放済みで import | 両方 fulfilled | 一致 | 合格 |
| dynamic：拒否 | 両方 rejected・同一エラー、再 import も同じエラー、未処理拒否なし | 一致 | 合格 |
| 取得順（非保証の実例） | 保証なし（記録のみ） | Edge：dependent→opener→free、Chrome：dependent→free→opener（評価順は両方とも文書順） | 記録 |
| 自動判定の合計 | Edge・Chrome 33 | 最終：Edge 33/33、Chrome 33/33（初回：Edge 32/33、Chrome 30/33） | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：全モジュールとも node --check 成功。ビルドなし。
・各ページとも起動に成功し、結果を画面に表示できた。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:16Z に最終実行。Edge 33/33、Chrome 33/33。
・Node の補助検証：orig は ReferenceError、var は NaN、fixed は 9。south を先に import すると 3 6 9 → setNorth(5) で 5 10 15。letalt を south から import すると ReferenceError（Cannot access 'south' before initialization）。

【不具合・修正内容・再テスト・回帰検証】
・予測の誤り（初回予測は消さずに記録する）
 dynamic.html の解放前 trace を「gate:eval, free:eval, opener:eval…」と予測したが、実測は「free:eval, gate:eval, opener:eval…」だった。
 原因：dynamic.html で gate.mjs を import するのは、3番目の opener.mjs だけである。module script は文書順に評価されるので、free.mjs の方が先に評価される。static.html では dependent.mjs の依存として gate が先に評価されるため、2つのページを混同していた。
 修正後の理解に基づいて期待値を更新した。仕様上の根拠は、文書順の評価と、gate を最初に要求するモジュールの位置である。
・試験側の誤り
 同一 URL の dynamic import 2件の確定順序（1→2）まで比較していた。Chrome では 2→1 の順で確定した（初回は「解放済み」と「拒否」の2ケース。最終実行では「解放済み」のケースで Chrome 2→1、Edge 1→2）。
 この順序は HostLoadImportedModule の完了通知の順でホスト依存であり、仕様で保証されない。初回の試験は、保証のない順序を断定していた。
 修正：結果を ID 順に並べて集合として比較し、実際の順序は data に記録するだけにした。製品コードの変更はなし。
・回帰：修正後に Q04 だけを両ブラウザーで再実行し、33/33 を確認した。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・モジュールの取得順はネットワークとキャッシュ次第で、毎回変わり得る（記録した値は1回分の実例）。評価順は仕様で決まる。

【自己評価（最終採点ではない）】
8.5／10。予測の誤り1件、保証のない順序を試験で断定していた試験設計の誤り、Firefox 未検証の分を減点した。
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
元コード runBad の不具合：
・依存関係と同時実行数を無視し、全ジョブを一度に起動する（実測：B←A でも A・B が同時に起動）。
・1件でも拒否されると Promise.all 全体が拒否され、他の結果が失われる。
・依存先が失敗しても後続の skip が判定されない。
・中断（signal）に対応しておらず、run に signal を渡さない。
・不正なグラフ（循環・未知依存・重複）を検査しない。
影響：順序違反、過負荷、結果の喪失、停止できない処理。

【実行前の予測と処理順・状態遷移】
必須シナリオ（A,B 独立、C←A、D←A/B、E←C、limit=2）：
・開始時、入力順で ready な A・B を起動する（同期的に起動済み）。
・B の完了時：C は A 待ち、D は A 待ち → 新規起動なし。
・A の完了時：C・D が ready → 入力順で C・D を起動（実行中 2）。
・C の失敗時：E を即時に skipped とし、新規起動なし。D の完了で終了。
・結果（入力順）：A fulfilled、B fulfilled、C rejected、D fulfilled、E skipped
その他：
・空集合 → []。
・1000件の直列 DAG：peak active は 1、各ジョブの起動は1回。
・不正入力（ID 重複・循環・自己依存・未知依存・重複依存・limit 不正）：1件も起動せず、GraphValidationError で reject。複数の不正は全件を列挙する。
・同期 throw → rejected、依存先は skipped。
・開始前 abort → 全件 cancelled、起動0件。
・実行中 abort
 未開始は即時 cancelled、実行中には内部 signal が中断として伝わる。実行中ジョブの実際の確定を待ってから cancelled とし、それまで runGraph は未確定。abort 前に確定済みの B は fulfilled のまま。
・同一 checkpoint 内の完了と abort：問題文が「確定済み」の基準時点を定義していないため、「スケジューラーが当該ジョブの確定反応を処理した時点」を基準とした。
 ・resolve → 同期的に abort：abort イベントの方が先に処理されるので A は cancelled（反応の処理前）。
 ・resolve → queueMicrotask(abort)：反応の処理が先で A は fulfilled を維持。B は起動された直後に abort され、協調終了の後に cancelled。

【仕様根拠・設計方針・計算量】
仕様根拠：
・ECMA-262 2027 ドラフト（2026-12-19 確認）27.5.5.4.1 PerformPromiseThen ／ 27.5.2.1 NewPromiseReactionJob：確定の反応は microtask として後から処理される。「確定」と「スケジューラーが観測した確定」の間に時差がある。
・DOM Living Standard の AbortSignal：abort() は同期的に abort イベントを発火する。{ once:true } と removeEventListener で listener を残さない（節名のみ）。
設計：
・検査（O(V+E)）：配列であること、各 job の形、ID 重複、依存の型、重複依存、未知依存、limit（1以上の safe integer）、signal の型を確認する。循環は Kahn 法で検出する（自己依存も循環）。不正があれば issues を全件持つ GraphValidationError で reject し、何も起動しない。
・状態：pending → running → fulfilled／rejected／cancelled、または pending → skipped／cancelled。settle は running のときだけ受け付け、二重確定と二重起動を防ぐ。
・選択：ready なジョブを、入力 index の最小ヒープに入れる。既存の ready と新規の ready を合わせて、入力順で選ぶ（1回 O(log n)）。
・実行中の数：active。起動時に +1、反応の処理時に -1。limit 以下に保つ。
・失敗の伝播：rejected になったら、pending の子孫を深さ優先で skipped にする（合計 O(V+E)）。
・run の呼び出し：try で同期 throw を拒否に変換し、Promise.resolve で同化する。各 run には内部 AbortController の signal を渡す。
・外部 abort：
 ・aborted を立て、pending を cancelled にする。
 ・internal.abort(reason) で実行中へ伝播する。
 ・実行中は実際の確定を待ってから cancelled とする。強制停止は偽装しない。
 ・abort 後は新規起動しない。
 ・run 内で同期的に abort された場合（再入）も、pump の while 条件で止まる。
・終了：active=0 かつ起動可能なジョブがない時点で、結果を入力順に resolve する。external signal の listener を removeEventListener で解除する（once と併用）。
・計算量：時間 O((V+E) + V log V)、メモリ O(V+E)。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q05：修正版・新規実装のJavaScript全文をここに記入
// Q05 製品コード（★★FREYJA 独自実装）：runGraph（非同期DAGスケジューラ）

// 元コード（比較用）
export async function runBad(jobs) {
  return Promise.all(jobs.map(job => job.run()));
}

export class GraphValidationError extends Error {
  constructor(issues) {
    super("runGraph: 不正な入力 " + issues.map((i) => i.code).join(","));
    this.name = "GraphValidationError";
    this.issues = issues;
  }
}

// 入力順（index）で最小のものを取り出す二分ヒープ
class MinHeap {
  #a = [];
  get size() { return this.#a.length; }
  push(v) { const a = this.#a; a.push(v); let i = a.length - 1; while (i > 0) { const p = (i - 1) >> 1; if (a[p] <= a[i]) break; [a[p], a[i]] = [a[i], a[p]]; i = p; } }
  pop() {
    const a = this.#a; const top = a[0]; const last = a.pop();
    if (a.length) { a[0] = last; let i = 0; for (;;) { const l = 2 * i + 1, r = l + 1; let m = i; if (l < a.length && a[l] < a[m]) m = l; if (r < a.length && a[r] < a[m]) m = r; if (m === i) break; [a[m], a[i]] = [a[i], a[m]]; i = m; } }
    return top;
  }
}

// 開始前の全検査（不正なら issues を返す）。計算量 O(V+E)
function validate(jobs, limit, signal) {
  const issues = [];
  if (!Array.isArray(jobs)) return [{ code: "jobs-not-array" }];
  if (!(Number.isSafeInteger(limit) && limit >= 1)) issues.push({ code: "invalid-limit", limit: String(limit) });
  if (signal !== undefined && !(typeof AbortSignal === "function" && signal instanceof AbortSignal)) issues.push({ code: "invalid-signal" });
  const index = new Map();
  jobs.forEach((job, i) => {
    if (job === null || typeof job !== "object") { issues.push({ code: "invalid-job", index: i }); return; }
    if (typeof job.id !== "string") issues.push({ code: "invalid-id", index: i });
    else if (index.has(job.id)) issues.push({ code: "duplicate-id", id: job.id });
    else index.set(job.id, i);
    if (typeof job.run !== "function") issues.push({ code: "invalid-run", index: i });
    if (!Array.isArray(job.deps) || job.deps.some((d) => typeof d !== "string")) issues.push({ code: "invalid-deps", index: i });
  });
  if (issues.some((x) => x.code === "invalid-job" || x.code === "invalid-deps" || x.code === "invalid-id")) return issues;
  jobs.forEach((job) => {
    const seen = new Set();
    for (const d of job.deps) {
      if (seen.has(d)) issues.push({ code: "duplicate-dep", id: job.id, dep: d });
      seen.add(d);
      if (!index.has(d)) issues.push({ code: "unknown-dep", id: job.id, dep: d });
    }
  });
  if (!issues.some((x) => x.code === "unknown-dep" || x.code === "duplicate-id")) {
    // Kahn 法で循環検出（自己依存も循環）
    const indeg = jobs.map((j) => new Set(j.deps).size);
    const out = jobs.map(() => []);
    jobs.forEach((j, i) => { for (const d of new Set(j.deps)) out[index.get(d)].push(i); });
    const q = []; indeg.forEach((n, i) => { if (n === 0) q.push(i); });
    let visited = 0;
    for (let h = 0; h < q.length; h++) { visited++; for (const t of out[q[h]]) if (--indeg[t] === 0) q.push(t); }
    if (visited !== jobs.length) issues.push({ code: "cycle", ids: jobs.filter((_, i) => indeg[i] > 0).map((j) => j.id) });
  }
  return issues;
}

export function runGraph(jobs, { limit, signal } = {}) {
  return new Promise((resolve, reject) => {
    const issues = validate(jobs, limit, signal);
    if (issues.length) { reject(new GraphValidationError(issues)); return; } // 1件も起動しない
    const n = jobs.length;
    const index = new Map(jobs.map((j, i) => [j.id, i]));
    const deps = jobs.map((j) => [...new Set(j.deps)].map((d) => index.get(d)));
    const dependents = jobs.map(() => []);
    deps.forEach((ds, i) => { for (const d of ds) dependents[d].push(i); });
    const waiting = deps.map((ds) => ds.length);   // 未履行の依存数
    const state = new Array(n).fill("pending");     // pending → running → fulfilled/rejected/cancelled、または pending → skipped/cancelled
    const results = new Array(n);
    const ready = new MinHeap();
    const internal = new AbortController();        // 実行中ジョブへ渡す内部 signal
    let active = 0, aborted = false, done = false, abortReason;

    const finishIfIdle = () => {
      if (done || active > 0) return;
      if (!aborted && ready.size > 0) return;
      done = true;
      if (signal) signal.removeEventListener("abort", onAbort); // listener を残さない
      resolve(results.map((r, i) => r ?? { id: jobs[i].id, status: "cancelled", reason: abortReason }));
    };
    const skipDescendants = (from) => {
      const stack = [...dependents[from]];
      while (stack.length) {
        const t = stack.pop();
        if (state[t] !== "pending") continue;
        state[t] = "skipped"; results[t] = { id: jobs[t].id, status: "skipped" };
        stack.push(...dependents[t]);
      }
    };
    const settle = (i, ok, payload) => {
      if (state[i] !== "running") return; // 二重確定の防止
      active--;
      if (aborted) { state[i] = "cancelled"; results[i] = { id: jobs[i].id, status: "cancelled", reason: abortReason }; }
      else if (ok) {
        state[i] = "fulfilled"; results[i] = { id: jobs[i].id, status: "fulfilled", value: payload };
        for (const t of dependents[i]) if (--waiting[t] === 0 && state[t] === "pending") ready.push(t);
      } else {
        state[i] = "rejected"; results[i] = { id: jobs[i].id, status: "rejected", reason: payload };
        skipDescendants(i);
      }
      pump();
    };
    const start = (i) => {
      state[i] = "running"; active++;
      let p;
      try { p = Promise.resolve(jobs[i].run(internal.signal)); } // 同期 throw も rejected として扱う
      catch (e) { p = Promise.reject(e); }
      p.then((v) => settle(i, true, v), (e) => settle(i, false, e));
    };
    function pump() {
      while (!aborted && active < limit && ready.size > 0) {
        const i = ready.pop();
        if (state[i] === "pending") start(i);
      }
      finishIfIdle();
    }
    function onAbort() {
      if (aborted || done) return;
      aborted = true; abortReason = signal.reason;
      for (let i = 0; i < n; i++) if (state[i] === "pending") { state[i] = "cancelled"; results[i] = { id: jobs[i].id, status: "cancelled", reason: abortReason }; }
      internal.abort(abortReason); // 実行中ジョブへ伝播（実際の確定を待ってから cancelled にする）
      finishIfIdle();
    }
    if (signal) {
      if (signal.aborted) { onAbort(); return; } // 開始前 abort：1件も起動しない
      signal.addEventListener("abort", onAbort, { once: true });
    }
    waiting.forEach((w, i) => { if (w === 0) ready.push(i); });
    pump();
  });
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q05：実行用HTML全文をここに記入 -->
<!-- ファイル：q05/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q05 最小テスト画面：runGraph</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q05 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q05" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイル】
・q05/solution.mjs：上の実装と同じ（元コード runBad を含む）。
・共通ハーネス：Q01 の回答欄3と同じ。
```

#### 4. テストコード・再現手順

```javascript
// Q05：テストコード全文をここに記入
// ===== ファイル：q05/cases.mjs =====
// Q05 テストコード（★★FREYJA 自作）。deferred で進行を制御し、時刻には依存しない。
"use strict";
import { runGraph, runBad } from "./solution.mjs";
import { deferred, drain, rng } from "../lib/tiny.mjs";

// テスト用ジョブ群：run の呼び出しを記録し、確定はテストが行う
function rig(spec) {
  const log = { starts: [], settledByTest: 0, maxConcurrent: 0, signals: {}, startCounts: {} };
  const ds = {};
  const jobs = spec.map(([id, deps, mode]) => ({
    id, deps,
    run(signal) {
      log.starts.push(id);
      log.startCounts[id] = (log.startCounts[id] || 0) + 1;
      log.signals[id] = signal;
      log.maxConcurrent = Math.max(log.maxConcurrent, log.starts.length - log.settledByTest);
      if (mode === "sync-throw") throw new Error(id + "-sync");
      if (mode === "value") return id + "-v";
      ds[id] = deferred();
      return ds[id].promise;
    },
  }));
  const ok = (id, v = id + "-ok") => { log.settledByTest++; ds[id].resolve(v); };
  const ng = (id) => { log.settledByTest++; ds[id].reject(new Error(id + "-ng")); };
  return { jobs, log, ok, ng, ds };
}
const brief = (rs) => rs.map((r) => r.id + ":" + r.status + (r.status === "fulfilled" ? "=" + String(r.value) : r.status === "rejected" ? "=" + (r.reason && r.reason.message) : ""));
async function stateOf(p) { let s = "pending"; p.then((v) => { s = { v }; }, (e) => { s = { e: e.name + ":" + (e.issues ? e.issues.map((i) => i.code).sort().join(",") : e.message) }; }); await drain(40); return s; }
// abort listener の追加・削除を数える（テスト専用の計測）
function countingSignal(ctrl) {
  const s = ctrl.signal; const c = { add: 0, remove: 0 };
  const add = s.addEventListener.bind(s), rem = s.removeEventListener.bind(s);
  s.addEventListener = (...a) => { if (a[0] === "abort") c.add++; return add(...a); };
  s.removeEventListener = (...a) => { if (a[0] === "abort") c.remove++; return rem(...a); };
  return { signal: s, c };
}

export async function runAll(T) {
  // ---- 必須シナリオ：A,B 独立、C←A、D←A/B、E←C、limit=2 ----
  {
    const r = rig([["A", []], ["B", []], ["C", ["A"]], ["D", ["A", "B"]], ["E", ["C"]]]);
    const ctrl = new AbortController(); const { signal, c } = countingSignal(ctrl);
    const p = runGraph(r.jobs, { limit: 2, signal });
    T.check("main:開始時 A,B を起動", ["A", "B"], r.log.starts);
    r.ok("B"); await drain();
    T.check("main:B完了時は新規開始なし", ["A", "B"], r.log.starts);
    r.ok("A"); await drain();
    T.check("main:A完了後 C,D を開始", ["A", "B", "C", "D"], r.log.starts);
    r.ng("C"); await drain();
    T.check("main:C失敗後も新規開始なし（Eはskipped）", ["A", "B", "C", "D"], r.log.starts);
    T.check("main:D完了前は未確定", "pending", await stateOf(p));
    r.ok("D");
    const res = await p;
    T.check("main:最終結果（入力順）", ["A:fulfilled=A-ok", "B:fulfilled=B-ok", "C:rejected=C-ng", "D:fulfilled=D-ok", "E:skipped"], brief(res));
    T.check("main:結果の形", [{ id: "E", status: "skipped" }, ["id", "status", "value"]], [res[4], Object.keys(res[0])]);
    T.check("main:同時実行の最大は2", 2, r.log.maxConcurrent);
    T.check("main:各ジョブ起動1回", { A: 1, B: 1, C: 1, D: 1 }, r.log.startCounts);
    T.check("main:abort listener を解除", { add: 1, remove: 1 }, c);
  }
  // ---- 空集合・limit=1/3 ----
  T.check("empty:空集合", [], await runGraph([], { limit: 1 }));
  for (const limit of [1, 3]) {
    const r = rig([["A", []], ["B", []], ["C", ["A"]], ["D", ["A", "B"]], ["E", ["C"]]]);
    const p = runGraph(r.jobs, { limit });
    const order = [];
    for (let step = 0; step < 10 && r.log.starts.length > order.length; step++) {
      // 起動済みで未確定のうち最も早く起動したものを確定させる
      const id = r.log.starts[order.length]; order.push(id); r.ok(id); await drain();
    }
    const res = await p;
    T.check(`limit${limit}:起動順`, limit === 1 ? ["A", "B", "C", "D", "E"] : ["A", "B", "C", "D", "E"], r.log.starts);
    // 初版の期待値（limit=3 で最大3）は誤り：このDAGは A,B の次に同時に実行可能な幅が2しかないため最大2が正しい。
    T.check(`limit${limit}:最大同時実行（DAGの幅で上限2）`, limit === 1 ? 1 : 2, r.log.maxConcurrent);
    T.check(`limit${limit}:全fulfilled`, ["fulfilled"], [...new Set(res.map((x) => x.status))]);
  }
  for (const limit of [1, 3]) { // 独立5件：limit で同時実行数が抑えられることを確認
    const r = rig([["X0", []], ["X1", []], ["X2", []], ["X3", []], ["X4", []]]);
    const p = runGraph(r.jobs, { limit });
    T.check(`width5 limit${limit}:開始時の起動数`, limit, r.log.starts.length);
    for (let k = 0; k < 5; k++) { r.ok(r.log.starts[k]); await drain(); }
    await p;
    T.check(`width5 limit${limit}:最大同時実行=limit・起動は入力順`, [limit, ["X0", "X1", "X2", "X3", "X4"]], [r.log.maxConcurrent, r.log.starts]);
  }
  { // limit=3 の詳細：開始時は A,B のみ（C,D,E は依存待ち）、A 完了で C,D、C 完了で E
    const r = rig([["A", []], ["B", []], ["C", ["A"]], ["D", ["A", "B"]], ["E", ["C"]]]);
    const p = runGraph(r.jobs, { limit: 3 });
    T.check("limit3:開始時", ["A", "B"], r.log.starts);
    r.ok("A"); await drain(); T.check("limit3:A後 C のみ（DはB待ち）", ["A", "B", "C"], r.log.starts);
    r.ok("B"); await drain(); T.check("limit3:B後 D", ["A", "B", "C", "D"], r.log.starts);
    r.ok("C"); r.ok("D"); await drain(); T.check("limit3:C後 E", ["A", "B", "C", "D", "E"], r.log.starts);
    r.ok("E"); await p;
  }
  // ---- 1000件の直列DAG ----
  {
    const N = 1000; let active = 0, peak = 0; const starts = new Map();
    const jobs = Array.from({ length: N }, (_, i) => ({ id: "j" + i, deps: i ? ["j" + (i - 1)] : [], run: async () => { starts.set(i, (starts.get(i) || 0) + 1); active++; peak = Math.max(peak, active); await null; active--; return i; } }));
    const res = await runGraph(jobs, { limit: 4 });
    T.check("chain1000:全fulfilled・値と順序", [N, true], [res.filter((x) => x.status === "fulfilled").length, res.every((x, i) => x.value === i && x.id === "j" + i)]);
    T.check("chain1000:peak active=1・各1回起動", [1, N, true], [peak, starts.size, [...starts.values()].every((v) => v === 1)]);
  }
  // ---- 入力検査（1件も起動しない）----
  const invalid = async (name, jobsSpec, opts, codes) => {
    const r = rig(jobsSpec);
    const s = await stateOf(runGraph(r.jobs, opts));
    T.check(`invalid:${name}`, [{ e: "GraphValidationError:" + codes }, []], [s, r.log.starts]);
  };
  await invalid("ID重複", [["A", []], ["A", []]], { limit: 1 }, "duplicate-id");
  await invalid("循環", [["A", ["B"]], ["B", ["A"]], ["C", []]], { limit: 2 }, "cycle");
  await invalid("自己依存", [["A", ["A"]]], { limit: 2 }, "cycle");
  await invalid("未知依存", [["A", ["Z"]]], { limit: 2 }, "unknown-dep");
  await invalid("重複依存", [["A", []], ["B", ["A", "A"]]], { limit: 2 }, "duplicate-dep");
  for (const lim of [0, -1, 1.5, NaN, undefined, "2", Infinity]) await invalid("limit=" + String(lim), [["A", []]], { limit: lim }, "invalid-limit");
  await invalid("複数の不正を全検査", [["A", ["Z"]], ["A", []], ["B", ["A", "A"]]], { limit: 0 }, "duplicate-dep,duplicate-id,invalid-limit,unknown-dep");
  { // 不正入力では abort 済みでも検査が優先
    const c = new AbortController(); c.abort();
    const s = await stateOf(runGraph([{ id: "A", deps: ["A"], run() {} }], { limit: 1, signal: c.signal }));
    T.check("invalid:abort済みでも不正ならreject", { e: "GraphValidationError:cycle" }, s);
  }
  // ---- 同期 throw ----
  {
    const r = rig([["A", [], "sync-throw"], ["B", ["A"]], ["C", [], "value"]]);
    const res = await runGraph(r.jobs, { limit: 2 });
    T.check("syncThrow:rejected・依存はskipped", ["A:rejected=A-sync", "B:skipped", "C:fulfilled=C-v"], brief(res));
  }
  // ---- 開始前 abort ----
  {
    const r = rig([["A", []], ["B", ["A"]]]);
    const ctrl = new AbortController(); ctrl.abort(new Error("stop"));
    const res = await runGraph(r.jobs, { limit: 2, signal: ctrl.signal });
    T.check("preAbort:全cancelled・起動0件", [["A:cancelled", "B:cancelled"], [], "stop"], [brief(res), r.log.starts, res[0].reason.message]);
  }
  // ---- 実行中 abort ----
  {
    const r = rig([["A", []], ["B", []], ["C", ["A"]], ["D", []]]);
    const ctrl = new AbortController(); const { signal, c } = countingSignal(ctrl);
    const p = runGraph(r.jobs, { limit: 2, signal });
    r.ok("B"); await drain(); // B は abort 前に確定済み → 維持。D が起動
    T.check("midAbort:B完了後 D 起動", ["A", "B", "D"], r.log.starts);
    ctrl.abort(new Error("halt"));
    T.check("midAbort:内部signalへ伝播", [true, true, "halt"], [r.log.signals.A.aborted, r.log.signals.D.aborted, r.log.signals.A.reason.message]);
    await drain();
    T.check("midAbort:実行中の確定を待つ（未確定）", "pending", await stateOf(p));
    T.check("midAbort:abort後は新規起動なし", ["A", "B", "D"], r.log.starts);
    r.ok("A"); r.ng("D");
    const res = await p;
    T.check("midAbort:結果", ["A:cancelled", "B:fulfilled=B-ok", "C:cancelled", "D:cancelled"], brief(res));
    T.check("midAbort:listener解除", { add: 1, remove: 1 }, c);
  }
  // ---- 同一 checkpoint 内の完了と abort（確定の基準＝スケジューラーが反応を処理した時点）----
  {
    const r = rig([["A", []], ["B", ["A"]]]);
    const ctrl = new AbortController();
    const p = runGraph(r.jobs, { limit: 1, signal: ctrl.signal });
    r.ok("A"); ctrl.abort(); // resolve と abort を同期的に連続実行：abort イベントが先に処理される
    T.check("sameTick:resolve→同期abort ではA=cancelled", ["A:cancelled", "B:cancelled"], brief(await p));
    const r2 = rig([["A", []], ["B", ["A"]]]);
    const ctrl2 = new AbortController();
    const p2 = runGraph(r2.jobs, { limit: 1, signal: ctrl2.signal });
    r2.ok("A"); queueMicrotask(() => ctrl2.abort()); // 同じ checkpoint 内だが反応処理の後に abort
    await drain();
    // B は abort 時点で実行中。入力契約どおり協調的に終了させる（テストの初版はここで B を終了させておらず待機が続いた＝試験側の不具合）
    T.check("sameTick:Bの内部signalはabort済み", true, r2.log.signals.B.aborted);
    r2.ng("B");
    const res2 = await p2;
    T.check("sameTick:resolve→microtaskでabort ではA維持・Bは起動後cancelled", [["A:fulfilled=A-ok", "B:cancelled"], ["A", "B"]], [brief(res2), r2.log.starts]);
  }
  { // run 内で同期的に abort（再入）
    const ctrl = new AbortController(); const starts = [];
    const jobs = [{ id: "A", deps: [], run: () => { starts.push("A"); ctrl.abort(); return 1; } }, { id: "B", deps: [], run: () => { starts.push("B"); return 2; } }];
    const res = await runGraph(jobs, { limit: 2, signal: ctrl.signal });
    T.check("reentrant:run内abortで後続起動なし", [["A"], ["A:cancelled", "B:cancelled"]], [starts, brief(res)]);
  }
  // ---- 元コードとの差 ----
  {
    const r = rig([["A", []], ["B", ["A"]]]);
    const p = runBad(r.jobs);
    T.check("bad:依存を無視して全件同時起動", ["A", "B"], r.log.starts);
    r.ng("A"); r.ok("B");
    T.check("bad:1件の失敗で全体reject（結果を失う）", { e: "Error:A-ng" }, await stateOf(p));
  }
  // ---- 固定seedのランダムDAG × 独立オラクル ----
  {
    let mismatches = 0, cases = 0, peakViol = 0, orderViol = 0;
    for (let seed = 1; seed <= 60; seed++) {
      const rand = rng(seed); const n = 3 + Math.floor(rand() * 10); const limit = 1 + Math.floor(rand() * 3);
      const spec = []; const fail = new Set();
      for (let i = 0; i < n; i++) {
        const deps = []; for (let j = 0; j < i; j++) if (rand() < 0.25) deps.push("n" + j);
        spec.push(["n" + i, deps]); if (rand() < 0.2) fail.add("n" + i);
      }
      const r = rig(spec);
      const p = runGraph(r.jobs, { limit });
      // 独立モデル：fulfilled 集合・実行中集合から、次に起動されるべきジョブ（入力順で最小の ready）を計算
      const model = { done: new Map(), running: [], started: [] };
      const isReady = (i) => !model.started.includes("n" + i) && spec[i][1].every((d) => model.done.get(d) === "fulfilled");
      const blocked = (i) => spec[i][1].some((d) => model.done.get(d) === "rejected" || model.done.get(d) === "skipped");
      const refill = () => {
        let changed = true;
        while (changed) { changed = false; for (let i = 0; i < n; i++) { const id = "n" + i; if (!model.done.has(id) && !model.started.includes(id) && blocked(i)) { model.done.set(id, "skipped"); changed = true; } } }
        for (let i = 0; i < n && model.running.length < limit; i++) if (!model.done.has("n" + i) && isReady(i)) { model.started.push("n" + i); model.running.push("n" + i); }
      };
      refill();
      let guard = 0;
      while (model.running.length && guard++ < 100) {
        if (r.log.starts.join() !== model.started.join()) orderViol++;
        const pick = model.running.splice(Math.floor(rand() * model.running.length), 1)[0];
        if (fail.has(pick)) { r.ng(pick); model.done.set(pick, "rejected"); } else { r.ok(pick); model.done.set(pick, "fulfilled"); }
        await drain(); refill();
      }
      const res = await p; cases++;
      const expected = spec.map(([id]) => id + ":" + model.done.get(id));
      if (res.map((x) => x.id + ":" + x.status).join() !== expected.join()) mismatches++;
      if (r.log.maxConcurrent > limit) peakViol++;
      if (Object.values(r.log.startCounts).some((v) => v !== 1)) peakViol++;
    }
    T.check("random60:独立オラクルと最終状態一致・起動順一致・limit遵守・二重起動なし", [60, 0, 0, 0], [cases, mismatches, orderViol, peakViol]);
  }
}

// ===== ファイル：q05/test.mjs =====
// Q05 テスト駆動（テスト専用）：最小テスト画面を起動→実行ボタンをクリック→結果回収→消去→終了
import { shellTest } from '../lib/shell-test.mjs';
export const run = (ctx) => shellTest(ctx);
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・q05/page.html：「テスト実行」→ 結果表示 →「表示消去」→ 終了。
・試験は deferred で進行を制御し、microtask を一定段数流して判定する。時刻やタイマーには依存しない。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 必須シナリオ（limit=2） | 開始 A,B → B 完了で新規なし → A 完了で C,D → C 失敗で E skipped → 結果 A✓B✓C✗D✓E skip、最大同時2、各1回起動、listener の追加1・解除1 | 一致 | 合格 |
| 空集合 | [] | [] | 合格 |
| limit=1／3（同じ DAG） | 起動順 A,B,C,D,E。最大同時：limit1 で 1、limit3 で 2（DAG の幅による） | 一致（修正後の期待値。下記参照） | 合格 |
| 独立5件 × limit=1／3 | 開始時の起動数＝limit、最大同時＝limit、入力順 | 一致 | 合格 |
| 1000件の直列 DAG | 全 fulfilled・値と順序が一致、peak 1、各1回 | 一致 | 合格 |
| ID 重複・循環・自己依存・未知依存・重複依存・limit 不正7種・複数不正 | GraphValidationError、起動0件、issues 全件 | 一致 | 合格 |
| 同期 throw | rejected、依存先 skipped、他は fulfilled | 一致 | 合格 |
| 開始前 abort | 全 cancelled、起動0件、reason 保持 | 一致 | 合格 |
| 実行中 abort | 内部 signal が中断され reason 伝播、実行中の確定まで未確定、新規起動なし、B は維持、listener 解除 | 一致 | 合格 |
| 同一 checkpoint の完了と abort（2順序） | 同期 abort では A cancelled／microtask abort では A 維持・B cancelled | 一致 | 合格 |
| run 内の同期 abort（再入） | 後続を起動しない | 一致 | 合格 |
| 元コードとの差 | 依存を無視して同時起動、1件の失敗で全体 reject | 一致 | 合格 |
| 固定 seed のランダム DAG 60件 × 独立オラクル | 最終状態・起動順・limit 遵守・二重起動なし（違反0） | 60件、違反0 | 合格 |
| 自動判定の合計 | Edge・Chrome 59、Node 56 | 最終：Edge 59/59、Chrome 59/59、Node 56/56 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・テスト画面の起動、実行、表示、消去、終了が成功した。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:19Z に最終実行。Edge 59/59、Chrome 59/59、Node 56/56。

【不具合・修正内容・再テスト・回帰検証】
・試験側の不具合①
 「microtask で abort」のケースで、abort 時点で実行中になった B を、試験が終了させていなかった。入力契約（実行中ジョブは協調的に終了する）をテスト自身が守っておらず、runGraph の待機が続いた（Node が unsettled top-level await を警告）。
 修正：B の内部 signal が中断されたことを確認する項目を追加し、B を協調的に終了させた。製品コードの変更はなし。
・期待値の誤り②
 同じ DAG の limit=3 で「最大同時3」と予測したが、実測は 2。この DAG は、ある時点で同時に実行可能な数（幅）が最大2しかないため、2 が正しい。
 修正：期待値を 2 に直し、理由をテストコードにコメントで残した。limit=3 で3件が同時に動くことは、新たに追加した「独立5件」の試験で確認した。
・回帰：上記の修正後に Q05 だけを3環境で再実行し、全合格を確認した。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・「同一 checkpoint 内の完了と abort」の判定基準は、上記の定義による設計判断。問題文の意図が別の基準の場合は、settle 内の aborted 判定の位置で調整できる。

【自己評価（最終採点ではない）】
9.0／10。試験側の不具合1件と期待値の誤り1件、Firefox 未検証の分を減点した。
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
元コード badRead の不具合：
(1) new DataView(bytes.buffer) で、buffer の先頭から全体を見ている。subarray（byteOffset≠0）の入力では、別の位置を読む（実測：offset 3 の入力で seq・amount とも誤り）。
(2) getBigUint64(3) は既定で big-endian。仕様の little-endian と逆に読む。
(3) Number(...) で 2^53 を超える seq の精度が失われる（9007199254740993 → 9007199254740992）。
(4) 長さ・識別子・version・payload 長・XOR を検査しない。短い入力では、DataView の範囲外アクセスで RangeError になる。
(5) String.fromCharCode(...bytes.slice(17)) は、UTF-8 の各 byte を1文字（Latin-1）として扱う。文字化けするうえ、末尾の XOR byte まで文字列に含める（実測："氷🧊" が8文字になる）。不正な UTF-8 も検出しない。スプレッド引数が大きいと、引数の上限にも達し得る。
影響：誤った値を黙って返す、改ざん・破損を検出しない、入力によって例外になる。

【実行前の予測と処理順・状態遷移】
必須ベクター（seq=9007199254740993n、amount=-2147483648、payload="氷🧊"）。手計算した byte 列は次の通り。
・46 52：識別子
・01：version
・01 00 00 00 00 00 20 00：seq＝0x0020000000000001 を LE で
・80 00 00 00：amount を BE で
・00 07：payload 長 7
・E6 B0 B7 F0 9F A7 8A：「氷」U+6C37 は 3 byte、「🧊」U+1F9CA は 4 byte
・10：XOR＝0x10
・全長 25＝18＋7。UTF-16 長は 3 で、byte 長 7 とは異なる。
・XOR の手計算：
 46^52=14 → ^01=15 → ^01=14 → ^20=34 → ^80=B4 → ^07=B3
 → ^E6=55 → ^B0=E5 → ^B7=52 → ^F0=A2 → ^9F=3D → ^A7=9A → ^8A=10
境界と異常系：
・seq=0 と 2^64-1 は往復可能。2^64・-1n・Number・BigInt ラッパーは拒否。
・amount ±2^31 の境界は可、範囲外と非整数は拒否。
・先頭 BOM、NUL、結合文字、補助文字は、そのまま往復する（正規化しない）。
・65535 byte は可、65536 は拒否。3 byte 文字×21846 は、UTF-16 長 21846 でも byte 長 65538 なので拒否。
・全切断位置（0～24）は truncated。余剰1byte は trailing。1byte 破損はすべて検出。不正 UTF-8 は utf8 で拒否。
・amount=-0：int32 の整数として受け付ける。DataView は -0 を表現できないため、復号結果は +0 になる（往復で -0 は保存されない）。

【仕様根拠・設計方針・計算量】
仕様根拠：
・ECMA-262 2027 ドラフト（2026-12-19 確認）
 ・25.3.4.6 DataView.prototype.getBigUint64 ／ 25.3.4.12 getInt32：littleEndian 引数の既定は big-endian。範囲外の byteOffset は RangeError。
 ・DataView のコンストラクターは (buffer, byteOffset, byteLength) で、元の view の範囲に限定できる。
 ・21.1.2.6 Number.MAX_SAFE_INTEGER：Number が正確に表せる整数は ±(2^53-1) まで。
・WHATWG Encoding Standard（節名のみ）
 ・TextDecoder の fatal:true：UTF-8 decoder のエラーで例外にする。過長表現・サロゲートの符号化・U+10FFFF 超・孤立した継続 byte・途中で切れた列がエラーになる。
 ・ignoreBOM:true：先頭 U+FEFF を除去しない。
 ・TextEncoder は UTF-8 だけを出力する。孤立サロゲートは U+FFFD に置換されるため、事前に拒否が必要。
設計：
・encode の手順：型と範囲を検査 → 孤立サロゲートを自前で判定 → TextEncoder で符号化 → byte 長が 65535 以下か検査 → DataView で LE／BE を明示して書込み → XOR
・decode の手順：Uint8Array であること → 長さ 18 以上 → DataView(buffer, byteOffset, byteLength) → 識別子・version → payload 長から算出した全長と一致（不足は truncated、超過は trailing）→ XOR → UTF-8 を fatal・ignoreBOM で復号
・入力は書き換えない（読み取りと subarray だけを使う）。seq は BigInt のまま返す。
・XOR は誤り検出用であり、認証ではない。鍵がないので、誰でも改ざん後に XOR を再計算できる。1 byte の誤りはすべて検出できる。同じビット位置の2箇所の反転など、偶数個の誤りは見逃すことがある。完全性と認証には、HMAC や署名が必要（今回の形式の範囲外）。
・計算量：O(n)。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q06：修正版・新規実装のJavaScript全文をここに記入
// Q06 製品コード（★★FREYJA 独自実装）：FrostFrame の encodeFrame / decodeFrame
// 形式：0-1 "FR"(0x46,0x52) / 2 version=1 / 3-10 uint64 seq（LE）/ 11-14 int32 amount（BE）/
//       15-16 uint16 payload byte length（BE）/ 17.. UTF-8 payload / 末尾1byte＝それ以前の全byteのXOR
//       全長 = 18 + payload byte 長。余剰 byte も拒否。

// 元コード（比較用）
export function badRead(bytes) {
  const view = new DataView(bytes.buffer);
  return {
    seq: Number(view.getBigUint64(3)),
    amount: view.getInt32(11),
    name: String.fromCharCode(...bytes.slice(17))
  };
}

export class FrameError extends Error {
  constructor(code, message) { super(message); this.name = "FrameError"; this.code = code; }
}
const MAGIC0 = 0x46, MAGIC1 = 0x52, VERSION = 1, HEADER = 17, MAX_PAYLOAD = 65535;
const U64_MAX = (1n << 64n) - 1n;
const encoder = new TextEncoder();
// fatal：不正列・過長表現・サロゲート符号化を例外にする。ignoreBOM：先頭 U+FEFF を除去せず保持する
const decoder = new TextDecoder("utf-8", { fatal: true, ignoreBOM: true });

function xorOf(bytes, end) { let x = 0; for (let i = 0; i < end; i++) x ^= bytes[i]; return x; }
// 孤立サロゲートの検出（String.prototype.isWellFormed が無い環境でも動く自前判定）
function isWellFormedString(s) {
  for (let i = 0; i < s.length; i++) {
    const c = s.charCodeAt(i);
    if (c >= 0xd800 && c <= 0xdbff) { const d = s.charCodeAt(i + 1); if (!(d >= 0xdc00 && d <= 0xdfff)) return false; i++; }
    else if (c >= 0xdc00 && c <= 0xdfff) return false;
  }
  return true;
}

export function encodeFrame({ seq, amount, payload }) {
  if (typeof seq !== "bigint") throw new FrameError("seq-type", "seq は BigInt のみ");
  if (seq < 0n || seq > U64_MAX) throw new FrameError("seq-range", "seq は 0..2^64-1");
  if (typeof amount !== "number" || !Number.isInteger(amount) || amount < -2147483648 || amount > 2147483647)
    throw new FrameError("amount", "amount は int32 の整数のみ");
  if (typeof payload !== "string") throw new FrameError("payload-type", "payload は文字列");
  if (!isWellFormedString(payload)) throw new FrameError("payload-surrogate", "孤立サロゲートを含む");
  const body = encoder.encode(payload); // UTF-16 長ではなく UTF-8 の byte 長で判定する
  if (body.length > MAX_PAYLOAD) throw new FrameError("payload-length", "payload は最大 65535 byte");
  const out = new Uint8Array(HEADER + body.length + 1);
  const view = new DataView(out.buffer);
  out[0] = MAGIC0; out[1] = MAGIC1; out[2] = VERSION;
  view.setBigUint64(3, seq, true);
  view.setInt32(11, amount, false);
  view.setUint16(15, body.length, false);
  out.set(body, HEADER);
  out[out.length - 1] = xorOf(out, out.length - 1);
  return out;
}

export function decodeFrame(bytes) {
  if (!(bytes instanceof Uint8Array)) throw new FrameError("input-type", "Uint8Array が必要");
  // byteOffset / byteLength を尊重した view（入力は読み取りのみ）
  const n = bytes.byteLength;
  if (n < HEADER + 1) throw new FrameError("truncated", "ヘッダー不足");
  const view = new DataView(bytes.buffer, bytes.byteOffset, n);
  if (bytes[0] !== MAGIC0 || bytes[1] !== MAGIC1) throw new FrameError("magic", "識別子不一致");
  if (bytes[2] !== VERSION) throw new FrameError("version", "未対応の version");
  const len = view.getUint16(15, false);
  if (n < HEADER + len + 1) throw new FrameError("truncated", "payload 不足");
  if (n > HEADER + len + 1) throw new FrameError("trailing", "余剰 byte");
  if (xorOf(bytes, n - 1) !== bytes[n - 1]) throw new FrameError("checksum", "XOR 不一致");
  const seq = view.getBigUint64(3, true);
  const amount = view.getInt32(11, false);
  let payload;
  try { payload = decoder.decode(bytes.subarray(HEADER, HEADER + len)); }
  catch { throw new FrameError("utf8", "不正な UTF-8"); }
  return { version: VERSION, seq, amount, payload };
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q06：実行用HTML全文をここに記入 -->
<!-- ファイル：q06/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q06 最小テスト画面：FrostFrame</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q06 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q06" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイル】
・q06/solution.mjs：上の実装と同じ（元コード badRead を含む）。
・独立オラクル：TextEncoder・DataView を使わず、手作業で UTF-8 と LE／BE の byte を作る。テストコード内の utf8Oracle と frameOracle。
・共通ハーネス：Q01 の回答欄3と同じ。
```

#### 4. テストコード・再現手順

```javascript
// Q06：テストコード全文をここに記入
// ===== ファイル：q06/cases.mjs =====
// Q06 テストコード（★★FREYJA 自作）。製品コードとは別に書いた独立オラクルで byte 列を照合する。
"use strict";
import { encodeFrame, decodeFrame, badRead } from "./solution.mjs";
import { rng } from "../lib/tiny.mjs";

// ---- 手計算した期待 byte 列（seq=9007199254740993n, amount=-2147483648, payload="氷🧊"）----
// 46 52 | 01 | 01 00 00 00 00 00 20 00 (LE: 2^53+1 = 0x0020000000000001) | 80 00 00 00 (BE) | 00 07 |
// E6 B0 B7 (氷 U+6C37) F0 9F A7 8A (🧊 U+1F9CA) | XOR = 0x10
const HAND = [0x46, 0x52, 0x01, 0x01, 0x00, 0x00, 0x00, 0x00, 0x00, 0x20, 0x00, 0x80, 0x00, 0x00, 0x00, 0x00, 0x07,
  0xe6, 0xb0, 0xb7, 0xf0, 0x9f, 0xa7, 0x8a, 0x10];

// ---- 独立オラクル（TextEncoder・DataView を使わない手作業の符号化）----
function utf8Oracle(str) {
  const out = [];
  for (const ch of str) {
    const cp = ch.codePointAt(0);
    if (cp < 0x80) out.push(cp);
    else if (cp < 0x800) out.push(0xc0 | (cp >> 6), 0x80 | (cp & 63));
    else if (cp < 0x10000) out.push(0xe0 | (cp >> 12), 0x80 | ((cp >> 6) & 63), 0x80 | (cp & 63));
    else out.push(0xf0 | (cp >> 18), 0x80 | ((cp >> 12) & 63), 0x80 | ((cp >> 6) & 63), 0x80 | (cp & 63));
  }
  return out;
}
function frameOracle(seq, amount, payloadBytes) {
  const b = [0x46, 0x52, 1];
  for (let i = 0n; i < 8n; i++) b.push(Number((seq >> (8n * i)) & 0xffn));
  const a = amount < 0 ? amount + 2 ** 32 : amount;
  b.push(Math.floor(a / 2 ** 24) % 256, Math.floor(a / 2 ** 16) % 256, Math.floor(a / 2 ** 8) % 256, a % 256);
  b.push(payloadBytes.length >> 8, payloadBytes.length & 255, ...payloadBytes);
  b.push(b.reduce((x, y) => x ^ y, 0));
  return b;
}
const hex = (a) => Array.from(a, (x) => x.toString(16).padStart(2, "0")).join(" ");
const code = (fn) => { try { fn(); return "ok"; } catch (e) { return e.name === "FrameError" ? e.code : e.name; } };

export async function runAll(T) {
  // ---- 必須ベクター ----
  {
    const f = encodeFrame({ seq: 9007199254740993n, amount: -2147483648, payload: "氷🧊" });
    T.check("vector:encodeが手計算と一致", hex(HAND), hex(f));
    T.check("vector:独立オラクルとも一致", hex(frameOracle(9007199254740993n, -2147483648, utf8Oracle("氷🧊"))), hex(f));
    T.check("vector:全長=18+7", 25, f.length);
    const d = decodeFrame(new Uint8Array(HAND));
    T.check("vector:decode", { version: 1, seq: 9007199254740993n, amount: -2147483648, payload: "氷🧊" }, d);
    T.check("vector:UTF-16長3とbyte長7は異なる", [3, 7], ["氷🧊".length, HAND[16]]);
  }
  // ---- 境界 ----
  const rt = (o) => { const d = decodeFrame(encodeFrame(o)); return [d.seq, d.amount, d.payload]; };
  T.check("bound:seq=0", [0n, 0, ""], rt({ seq: 0n, amount: 0, payload: "" }));
  T.check("bound:seq=2^64-1", [18446744073709551615n, 2147483647, "x"], rt({ seq: (1n << 64n) - 1n, amount: 2147483647, payload: "x" }));
  T.check("bound:amount最小", [1n, -2147483648, "a"], rt({ seq: 1n, amount: -2147483648, payload: "a" }));
  T.check("bound:seq範囲外・型不正", ["seq-range", "seq-range", "seq-type", "seq-type"],
    [code(() => encodeFrame({ seq: 1n << 64n, amount: 0, payload: "" })), code(() => encodeFrame({ seq: -1n, amount: 0, payload: "" })),
      code(() => encodeFrame({ seq: 1, amount: 0, payload: "" })), code(() => encodeFrame({ seq: Object(1n), amount: 0, payload: "" }))]);
  T.check("bound:amount範囲外・非整数・型", ["amount", "amount", "amount", "amount", "amount"],
    [2147483648, -2147483649, 1.5, NaN, 1n].map((a) => code(() => encodeFrame({ seq: 0n, amount: a, payload: "" }))));
  T.check("bound:amount=-0は+0として往復（DataViewは-0を表せない）", true, Object.is(rt({ seq: 0n, amount: -0, payload: "" })[1], 0));
  T.check("str:先頭BOM保持", "\uFEFFabc", rt({ seq: 2n, amount: 1, payload: "\uFEFFabc" })[2]);
  T.check("str:BOMのみ", "\uFEFF", rt({ seq: 2n, amount: 1, payload: "\uFEFF" })[2]);
  T.check("str:NUL保持", "\u0000a\u0000", rt({ seq: 2n, amount: 1, payload: "\u0000a\u0000" })[2]);
  T.check("str:結合文字は正規化しない", "e\u0301", rt({ seq: 2n, amount: 1, payload: "e\u0301" })[2]);
  T.check("str:補助文字", "🧊𠮷", rt({ seq: 2n, amount: 1, payload: "🧊𠮷" })[2]);
  T.check("str:孤立surrogate拒否", ["payload-surrogate", "payload-surrogate", "payload-surrogate"],
    ["\uD800", "a\uDC00", "\uDBFF\uDBFF\uDC00"].map((p) => code(() => encodeFrame({ seq: 0n, amount: 0, payload: p }))));
  T.check("len:最大65535byte（ASCII）", 65535, rt({ seq: 0n, amount: 0, payload: "a".repeat(65535) })[2].length);
  T.check("len:65535byte（3byte文字×21845）", 21845, rt({ seq: 0n, amount: 0, payload: "氷".repeat(21845) })[2].length);
  T.check("len:超過拒否（UTF-16長は21846でもbyte長65538）", ["payload-length", "payload-length"],
    [code(() => encodeFrame({ seq: 0n, amount: 0, payload: "a".repeat(65536) })), code(() => encodeFrame({ seq: 0n, amount: 0, payload: "氷".repeat(21846) }))]);
  // ---- 切断・余剰・破損 ----
  {
    const f = encodeFrame({ seq: 9007199254740993n, amount: -2147483648, payload: "氷🧊" });
    const cuts = []; for (let k = 0; k < f.length; k++) cuts.push(code(() => decodeFrame(f.slice(0, k))));
    T.check("cut:全切断位置で拒否（0..24）", Array(f.length).fill(true), cuts.map((c) => c === "truncated"));
    const extra = new Uint8Array(f.length + 1); extra.set(f);
    T.check("trailing:余剰1byte拒否", "trailing", code(() => decodeFrame(extra)));
    let detected = 0, total = 0;
    for (let i = 0; i < f.length; i++) for (const m of [0x01, 0x80, 0xff, 0x5a]) { const g = f.slice(); g[i] ^= m; total++; if (code(() => decodeFrame(g)) !== "ok") detected++; }
    T.check("corrupt:1byte破損を全検出", [100, 100], [total, detected]);
  }
  // ---- 不正 UTF-8（XOR は正しく付けた上で）----
  for (const [name, bytes] of [["過長表現C0AF", [0xc0, 0xaf]], ["過長E080AF", [0xe0, 0x80, 0xaf]], ["サロゲート符号化EDA080", [0xed, 0xa0, 0x80]],
    ["0xFF", [0xff]], ["途中で切れた列", [0xe6, 0xb0]], ["U+10FFFF超", [0xf4, 0x90, 0x80, 0x80]], ["単独継続byte", [0x80]]]) {
    T.check(`utf8:${name}を拒否`, "utf8", code(() => decodeFrame(new Uint8Array(frameOracle(1n, 1, bytes)))));
  }
  T.check("header:magic/version不一致", ["magic", "version"], [code(() => { const g = new Uint8Array(frameOracle(1n, 1, [])); g[0] = 0x47; g[g.length - 1] ^= 0x01; decodeFrame(g); }),
    code(() => { const g = new Uint8Array(frameOracle(1n, 1, [])); g[2] = 2; g[g.length - 1] ^= 0x03; decodeFrame(g); })]);
  T.check("input:Uint8Array以外は拒否", ["input-type", "input-type"], [code(() => decodeFrame([1, 2])), code(() => decodeFrame(new Uint16Array(20)))]);
  // ---- subarray 入力・入力不変 ----
  {
    const f = encodeFrame({ seq: 77n, amount: -5, payload: "氷" });
    const big = new Uint8Array(f.length + 7); big.fill(0xee); big.set(f, 3);
    const sub = big.subarray(3, 3 + f.length);
    const before = hex(big);
    T.check("subarray:byteOffsetを尊重して復号", { version: 1, seq: 77n, amount: -5, payload: "氷" }, decodeFrame(sub));
    T.check("subarray:入力を書き換えない", before, hex(big));
    const bad = badRead(sub);
    T.check("bad:元コードはbufferの先頭から読み誤る", false, bad.seq === 77 && bad.amount === -5);
    const b2 = badRead(new Uint8Array(HAND));
    T.check("bad:元コードはLEのseqをBEで読み精度も失う", [false, true], [b2.seq === 9007199254740993, Number(9007199254740993n) === 9007199254740992]);
    T.check("bad:元コードはUTF-8を1byte=1文字として扱い末尾XORまで含む", 8, b2.name.length);
  }
  // ---- 固定seed：ランダム往復1000件・不正1000件 ----
  {
    const r = rng(20261219);
    const pool = ["a", "Z", "\u0000", "\uFEFF", "e\u0301", "氷", "🧊", "𠮷", "|", "\n", "\u00e9", "\u{10FFFF}", "\uFFFD"];
    let okCount = 0, mismatch = 0;
    for (let i = 0; i < 1000; i++) {
      const seq = (BigInt(Math.floor(r() * 2 ** 32)) << 32n) | BigInt(Math.floor(r() * 2 ** 32));
      const amount = Math.floor(r() * 2 ** 32) - 2 ** 31;
      let payload = ""; const len = Math.floor(r() * 40); for (let k = 0; k < len; k++) payload += pool[Math.floor(r() * pool.length)];
      const f = encodeFrame({ seq, amount, payload });
      const d = decodeFrame(f);
      if (hex(f) !== hex(frameOracle(seq, amount, utf8Oracle(payload))) || d.seq !== seq || d.amount !== amount || d.payload !== payload) mismatch++; else okCount++;
    }
    T.check("random:往復1000件（独立オラクル一致）", [1000, 0], [okCount, mismatch]);
    let rejected = 0; const kinds = {};
    for (let i = 0; i < 1000; i++) {
      const f = Array.from(encodeFrame({ seq: BigInt(i), amount: i - 500, payload: "氷" + i }));
      const kind = ["flip", "cut", "extend", "utf8", "len"][Math.floor(r() * 5)];
      let g;
      if (kind === "flip") { g = f.slice(); g[Math.floor(r() * g.length)] ^= 1 + Math.floor(r() * 255); }
      else if (kind === "cut") g = f.slice(0, Math.floor(r() * f.length));
      else if (kind === "extend") g = f.concat(Array.from({ length: 1 + Math.floor(r() * 3) }, () => Math.floor(r() * 256)));
      else if (kind === "utf8") g = frameOracle(BigInt(i), 0, [[0xc0, 0xaf], [0xed, 0xa0, 0x80], [0xff], [0xe6]][Math.floor(r() * 4)]);
      else { g = f.slice(); g[16] += 1 + Math.floor(r() * 3); g[g.length - 1] ^= g[16] ^ f[16]; }
      kinds[kind] = (kinds[kind] || 0) + 1;
      if (code(() => decodeFrame(new Uint8Array(g))) !== "ok") rejected++;
    }
    T.check("random:不正1000件をすべて拒否", 1000, rejected, JSON.stringify(kinds));
  }
}

// ===== ファイル：q06/test.mjs =====
// Q06 テスト駆動（テスト専用）：最小テスト画面を起動→実行ボタンをクリック→結果回収→消去→終了
import { shellTest } from '../lib/shell-test.mjs';
export const run = (ctx) => shellTest(ctx);
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・q06/page.html：「テスト実行」→ 結果表示 →「表示消去」→ 終了。乱数は自作 PRNG（seed 20261219）で固定。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 必須ベクター encode | 手計算 25 byte と一致、独立オラクルとも一致 | 46 52 01 01 00 00 00 00 00 20 00 80 00 00 00 00 07 e6 b0 b7 f0 9f a7 8a 10 | 合格 |
| 必須ベクター decode | {version:1, seq:9007199254740993n, amount:-2147483648, payload:"氷🧊"} | 一致 | 合格 |
| seq=0、2^64-1、範囲外・型不正 | 往復／seq-range・seq-type | 一致 | 合格 |
| amount 両境界・範囲外・非整数・-0 | 往復／amount／+0 | 一致 | 合格 |
| BOM・NUL・結合文字・補助文字・孤立 surrogate | 保持／payload-surrogate | 一致 | 合格 |
| 最大 byte 数と超過 | 65535 可、65536 と 3byte×21846 は拒否 | 一致 | 合格 |
| 全切断位置 | 0～24 すべて truncated | 25/25 | 合格 |
| 余剰 byte・1byte 破損 | trailing／25位置×4マスク＝100件すべて検出 | 一致 | 合格 |
| 不正 UTF-8（過長2種・サロゲート・0xFF・途中切れ・U+10FFFF 超・単独継続） | utf8 で拒否 | 7/7 | 合格 |
| magic／version／入力型 | magic／version／input-type | 一致 | 合格 |
| subarray 入力・入力不変 | byteOffset を尊重して復号、入力の byte は不変 | 一致 | 合格 |
| 元コードの誤り | buffer 先頭から読む・LE を BE で読む・精度喪失・8文字 | 一致 | 合格 |
| 固定 seed のランダム往復 1000件 | 独立オラクルと byte 一致、往復一致 | 1000／不一致0 | 合格 |
| 不正データ 1000件 | 全件拒否（破損・切断・延長・UTF-8・長さ不整合） | 1000/1000 | 合格 |
| 自動判定の合計 | Edge・Chrome 42、Node 39 | Edge 42/42、Chrome 42/42、Node 39/39 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・テスト画面の起動、実行、表示、消去、終了が成功した。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:21Z に実行。Edge 42/42、Chrome 42/42、Node 39/39。

【不具合・修正内容・再テスト・回帰検証】
・初回実行で全項目合格。修正はなし。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。TextDecoder の fatal の挙動は Encoding Standard で定められているが、Firefox での実測はしていない。

【自己評価（最終採点ではない）】
9.5／10。Firefox 未検証の分を減点した。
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
元コード badClone（JSON の往復）の不具合：
・BigInt で TypeError（Do not know how to serialize a BigInt）。fixture では、プロパティ順で left.value が最初に到達するため、循環より先にこの例外になる。
・BigInt を除いても、self による循環で TypeError。
・共有参照 left/right が別々のオブジェクトに複製される。
・配列の穴と undefined が null、-0 が 0、NaN／Infinity が null になる。
・Map／Set が {} になり、型と中身が失われる。
・null prototype が Object.prototype に変わる。
影響：同一性・型・値が失われるか、例外になる。

【実行前の予測と処理順・状態遷移】
・badClone(元 fixture)：TypeError（BigInt）
・BigInt と Map／Set を除いた循環のみ：TypeError
・共有と特殊値：a===b は false、[,undefined,-0,NaN] は [null,null,0,null]
修正版の往復（元 fixture）：
・r.self===r、r.left===r.right、r.left.value===17n
・Map のキーは r.left と同一、値は r
・Set は [r, r.left]
・list の長さ 4。0 は穴（0 in list === false）、1 は undefined の実在要素、2 は -0、3 は NaN
・キー順は left, right, list, self, map, set
・null prototype、±Infinity、BigInt（負の大きな値）、undefined・空文字・false・null を保持
・ルートがプリミティブ（-0・NaN を含む）でも往復可能
・"__proto__"・"constructor"・"prototype" は own data property として復元し、Object.prototype を汚染しない
・5000 ノードの循環鎖：スタックオーバーフローなし、入力の変更なし
・悪意ある JSON（未知 type・重複 ID・欠落参照・重複キー・不正 index・巨大な長さ・上限超過）はすべて GraphError

【仕様根拠・設計方針・計算量】
仕様根拠（ECMA-262 2027 ドラフト、2026-12-19 確認）：
・25.5.2 JSON.parse：オブジェクトのプロパティは CreateDataProperty で作られる。"__proto__" キーは own property になり、prototype を変えない。トップレベルで受けた場合は、本実装が未知キーとして拒否する。
・24.1.3.11 Map.prototype.set：キーは SameValueZero で比較する（-0 キーは +0 に正規化）。
・Object.defineProperty は代入ではなく定義なので、setter や __proto__ アクセサーを経由しない。
形式（frost-graph v1、JSON 文字列）：
・全体：{"format":"frost-graph","v":1,"root":値,"nodes":[レコード]}
・レコード：
 [id,"object"|"nullobject",[[key,値]…]]
 [id,"array",length,[[index,値]…]]
 [id,"map",[[キー,値]…]]
 [id,"set",[値…]]
・値：
 null・真偽・文字列・有限数（-0 以外）はそのまま。
 参照は ["ref",id]、undefined は ["undefined"]、BigInt は ["bigint","10進"]、特殊数は ["number","NaN"|"Infinity"|"-Infinity"|"-0"]。
 タグ付きの配列だけが非 JSON 値を表すので、文字列との曖昧さはない。
pack（信頼済み・非 Proxy の入力に限定。Proxy は検出できるとは主張しない）：
・反復的な幅優先で ID を 0..N-1 に割り当てる（再帰なし）。
・object は prototype が Object.prototype か null。自前キーは文字列のみ（Symbol は拒否）。列挙可能なデータプロパティのみ（accessor・非列挙は拒否）。
・array は Array.prototype で、index と length のみ。
・Map／Set は標準 prototype で、内部スロットを持つ本物（size getter で判定）であり、自前プロパティなし。
・それ以外（関数・Date・独自クラス・偽 Map 等）は拒否。
・上限は unpack と同じ。上限を超えるものは出力しない。
unpack（非信頼 JSON として扱う）：
・前提の検査：文字列であること、長さ 2,000,000 以下、JSON.parse、トップのキーが厳密に一致、format／v
・段階1（何も生成しない検査）：
 ・nodes は 10000 件以下
 ・ID は整数・範囲内・重複なし（N 件すべてが 0..N-1 を埋める）
 ・type は既知
 ・entry の総数は 100000 以下
 ・object のキーは重複なし
 ・array の長さは 0～100000 の整数、index は範囲内の整数で重複なし
 ・値のタグ・参照の範囲（欠落参照）・BigInt の書式と桁数・特殊数名
・段階2：全ノードの空の器を生成する。
・段階3：中身を設定する。object と array は defineProperty で own data property として定義する。Map／Set の重複キーは拒否する。
・値の形は固定長のタグなので、検査も復元も再帰しない。深いネストの JSON は、JSON.parse または形の検査で安全に拒否する。
・eval・structuredClone・v8.serialize は使わない。
計算量：時間・メモリとも O(N + entry 数)。

【再提出（2026-12-19）：最終評価で -1 点となった BigInt 復元処理の修正】
・初回提出の欠陥（製品コード）：
 ・BigInt の桁数上限 LIMITS.bigintDigits = 100000 は、問題文にない自作の上限だった。初回提出では、自作の上限であることを回答欄に明示していなかった。
 ・上の設計に「上限は unpack と同じ。上限を超えるものは出力しない」と書いたが、pack は BigInt の桁数を検査していなかった。100001 桁以上の BigInt を pack すると成功し、その文書を同じ実装の unpack が bad-bigint で拒否した。要求仕様「unpackGraph は元の型を復元する」に反し、設計説明とも矛盾していた。
 ・unpack の上限は文字列の長さで数えていたため、負の数ではマイナス記号も1桁に数えた。負の 100000 桁は拒否され、正と負で実際の上限が違った。
 ・書式の正規表現 /^-?(?:0|[1-9][0-9]*)$/ は "-0" を受け入れ、0n に復元した。pack は "-0" を出力しないので、正規形でない書き方を受け入れていた（値としての害はない）。
・初回提出の試験の見落とし：BigInt は 17n と大きい負の値（上限よりはるかに短い）しか試験しておらず、上限の境界を試験していなかった。
・修正前の予測（修正前のコードに、再提出で追加した試験を当てた場合）：「負の上限ちょうどの往復」「D+1 桁の pack 拒否」「"-0" を含む非正規形の拒否」の3件が不合格になり、他は合格する。
・修正前のコードでの実測：Node 53/56。不合格は予測どおりの3件（負の上限ちょうどは bad-bigint で往復できない、D+1 桁の pack は ok、"-0" は ok）。
・修正：
 ・桁数は符号を除いた10進の桁数で数え、pack と unpack で同じ関数 bigintDigits() を使う。
 ・pack は上限を超える BigInt を GraphError("bigint-too-large") で拒否する（復元できない文書を出力しない）。
 ・unpack の正規表現を /^(?:0|-?[1-9][0-9]*)$/ にして "-0" を拒否する。正規表現の前に行う文字列長の検査は、符号の分を足して上限＋1 にした。
・上限を設けた理由：BigInt(文字列) の変換時間と結果のメモリを抑えるため。上限ちょうど（100000 桁）の変換は実測 6.1ms（Node v24.19.0）。問題文はこの上限を指定していないので、値は自作の設計判断である（問題文への疑問点として報告する）。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q07：修正版・新規実装のJavaScript全文をここに記入
// Q07 製品コード（★★FREYJA 独自実装）：packGraph / unpackGraph
// JSON 文字列の形式（frost-graph v1）：
//   {"format":"frost-graph","v":1,"root":値,"nodes":[レコード...]}
//   レコード：[id,"object",[[key,値]...]] / [id,"nullobject",[[key,値]...]] / [id,"array",length,[[index,値]...]]
//             [id,"map",[[キー値,値]...]] / [id,"set",[値...]]
//   値：null・true・false・文字列・有限数（-0 以外）はそのまま。
//       ["ref",id] / ["undefined"] / ["bigint","10進（正規形）"] / ["number","NaN"|"Infinity"|"-Infinity"|"-0"]
// 再帰を使わない（反復処理）ため深い連鎖でもスタックを消費しない。

export class GraphError extends Error {
  constructor(code, message) { super(message || code); this.name = "GraphError"; this.code = code; }
}
export const LIMITS = Object.freeze({ nodes: 10000, arrayLength: 100000, entries: 100000, textLength: 2000000, bigintDigits: 100000 });
const fail = (code, msg) => { throw new GraphError(code, msg); };
const MAP_SIZE = Object.getOwnPropertyDescriptor(Map.prototype, "size").get;
const SET_SIZE = Object.getOwnPropertyDescriptor(Set.prototype, "size").get;
const isRealMap = (v) => { try { Reflect.apply(MAP_SIZE, v, []); return true; } catch { return false; } };
const isRealSet = (v) => { try { Reflect.apply(SET_SIZE, v, []); return true; } catch { return false; } };
// BigInt の桁数上限（LIMITS.bigintDigits）は問題文にない自作の上限。符号を除いた10進の桁数で数え、pack と unpack で同じ規則を使う。
const bigintDigits = (s) => s.length - (s[0] === "-" ? 1 : 0);
const isArrayIndex = (k) => { const n = Number(k); return String(n >>> 0) === k && n >>> 0 !== 4294967295; };

// ===================== pack（信頼済み・非 Proxy の入力に限定）=====================
export function packGraph(root) {
  const ids = new Map();      // object → id
  const queue = [];           // 処理待ち object（id 順）
  const records = [];
  let entryTotal = 0;
  const enc = (v) => {
    if (v === null || typeof v === "boolean" || typeof v === "string") return v;
    if (v === undefined) return ["undefined"];
    if (typeof v === "number") {
      if (Number.isNaN(v)) return ["number", "NaN"];
      if (v === Infinity) return ["number", "Infinity"];
      if (v === -Infinity) return ["number", "-Infinity"];
      if (Object.is(v, -0)) return ["number", "-0"];
      return v;
    }
    if (typeof v === "bigint") {
      const s = v.toString(10);
      if (bigintDigits(s) > LIMITS.bigintDigits) fail("bigint-too-large"); // unpack が拒否する文書は出力しない
      return ["bigint", s];
    }
    if (typeof v === "object") {
      let id = ids.get(v);
      if (id === undefined) {
        id = ids.size;
        if (id >= LIMITS.nodes) fail("too-many-nodes");
        ids.set(v, id); queue.push(v);
      }
      return ["ref", id];
    }
    fail("unsupported-type", typeof v); // function・symbol
  };
  const dataEntries = (obj, keyFilter) => {
    const out = [];
    for (const k of Reflect.ownKeys(obj)) {
      if (typeof k === "symbol") fail("symbol-key");
      const d = Reflect.getOwnPropertyDescriptor(obj, k);
      if (keyFilter && !keyFilter(k, d)) continue;
      if (!("value" in d)) fail("accessor", k);
      if (!d.enumerable) fail("non-enumerable", k);
      out.push([k, d.value]);
    }
    return out;
  };
  const rootEnc = enc(root);
  for (let qi = 0; qi < queue.length; qi++) {
    const o = queue[qi];
    const proto = Reflect.getPrototypeOf(o);
    let rec;
    if (Array.isArray(o)) {
      if (proto !== Array.prototype) fail("array-prototype");
      if (o.length > LIMITS.arrayLength) fail("array-too-long");
      const es = dataEntries(o, (k) => {
        if (k === "length") return false;
        if (!isArrayIndex(k)) fail("array-extra-property", k);
        return true;
      });
      entryTotal += es.length;
      rec = [qi, "array", o.length, es.map(([k, v]) => [Number(k), enc(v)])];
    } else if (proto === Map.prototype && isRealMap(o)) {
      if (Reflect.ownKeys(o).length) fail("map-own-property");
      const es = []; for (const [k, v] of Map.prototype.entries.call(o)) es.push([enc(k), enc(v)]);
      entryTotal += es.length; rec = [qi, "map", es];
    } else if (proto === Set.prototype && isRealSet(o)) {
      if (Reflect.ownKeys(o).length) fail("set-own-property");
      const es = []; for (const v of Set.prototype.values.call(o)) es.push(enc(v));
      entryTotal += es.length; rec = [qi, "set", es];
    } else if (proto === Object.prototype || proto === null) {
      if (typeof o === "function") fail("unsupported-type", "function");
      const es = dataEntries(o);
      entryTotal += es.length;
      rec = [qi, proto === null ? "nullobject" : "object", es.map(([k, v]) => [k, enc(v)])];
    } else fail("unsupported-object");
    if (entryTotal > LIMITS.entries) fail("too-many-entries");
    records.push(rec);
  }
  const text = JSON.stringify({ format: "frost-graph", v: 1, root: rootEnc, nodes: records });
  if (text.length > LIMITS.textLength) fail("text-too-long");
  return text;
}

// ===================== unpack（非信頼 JSON として検査）=====================
const isPlainArray = (v) => Array.isArray(v);
const isInt = (v) => typeof v === "number" && Number.isSafeInteger(v);
const SPECIAL = new Map([["NaN", NaN], ["Infinity", Infinity], ["-Infinity", -Infinity], ["-0", -0]]);
const BIGINT_RE = /^(?:0|-?[1-9][0-9]*)$/; // 正規形のみ（"-0"・先頭0・符号+・空白は拒否）

export function unpackGraph(text) {
  if (typeof text !== "string") fail("not-string");
  if (text.length > LIMITS.textLength) fail("text-too-long");
  let doc;
  try { doc = JSON.parse(text); } catch { fail("json"); }
  if (doc === null || typeof doc !== "object" || isPlainArray(doc)) fail("top-shape");
  const keys = Object.keys(doc).sort().join(",");
  if (keys !== "format,nodes,root,v") fail("top-keys", keys);
  if (doc.format !== "frost-graph" || doc.v !== 1) fail("version");
  const nodes = doc.nodes;
  if (!isPlainArray(nodes)) fail("nodes-shape");
  const N = nodes.length;
  if (N > LIMITS.nodes) fail("too-many-nodes");
  // ---- 段階1：形・ID・参照・上限の検査（ここでは何も生成しない）----
  const byId = new Array(N);
  let entryTotal = 0;
  const checkVal = (v) => {
    if (v === null || typeof v === "boolean" || typeof v === "string") return;
    if (typeof v === "number") { if (!Number.isFinite(v) || Object.is(v, -0)) fail("bad-number"); return; }
    if (!isPlainArray(v) || v.length === 0 || typeof v[0] !== "string") fail("bad-value");
    switch (v[0]) {
      case "ref": if (v.length !== 2 || !isInt(v[1]) || v[1] < 0 || v[1] >= N) fail("missing-ref"); return;
      case "undefined": if (v.length !== 1) fail("bad-value"); return;
      case "bigint": if (v.length !== 2 || typeof v[1] !== "string" || v[1].length > LIMITS.bigintDigits + 1 || !BIGINT_RE.test(v[1]) || bigintDigits(v[1]) > LIMITS.bigintDigits) fail("bad-bigint"); return;
      case "number": if (v.length !== 2 || !SPECIAL.has(v[1])) fail("bad-number"); return;
      default: fail("unknown-value-type", v[0]);
    }
  };
  const entriesOf = (rec, at) => { const es = rec[at]; if (!isPlainArray(es)) fail("entries-shape"); entryTotal += es.length; if (entryTotal > LIMITS.entries) fail("too-many-entries"); return es; };
  for (const rec of nodes) {
    if (!isPlainArray(rec) || rec.length < 2 || !isInt(rec[0])) fail("record-shape");
    const id = rec[0];
    if (id < 0 || id >= N) fail("bad-id");
    if (byId[id] !== undefined) fail("duplicate-id");
    byId[id] = rec;
    const type = rec[1];
    if (type === "object" || type === "nullobject") {
      if (rec.length !== 3) fail("record-shape");
      const seen = new Set();
      for (const e of entriesOf(rec, 2)) {
        if (!isPlainArray(e) || e.length !== 2 || typeof e[0] !== "string") fail("entry-shape");
        if (seen.has(e[0])) fail("duplicate-key", e[0]);
        seen.add(e[0]); checkVal(e[1]);
      }
    } else if (type === "array") {
      if (rec.length !== 4) fail("record-shape");
      const len = rec[2];
      if (!isInt(len) || len < 0) fail("bad-length");
      if (len > LIMITS.arrayLength) fail("array-too-long");
      const seen = new Set();
      for (const e of entriesOf(rec, 3)) {
        if (!isPlainArray(e) || e.length !== 2 || !isInt(e[0]) || e[0] < 0 || e[0] >= len) fail("bad-index");
        if (seen.has(e[0])) fail("duplicate-index");
        seen.add(e[0]); checkVal(e[1]);
      }
    } else if (type === "map") {
      if (rec.length !== 3) fail("record-shape");
      for (const e of entriesOf(rec, 2)) { if (!isPlainArray(e) || e.length !== 2) fail("entry-shape"); checkVal(e[0]); checkVal(e[1]); }
    } else if (type === "set") {
      if (rec.length !== 3) fail("record-shape");
      for (const v of entriesOf(rec, 2)) checkVal(v);
    } else fail("unknown-type", String(type));
  }
  checkVal(doc.root);
  // ---- 段階2：全ノードの空の器を生成 ----
  const objs = byId.map((rec) => {
    switch (rec[1]) {
      case "object": return {};
      case "nullobject": return Object.create(null);
      case "array": { const a = []; a.length = rec[2]; return a; }
      case "map": return new Map();
      default: return new Set();
    }
  });
  const val = (v) => {
    if (v === null || typeof v !== "object") return v;
    switch (v[0]) {
      case "ref": return objs[v[1]];
      case "undefined": return undefined;
      case "bigint": return BigInt(v[1]);
      default: return SPECIAL.get(v[1]);
    }
  };
  // ---- 段階3：中身を設定（__proto__ 等も own data property として定義し prototype を汚染しない）----
  const define = (o, k, v) => Object.defineProperty(o, k, { value: v, writable: true, enumerable: true, configurable: true });
  for (const rec of byId) {
    const o = objs[rec[0]];
    if (rec[1] === "object" || rec[1] === "nullobject") for (const [k, v] of rec[2]) define(o, k, val(v));
    else if (rec[1] === "array") for (const [i, v] of rec[3]) define(o, String(i), val(v));
    else if (rec[1] === "map") for (const [k, v] of rec[2]) { const key = val(k); if (o.has(key)) fail("duplicate-map-key"); o.set(key, val(v)); }
    else for (const v of rec[2]) { const x = val(v); if (o.has(x)) fail("duplicate-set-value"); o.add(x); }
  }
  return val(doc.root);
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q07：実行用HTML全文をここに記入 -->
<!-- ファイル：q07/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q07 最小テスト画面：packGraph・unpackGraph</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q07 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q07" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイル】
・q07/solution.mjs：上の実装と同じ。
・共通ハーネス：Q01 の回答欄3と同じ。
```

#### 4. テストコード・再現手順

```javascript
// Q07：テストコード全文をここに記入
// ===== ファイル：q07/cases.mjs =====
// Q07 テストコード（★★FREYJA 自作）
"use strict";
import { packGraph, unpackGraph, LIMITS } from "./solution.mjs";
import { enc } from "../lib/tiny.mjs";

function badClone(root) { return JSON.parse(JSON.stringify(root)); } // 元コード（比較用）
function fixture() {
  const shared = { value: 17n };
  const root = { left: shared, right: shared, list: [, undefined, -0, NaN] };
  root.self = root;
  root.map = new Map([[shared, root]]);
  root.set = new Set([root, shared]);
  return root;
}
const code = (fn) => { try { fn(); return "ok"; } catch (e) { return e.name === "GraphError" ? e.code : e.name; } };
const doc = (root, nodes) => JSON.stringify({ format: "frost-graph", v: 1, root, nodes });

export async function runAll(T) {
  // ---- 元コード ----
  T.check("bad:BigIntで先にTypeError（JSONはBigIntを扱えない）", "TypeError", code(() => badClone(fixture())));
  { const r = fixture(); r.left = { value: 1 }; r.right = r.left; r.map = null; r.set = null;
    T.check("bad:BigIntを除いても循環でTypeError", "TypeError", code(() => badClone(r))); }
  { const s = { v: 1 }; const c = badClone({ a: s, b: s, l: [, undefined, -0, NaN] });
    T.check("bad:共有参照が別物・穴/undefined/-0/NaNがnull/0に変わる", [false, [null, null, 0, null]], [c.a === c.b, c.l]); }

  // ---- 元 fixture の往復 ----
  {
    const root = fixture(); const before = enc(root);
    const text = packGraph(root);
    T.check("pack:JSON文字列を返す・入力不変", ["string", before], [typeof text, enc(root)]);
    const r = unpackGraph(text);
    const sharedKey = [...r.map.keys()][0];
    T.check("fix:self", true, r.self === r);
    T.check("fix:left===right（共有参照）", true, r.left === r.right);
    T.check("fix:BigInt", 17n, r.left.value);
    T.check("fix:Mapキーはleftと同一・値はroot", [true, true, 1], [sharedKey === r.left, r.map.get(r.left) === r, r.map.size]);
    const sv = [...r.set];
    T.check("fix:Setの要素はrootとleft", [true, true, 2], [sv[0] === r, sv[1] === r.left, r.set.size]);
    T.check("fix:穴とundefinedの区別", [4, false, true, undefined], [r.list.length, 0 in r.list, 1 in r.list, r.list[1]]);
    T.check("fix:-0とNaN", [true, true], [Object.is(r.list[2], -0), Object.is(r.list[3], NaN)]);
    T.check("fix:キー順序", ["left", "right", "list", "self", "map", "set"], Object.keys(r));
    T.check("fix:型", [true, true, true], [r.map instanceof Map, r.set instanceof Set, Array.isArray(r.list)]);
  }
  {
    const n = Object.create(null); n.x = Infinity; n.y = -Infinity; n.z = [n]; n.big = -123456789012345678901234567890n; n.u = undefined; n.s = ""; n.b = false; n.nul = null;
    const r = unpackGraph(packGraph(n));
    T.check("nullproto:prototypeがnull", null, Object.getPrototypeOf(r));
    T.check("nullproto:値", [Infinity, -Infinity, true, -123456789012345678901234567890n, true, undefined, "", false, null],
      [r.x, r.y, r.z[0] === r, r.big, "u" in r, r.u, r.s, r.b, r.nul]);
    T.check("prim:root がプリミティブ", [1, "a", null, undefined, 5n, true], [1, "a", null, undefined, 5n, true].map((v) => unpackGraph(packGraph(v))));
    T.check("prim:-0/NaN root", [true, true], [Object.is(unpackGraph(packGraph(-0)), -0), Number.isNaN(unpackGraph(packGraph(NaN)))]);
  }
  // ---- __proto__ / constructor / prototype ----
  {
    const o = {};
    Object.defineProperty(o, "__proto__", { value: { polluted: 1 }, enumerable: true, writable: true, configurable: true });
    o.constructor = { prototype: { polluted: 2 } }; o.prototype = 3;
    const r = unpackGraph(packGraph(o));
    T.check("proto:own data propertyとして復元", [["__proto__", "constructor", "prototype"], true, 1, 3],
      [Object.keys(r), Object.getPrototypeOf(r) === Object.prototype, r["__proto__"].polluted, r.prototype]);
    T.check("proto:Object.prototypeを汚染しない", [undefined, undefined], [({}).polluted, Object.prototype.polluted]);
    // 手書きの悪意ある JSON（"__proto__" を含む entries）
    const evil = doc(["ref", 0], [[0, "object", [["__proto__", ["ref", 1]]]], [1, "object", [["polluted", true]]]]);
    const e = unpackGraph(evil);
    T.check("proto:悪意ある__proto__キーも汚染なし", [true, undefined, true], [Object.hasOwn(e, "__proto__"), ({}).polluted, Object.getPrototypeOf(e) === Object.prototype]);
    T.check("proto:トップレベルの__proto__キーは未知キーとして拒否", "top-keys", code(() => unpackGraph('{"format":"frost-graph","v":1,"root":null,"nodes":[],"__proto__":{"x":1}}')));
  }
  // ---- pack 側の拒否 ----
  const acc = {}; Object.defineProperty(acc, "g", { get() { return 1; }, enumerable: true });
  const nonEnum = {}; Object.defineProperty(nonEnum, "h", { value: 1, enumerable: false });
  const arrExtra = [1]; arrExtra.extra = 2;
  const mapProp = new Map(); mapProp.tag = 1;
  class K {}
  T.check("packReject:accessor・Symbol・非列挙・配列の余分・Map独自プロパティ・独自prototype・関数・Date・偽Map",
    ["accessor", "symbol-key", "non-enumerable", "array-extra-property", "map-own-property", "unsupported-object", "unsupported-type", "unsupported-object", "unsupported-object"],
    [acc, { [Symbol("s")]: 1 }, nonEnum, arrExtra, mapProp, new K(), { f() {} }, new Date(0), Object.create(Map.prototype)].map((x) => code(() => packGraph(x))));
  // ---- unpack 側の拒否（非信頼 JSON）----
  const bad = {
    "unknown-type": doc(["ref", 0], [[0, "weird", []]]),
    "duplicate-id": doc(["ref", 0], [[0, "object", []], [0, "object", []]]),
    "missing-ref": doc(["ref", 0], [[0, "object", [["a", ["ref", 5]]]]]),
    "duplicate-key": doc(["ref", 0], [[0, "object", [["a", 1], ["a", 2]]]]),
    "bad-index": doc(["ref", 0], [[0, "array", 2, [[2, 1]]]]),
    "bad-index(負)": doc(["ref", 0], [[0, "array", 2, [[-1, 1]]]]),
    "bad-index(文字列)": doc(["ref", 0], [[0, "array", 2, [["1", 1]]]]),
    "duplicate-index": doc(["ref", 0], [[0, "array", 2, [[1, 1], [1, 2]]]]),
    "array-too-long": doc(["ref", 0], [[0, "array", LIMITS.arrayLength + 1, []]]),
    "bad-id": doc(["ref", 0], [[1, "object", []]]),
    "unknown-value-type": doc(["ref", 0], [[0, "object", [["a", ["func", "x"]]]]]),
    "bad-bigint": doc(["bigint", "12a"], []),
    "bad-number": doc(["number", "1e999"], []),
    "missing-ref(root)": doc(["ref", 0], []),
    "duplicate-map-key": doc(["ref", 0], [[0, "map", [[1, 1], [1, 2]]]]),
    "duplicate-set-value": doc(["ref", 0], [[0, "set", [["ref", 1], ["ref", 1]]], [1, "object", []]]),
    "version": JSON.stringify({ format: "frost-graph", v: 2, root: null, nodes: [] }),
    "json": "{",
    "top-keys": JSON.stringify({ format: "frost-graph", v: 1, root: null, nodes: [], extra: 1 }),
  };
  for (const [name, text] of Object.entries(bad)) T.check(`unpackReject:${name}`, name.replace(/\(.*\)$/, ""), code(() => unpackGraph(text)));
  T.check("limit:nodes上限超過", "too-many-nodes", code(() => unpackGraph(doc(null, Array.from({ length: LIMITS.nodes + 1 }, (_, i) => [i, "object", []])))));
  T.check("limit:nodes上限ちょうどは可", "ok", code(() => unpackGraph(doc(["ref", 0], Array.from({ length: LIMITS.nodes }, (_, i) => [i, "set", []])))));
  T.check("limit:総entry上限超過", "too-many-entries", code(() => unpackGraph(doc(["ref", 0], [[0, "set", Array(50001).fill(1)], [1, "set", Array(50000).fill(2)]]))));
  T.check("limit:文字列長上限超過", "text-too-long", code(() => unpackGraph(" ".repeat(LIMITS.textLength + 1))));
  T.check("limit:深いネストのJSONも安全に拒否", ["json", "bad-value"].includes(code(() => unpackGraph('{"format":"frost-graph","v":1,"nodes":[],"root":' + "[".repeat(900000) + "]".repeat(900000) + "}"))), true);
  T.check("limit:非文字列入力", "not-string", code(() => unpackGraph({})));
  // ---- 5000 ノードの循環鎖 ----
  {
    const first = { i: 0 }; let cur = first;
    for (let i = 1; i < 5000; i++) { cur.next = { i }; cur = cur.next; }
    cur.next = first;
    // 試験側の不具合修正：初版は再帰的な enc() で入力の不変を確認しており、5000段でテスト側がスタック溢れした。
    // 反復で鎖をたどる snapshot に置き換える（製品コードは変更なし）。
    const snap = (h) => { const out = []; let x = h; do { out.push(x.i + ":" + Object.keys(x).join("|")); x = x.next; } while (x !== h && out.length < 6000); return out.join(","); };
    const before = snap(first);
    const text = packGraph(first);
    const r = unpackGraph(text);
    let c = r, count = 0; do { if (c.i !== count) break; c = c.next; count++; } while (c !== r && count < 6000);
    T.check("chain5000:循環鎖を復元（スタック溢れなし）", [5000, true, before], [count, c === r, snap(first)]);
  }
  // ---- 既定の拒否：pack 側でも上限 ----
  T.check("packLimit:配列長上限", "array-too-long", code(() => packGraph(new Array(LIMITS.arrayLength + 1))));
  // ---- BigInt の桁数上限（問題文にはない自作の上限。符号を除いた10進の桁数で数える）----
  // 再提出で追加：初版は pack 側が上限を検査せず、unpack が拒否する文書を出力していた。
  {
    const D = LIMITS.bigintDigits;
    const maxPos = 10n ** BigInt(D) - 1n;   // 正の上限ちょうど（D 桁）
    const maxNeg = -maxPos;                 // 負の上限ちょうど（D 桁＋符号）
    const over = 10n ** BigInt(D);          // D+1 桁
    const rt = (b) => { let same; const c = code(() => { same = unpackGraph(packGraph({ b })).b === b; }); return c === "ok" ? same : c; };
    T.check("bigintLimit:正の上限ちょうど（D桁）は往復できる", true, rt(maxPos));
    T.check("bigintLimit:負の上限ちょうど（D桁＋符号）は往復できる", true, rt(maxNeg));
    T.check("bigintLimit:D+1桁はpackで拒否（復元できない文書を出力しない）", ["bigint-too-large", "bigint-too-large"], [code(() => packGraph({ b: over })), code(() => packGraph({ b: -over }))]);
    T.check("bigintLimit:D+1桁はunpackでも拒否", ["bad-bigint", "bad-bigint"], [code(() => unpackGraph(doc(["bigint", "1" + "0".repeat(D)], []))), code(() => unpackGraph(doc(["bigint", "-1" + "0".repeat(D)], [])))]);
    const forms = ["-0", "00", "01", "-01", "+1", " 1", "1 ", "", "0x1", "1n", "1e3", "--1"];
    T.check("bigintFormat:非正規の書き方はすべて拒否", forms.map(() => "bad-bigint"), forms.map((f) => code(() => unpackGraph(doc(["bigint", f], [])))));
    T.check("bigintFormat:正規の書き方は復元", [0n, -1n, 1n], ["0", "-1", "1"].map((f) => unpackGraph(doc(["bigint", f], []))));
    T.check("bigintFormat:0nのpack結果は\"0\"", '["bigint","0"]', JSON.stringify(JSON.parse(packGraph(0n)).root));
  }
}

// ===== ファイル：q07/test.mjs =====
// Q07 テスト駆動（テスト専用）：最小テスト画面を起動→実行ボタンをクリック→結果回収→消去→終了
import { shellTest } from '../lib/shell-test.mjs';
export const run = (ctx) => shellTest(ctx);
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・q07/page.html：「テスト実行」→ 結果表示 →「表示消去」→ 終了。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 元コード | BigInt で TypeError／循環で TypeError／共有喪失・null 化 | 一致 | 合格 |
| self／left===right／Map キー／Set 参照 | Object.is と === で同一 | 一致 | 合格 |
| 穴と undefined／-0／NaN／BigInt／キー順 | 区別・保持 | 一致 | 合格 |
| null prototype・±Infinity・大きい負の BigInt・プリミティブ root | 保持 | 一致 | 合格 |
| __proto__／constructor／prototype（自作入力と悪意 JSON） | own data property、prototype は Object.prototype、汚染なし。トップレベルの __proto__ は拒否 | 一致 | 合格 |
| pack 側の拒否 9種 | accessor・Symbol・非列挙・配列の余分・Map の自前プロパティ・独自 prototype・関数・Date・偽 Map | 一致 | 合格 |
| unpack 側の拒否 19種 | 未知 type・重複 ID・欠落参照（値／root）・重複キー・不正 index 3種・重複 index・巨大な長さ・不正 ID・未知の値タグ・不正 BigInt・不正特殊数・Map／Set の重複・version・JSON・未知キー | 一致 | 合格 |
| 上限 | 10001 ノード拒否、10000 は可、entry 100001 拒否、文字列 2000001 拒否、深いネスト拒否、非文字列拒否 | 一致 | 合格 |
| 5000 ノードの循環鎖 | 復元できて循環、入力不変、例外なし | 一致 | 合格 |
| BigInt の桁数上限（再提出で追加） | 正・負とも上限ちょうど（100000 桁）は往復、100001 桁は pack で bigint-too-large・unpack で bad-bigint | 一致 | 合格 |
| BigInt の書式（再提出で追加） | "-0"・先頭0・"+1"・空白・空文字・"0x1"・"1n"・"1e3"・"--1" の12種を拒否、"0"・"-1"・"1" は復元、0n の pack は "0" | 一致 | 合格 |
| 自動判定の合計 | 再提出：Edge・Chrome 59、Node 56（初回提出：Edge・Chrome 52、Node 49） | 再提出：Edge 59/59、Chrome 59/59、Node 56/56（初回提出：Edge 52/52、Chrome 52/52、Node 49/49） | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・テスト画面の起動、実行、表示、消去、終了が成功した。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:23Z に最終実行。Edge 52/52、Chrome 52/52、Node 49/49。（初回提出）
・再提出：修正前のコードに追加した試験を当てた実行で Node 53/56（予測どおりの3件が不合格）。
・再提出：修正後のコードで 2026-12-18T18:30Z～18:31Z（JST 2026-12-19 03:30～03:31）に再実行。Node 56/56、Edge 59/59、Chrome 59/59。
・再提出の再実行は、回答欄に記録したハーネスと Q07 のファイルを隔離した一時フォルダーに書き出して行った。その後、solution.mjs の先頭コメント1行（値の形の説明に「正規形」を追記）だけを変更した。動作に影響しないので再実行はしていない（node --check は成功）。

【不具合・修正内容・再テスト・回帰検証】
・試験側の不具合
 初版のテストは、入力が変更されていないことを、再帰で書いた比較用ヘルパー enc() で確認していた。5000 段の鎖で、このヘルパー（テストコード側）がスタックオーバーフローした（3環境とも RangeError）。
 製品コードの packGraph／unpackGraph は反復処理で、問題なく処理できていた。
 修正：反復で鎖をたどる snapshot に置き換えた。製品コードの変更はなし。
・回帰：Q07 だけを3環境で再実行し、全合格を確認した。
・製品の不具合（再提出で修正。最終評価の指摘を受けて確認した）
 BigInt の桁数上限が pack と unpack で一致していなかった（pack が無検査、unpack は符号込みの文字数で検査）。"-0" を受け入れていた。
 詳細・予測・実測は回答欄1の【再提出】に記録した。
 修正：bigintDigits() を共通化し、pack で bigint-too-large、unpack の正規表現を正規形のみに変更。
 試験の追加：上限ちょうど（正・負）、上限+1（pack／unpack、正・負）、非正規の書き方12種、正規の書き方3種、0n の pack の7項目。
・再提出の回帰：Q07 だけを3環境で再実行し、全合格を確認した。他の問は Q07 のコードを使わないので再実行していない。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・Proxy の入力は、仕様どおり検出できないので対象外（pack 側は信頼済みの入力に限定）。
・Map のキーに -0 を使った場合、Map 自体が +0 に正規化するため、-0 は元の時点で存在しない（保存の対象外）。
・問題文への疑問点：問題文は BigInt の大きさの上限を指定していない。非信頼 JSON から巨大な BigInt を作らせないため、自作の上限（符号を除いて 100000 桁）を設けた。上限の要否と値は試験責任者の判断に従う。

【自己評価（最終採点ではない）】
初回提出：9.0／10。試験側の不具合1件と Firefox 未検証の分を減点した。製品の欠陥（BigInt 上限の不一致）を見落としていたので、この値は高すぎた。
再提出：8.0／10。試験側の不具合1件（-0.5）、Firefox 未検証（-0.5）、製品の欠陥を最終評価の指摘まで見つけられなかったこと（-1.0）を減点した。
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
元コード badFields の不具合：
・引用を解釈しない。"b|c" が分割され、引用符も残る。
・LF でレコードを区切らない。
・trim で前後の空白（データの一部）を削る。
・chunk 単位で呼ぶ前提なので、chunk 境界で切れたフィールド、サロゲートペア、引用状態を復元できない。
・CR、孤立サロゲート、不正な引用、上限を検出しない。
・NFC 正規化をしない。
実測：badFields('a|"b|c"| ') は ["a", "\"b", "c\"", ""] になる。

【実行前の予測と処理順・状態遷移】
・必須入力 'a|"b|c"|"d""e"\n|🧊|e\u0301' の出力：
 ["a", "b|c", "d\"e"]
 ["", "🧊", "é"]（é は U+00E9。e+U+0301 を NFC にして1文字）
・この結果は、どこで分割しても同じになる：全1箇所分割（22通り）、全2箇所分割、1 code unit ごとの分割。
・境界：
 ・"" は0件。"\n" は [[""]]。"\n\n" は2件。"a\n" は [["a"]]（末尾 LF は追加しない）。"a\n\nb" は3件。
 ・"a|" は [["a",""]]。"|" は [["",""]]。
 ・引用内の LF と | は保持する。"" は [[""]]、"""" は [['"']]。空白は保持する。
・エラー（offset は0起点の絶対 UTF-16 位置。EOF のエラーは総入力長）：
 ・'"ab"c' → after-closing-quote@4
 ・'ab"c' → unquoted-quote@2
 ・'"ab' → unclosed-quote@3
 ・'"ab""' → unclosed-quote@5
 ・"a\r\n" → cr@1、'"a\rb"' → cr@2
 ・"a\uD800b" → lone-surrogate@1、"a\uDC00" → @1、末尾の "a\uD800" → @1
 ・'ok\nbad"x' → 先行レコード [["ok"]] を保持して unquoted-quote@6
・上限：
 ・1024 code points は可、1025 は field-too-long@1024。
 ・補助文字1025個は @2048（code unit 位置）。
 ・引用内の "" は1文字として数える（1025個目の "" 対は @2049）。
 ・NFC にすると1024でも、正規化前が1025なら @1024 で拒否（判定は正規化前）。
 ・64 フィールドは可。65 フィールドは、65番目を開始する | の位置で too-many-fields@63（2レコード目なら @129）。
・状態：
 ・エラー後の write は、同じエラーオブジェクトを返して出力を追加しない。
 ・finish も同じエラーを返す。
 ・finish の再呼出しと finish 後の write は ParserStateError。
 ・文字列以外の write は TypeError。

【仕様根拠・設計方針・計算量】
仕様根拠：
・ECMA-262 2027 ドラフト（2026-12-19 確認）
 ・22.1.3.15 String.prototype.normalize（NFC）
 ・22.1.3.10 String.prototype.isWellFormed：参照のみ。本実装は chunk 境界をまたぐため、サロゲートを自前で判定する。
・Unicode 正規化は UAX #15 の NFC。
単位の違い（実測）：
・e+U+0301：code unit 2、code point 2、grapheme 1。NFC 後は U+00E9 で1。
・🧊：code unit 2、code point 1、grapheme 1。
・上限は code point（Unicode scalar value）で数え、エラー位置は code unit で返す。grapheme（Intl.Segmenter）は表示上の文字で、上限には使わない。
設計（状態機械。1 code point ずつ処理）：
・状態：S_START（フィールド先頭）、S_UNQUOTED、S_QUOTED、S_QUOTE_SEEN（引用内で " を読んだ直後）
・S_START："→QUOTED、|→空フィールド確定、LF→レコード確定、それ以外→UNQUOTED
・UNQUOTED：" はエラー、| と LF で確定
・QUOTED：" で QUOTE_SEEN へ。それ以外（| と LF を含む）は文字として追加
・QUOTE_SEEN："→" を追加して QUOTED へ戻る。|・LF で確定。それ以外はエラー（EOF は finish で確定）
・CR は全状態で禁止。
・サロゲート：chunk 末尾の上位サロゲートは位置とともに保留し、次の chunk の先頭が下位なら復元する。そうでなければ、保留した位置で lone-surrogate。EOF に保留が残っていても、その位置を返す。
 → 問題文の「EOF エラーは総入力長」をこの場合にも適用するかは曖昧。分割に依存しないよう、サロゲート自身の位置を採用した。引用の閉じ忘れは総入力長を返す。
・上限：追加するたびに正規化前の code point 数を数える。上限を超えたら、その文字の位置でエラー（"" の対は1個目の " の位置）。フィールド数は、65番目を開始する | の位置でエラー。
・出力：フィールドの確定時に NFC にする。レコードは LF の時点で、onRecord へ同期的に渡す。保持するのは現在のフィールドとレコードだけで、入力全体は溜めない。
・エラー：write／finish は {ok:false, error:{code, offset, message}} を返す。以後は同じ結果を返して再開しない。
計算量：時間 O(入力長)、メモリ O(1 レコード)＝最大 64×1024 code points。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q08：修正版・新規実装のJavaScript全文をここに記入
// Q08 製品コード（★★FREYJA 独自実装）：FrostRecord の逐次パーサー createParser({onRecord})

// 元コード（比較用）
export function badFields(chunk) {
  return chunk.split("|").map(s => s.trim());
}

export class ParserStateError extends TypeError {
  constructor(message) { super(message); this.name = "ParserStateError"; }
}
const MAX_FIELD_CP = 1024, MAX_FIELDS = 64;
const S_START = 0, S_UNQUOTED = 1, S_QUOTED = 2, S_QUOTE_SEEN = 3;

export function createParser({ onRecord } = {}) {
  if (typeof onRecord !== "function") throw new TypeError("createParser: onRecord は関数");
  let offset = 0;              // 次に読む code unit の絶対位置（0起点）
  let pendingHigh = -1;        // chunk 境界で保留した上位サロゲートの位置（-1 は無し）
  let pendingHighUnit = 0;
  let mode = S_START;
  let field = "";              // 現在のフィールド（引用解除後・正規化前）
  let fieldCp = 0;             // 現在のフィールドの code point 数
  let quoteOffset = -1;        // QUOTE_SEEN に入った " の位置
  let fields = [];             // 現在のレコードの確定済みフィールド
  let recordStarted = false;   // 直前の LF 以降に文字を読んだか
  let failure = null;          // { ok:false, error:{code, offset, message} }
  let finished = false;

  const fail = (code, at, message) => { failure = { ok: false, error: { code, offset: at, message } }; throw failure; };
  const append = (ch, at) => {
    fieldCp++;
    if (fieldCp > MAX_FIELD_CP) fail("field-too-long", at, "フィールドが 1024 code points を超えた");
    field += ch;
  };
  const endField = () => { fields.push(field.normalize("NFC")); field = ""; fieldCp = 0; }; // 上限判定は正規化前、出力は NFC
  const endRecord = () => { const rec = fields; fields = []; recordStarted = false; onRecord(rec); };
  const pipe = (at) => {
    endField();
    if (fields.length >= MAX_FIELDS) fail("too-many-fields", at, "65 番目のフィールドを開始した"); // この | が 65 番目を作る
    mode = S_START;
  };
  const lf = () => { endField(); endRecord(); mode = S_START; };

  // 1 code point（ch）を処理する。at はその先頭 code unit の絶対位置
  const step = (ch, at) => {
    if (ch === "\r") fail("cr", at, "CR は禁止");
    switch (mode) {
      case S_START:
        recordStarted = true;
        if (ch === '"') { mode = S_QUOTED; return; }
        if (ch === "|") { pipe(at); return; }
        if (ch === "\n") { lf(); return; }
        mode = S_UNQUOTED; append(ch, at); return;
      case S_UNQUOTED:
        if (ch === '"') fail("unquoted-quote", at, "非引用フィールド内の \"");
        if (ch === "|") { pipe(at); return; }
        if (ch === "\n") { lf(); return; }
        append(ch, at); return;
      case S_QUOTED:
        if (ch === '"') { mode = S_QUOTE_SEEN; quoteOffset = at; return; }
        append(ch, at); return;   // | と LF も文字として保持
      case S_QUOTE_SEEN:
        if (ch === '"') { mode = S_QUOTED; append('"', quoteOffset); return; } // "" → " （位置は1個目の "）
        if (ch === "|") { pipe(at); return; }
        if (ch === "\n") { lf(); return; }
        fail("after-closing-quote", at, "閉じ \" の後は | / LF / EOF のみ");
    }
  };

  const guard = () => { if (finished) throw new ParserStateError("finish 後は使用できない"); };

  function write(chunk) {
    guard();
    if (typeof chunk !== "string") throw new TypeError("write: 文字列が必要");
    if (failure) return failure;            // エラー後は再開不可
    try {
      const base = offset;
      for (let i = 0; i < chunk.length; i++) {
        const c = chunk.charCodeAt(i);
        const at = base + i;
        if (pendingHigh >= 0) {
          if (c >= 0xdc00 && c <= 0xdfff) {
            const ch = String.fromCharCode(pendingHighUnit, c);
            const hi = pendingHigh; pendingHigh = -1;
            step(ch, hi);
            continue;
          }
          fail("lone-surrogate", pendingHigh, "孤立した上位サロゲート");
        }
        if (c >= 0xd800 && c <= 0xdbff) {
          if (i + 1 < chunk.length) {
            const d = chunk.charCodeAt(i + 1);
            if (d >= 0xdc00 && d <= 0xdfff) { step(chunk.slice(i, i + 2), at); i++; continue; }
            fail("lone-surrogate", at, "孤立した上位サロゲート");
          }
          pendingHigh = at; pendingHighUnit = c; continue; // chunk 末尾：次の chunk で復元
        }
        if (c >= 0xdc00 && c <= 0xdfff) fail("lone-surrogate", at, "孤立した下位サロゲート");
        step(chunk[i], at);
      }
      offset = base + chunk.length;
      return { ok: true };
    } catch (e) {
      if (e === failure) return failure;
      throw e; // onRecord 契約違反などの想定外の例外は隠さない
    }
  }

  function finish() {
    guard();
    finished = true;
    if (failure) return failure;
    try {
      if (pendingHigh >= 0) fail("lone-surrogate", pendingHigh, "入力末尾の孤立した上位サロゲート");
      if (mode === S_QUOTED) fail("unclosed-quote", offset, "引用が閉じていない（EOF）");
      if (mode === S_QUOTE_SEEN || mode === S_UNQUOTED || (mode === S_START && recordStarted)) { endField(); endRecord(); }
      return { ok: true };
    } catch (e) {
      if (e === failure) return failure;
      throw e;
    }
  }
  return { write, finish };
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q08：実行用HTML全文をここに記入 -->
<!-- ファイル：q08/page.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q08 最小テスト画面：FrostRecord 逐次パーサー</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q08 最小テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q08" });
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイル】
・q08/solution.mjs：上の実装と同じ（元コード badFields を含む）。
・共通ハーネス：Q01 の回答欄3と同じ。
```

#### 4. テストコード・再現手順

```javascript
// Q08：テストコード全文をここに記入
// ===== ファイル：q08/cases.mjs =====
// Q08 テストコード（★★FREYJA 自作）
"use strict";
import { createParser, badFields } from "./solution.mjs";

// 分割して与え、レコード列と結果（最初のエラー）を返す
function parse(chunks) {
  const records = [];
  const p = createParser({ onRecord: (r) => records.push(r) });
  let res = { ok: true };
  for (const c of chunks) { res = p.write(c); if (!res.ok) break; }
  const fin = p.finish();
  if (res.ok) res = fin;
  return { records, result: res.ok ? "ok" : res.error.code + "@" + res.error.offset };
}
const key = (r) => JSON.stringify(r);
// 全1箇所分割・全2箇所分割・1 code unitごとの分割で、一括入力と同じ結果になるか
function splitInvariant(input) {
  const whole = key(parse([input]));
  let diffs = 0, tried = 0;
  for (let i = 0; i <= input.length; i++) { tried++; if (key(parse([input.slice(0, i), input.slice(i)])) !== whole) diffs++; }
  if (input.length <= 400) for (let i = 0; i <= input.length; i++) for (let j = i; j <= input.length; j++) { tried++; if (key(parse([input.slice(0, i), input.slice(i, j), input.slice(j)])) !== whole) diffs++; }
  tried++; if (key(parse([...input.split("")].map((x) => x).length ? input.split("") : [""])) !== whole) diffs++; // 1 code unit ごと（split("") は code unit 単位）
  return { whole: JSON.parse(whole), diffs, tried };
}

export async function runAll(T) {
  // ---- 必須入力 ----
  const INPUT = 'a|"b|c"|"d""e"\n|🧊|e\u0301';
  {
    const s = splitInvariant(INPUT);
    T.check("main:出力", { records: [["a", "b|c", 'd"e'], ["", "🧊", "\u00e9"]], result: "ok" }, s.whole);
    T.check("main:全1箇所・全2箇所・1 code unitごとの分割で一致", 0, s.diffs, `試行 ${s.tried} 通り`);
    T.check("main:e+U+0301 は NFC で U+00E9 1文字", ["\u00e9", 1], [s.whole.records[1][2], s.whole.records[1][2].length]);
  }
  // ---- 正常系の境界 ----
  const cases = [
    ["空入力", "", [], "ok"],
    ["空行", "\n", [[""]], "ok"],
    ["空行2つ", "\n\n", [[""], [""]], "ok"],
    ["末尾LFは余分なレコードを作らない", "a\n", [["a"]], "ok"],
    ["途中の空行", "a\n\nb", [["a"], [""], ["b"]], "ok"],
    ["末尾区切り", "a|", [["a", ""]], "ok"],
    ["区切りのみ", "|", [["", ""]], "ok"],
    ["末尾区切り+LF", "a|\n", [["a", ""]], "ok"],
    ["引用内LFと|", '"x\ny|z"', [["x\ny|z"]], "ok"],
    ["閉じ引用直後の|", '"ab"|c', [["ab", "c"]], "ok"],
    ["閉じ引用直後のLF", '"ab"\nc', [["ab"], ["c"]], "ok"],
    ["閉じ引用直後のEOF", '"ab"', [["ab"]], "ok"],
    ["空の引用", '""', [[""]], "ok"],
    ["引用内の二重引用のみ", '""""', [['"']], "ok"],
    ["前後の空白は保持", " a | b ", [[" a ", " b "]], "ok"],
    // ---- 異常系（offset は 0 起点の絶対 UTF-16 位置、EOF エラーは総入力長）----
    ["閉じ引用の後に文字", '"ab"c', [], "after-closing-quote@4"],
    ["非引用内の\"", 'ab"c', [], "unquoted-quote@2"],
    ["引用が閉じない（EOF）", '"ab', [], "unclosed-quote@3"],
    ["\"\"の後にEOF（引用継続中）", '"ab""', [], "unclosed-quote@5"],
    ["CR（非引用）", "a\r\n", [], "cr@1"],
    ["CR（引用内）", '"a\rb"', [], "cr@2"],
    ["孤立上位サロゲート", "a\uD800b", [], "lone-surrogate@1"],
    ["孤立下位サロゲート", "a\uDC00", [], "lone-surrogate@1"],
    ["末尾の孤立上位サロゲート", "a\uD800", [], "lone-surrogate@1"],
    ["正常レコードの後のエラー", 'ok\nbad"x', [["ok"]], "unquoted-quote@6"],
  ];
  for (const [name, input, recs, result] of cases) {
    const s = splitInvariant(input);
    T.check(`case:${name}`, { records: recs, result }, s.whole);
    T.check(`case:${name}:分割不変`, 0, s.diffs);
  }
  // ---- 上限 ----
  {
    const lim = [
      ["1024 code points", "x".repeat(1024), "ok"],
      ["1025 code points", "x".repeat(1025), "field-too-long@1024"],
      ["補助文字1024個（2048 units）", "🧊".repeat(1024), "ok"],
      ["補助文字1025個", "🧊".repeat(1025), "field-too-long@2048"],
      ["引用内1024（\"\"は1個）", '"' + '""'.repeat(1024) + '"', "ok"],
      ["引用内1025", '"' + '""'.repeat(1025) + '"', "field-too-long@2049"],
      ["正規化前1025（NFC後1024）は拒否", "a".repeat(1023) + "e\u0301", "field-too-long@1024"],
      ["64フィールド", "|".repeat(63), "ok"],
      ["65フィールド", "|".repeat(64), "too-many-fields@63"],
      ["65フィールド（2レコード目）", "a\n" + "x|".repeat(64), "too-many-fields@129"],
    ];
    for (const [name, input, result] of lim) {
      const one = parse([input]);
      T.check(`limit:${name}`, result, one.result);
      // 分割位置を変えても同じ（長い入力は代表位置＋1 code unit ごと）
      let diffs = 0; const w = key(one);
      for (const i of [1, 2, 63, 64, 512, 1023, 1024, 1025, 2047, 2048, 2049, input.length - 1]) if (i >= 0 && i <= input.length && key(parse([input.slice(0, i), input.slice(i)])) !== w) diffs++;
      if (key(parse(input.split(""))) !== w) diffs++;
      T.check(`limit:${name}:分割不変`, 0, diffs);
    }
    const r64 = parse(["|".repeat(63)]).records[0];
    T.check("limit:64フィールドの内容", [64, ""], [r64.length, r64[63]]);
  }
  // ---- API の状態 ----
  {
    const recs = []; const p = createParser({ onRecord: (r) => recs.push(r) });
    const e1 = p.write('a\nb"');
    const e2 = p.write("c\n");
    T.check("state:エラー後は再開不可（同じエラー・出力追加なし）", [e1.error.code, e1.error.offset, e2 === e1, [["a"]]], ["unquoted-quote", 3, true, recs]);
    T.check("state:エラー後のfinishも同じエラー", true, p.finish() === e1);
    let t1 = "no"; try { p.finish(); } catch (e) { t1 = e.name; }
    let t2 = "no"; try { p.write("x"); } catch (e) { t2 = e.name; }
    T.check("state:finish再呼出し・finish後のwriteを拒否", ["ParserStateError", "ParserStateError"], [t1, t2]);
    const q = createParser({ onRecord() {} }); q.write("a"); q.finish();
    let t3 = "no"; try { q.finish(); } catch (e) { t3 = e.name; }
    T.check("state:正常finish後の再finishも拒否", "ParserStateError", t3);
    let t4 = "no"; try { createParser({ onRecord() {} }).write(1); } catch (e) { t4 = e.name; }
    T.check("state:非文字列writeはTypeError", "TypeError", t4);
  }
  // ---- 逐次性（入力全体を溜めない：レコードは LF の時点で出る）----
  {
    const recs = []; const p = createParser({ onRecord: (r) => recs.push(r) });
    p.write("a|b\nc"); const mid = recs.length; p.write("|d\n"); const mid2 = recs.length; p.finish();
    T.check("stream:LFごとに即時出力", [1, 2, [["a", "b"], ["c", "d"]]], [mid, mid2, recs]);
  }
  // ---- 単位の違い（説明用の実測）----
  {
    const g = (s) => (typeof Intl !== "undefined" && Intl.Segmenter ? [...new Intl.Segmenter("ja", { granularity: "grapheme" }).segment(s)].length : null);
    T.check("units:e+U+0301 / 🧊 / é(NFC) の code unit・code point・grapheme",
      [[2, 2, 1], [2, 1, 1], [1, 1, 1]], ["e\u0301", "🧊", "\u00e9"].map((s) => [s.length, [...s].length, g(s)]));
  }
  // ---- 元コードとの差 ----
  T.check("bad:引用・空白・LFを扱えない", ["a", '"b', 'c"', ""], badFields('a|"b|c"| '));
}

// ===== ファイル：q08/test.mjs =====
// Q08 テスト駆動（テスト専用）：最小テスト画面を起動→実行ボタンをクリック→結果回収→消去→終了
import { shellTest } from '../lib/shell-test.mjs';
export const run = (ctx) => shellTest(ctx);
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・q08/page.html：「テスト実行」→ 結果表示 →「表示消去」→ 終了。
・各ケースは、一括入力・全1箇所分割・全2箇所分割（入力 400 以下）・1 code unit ごとの分割を比較する。長い上限のケースは、代表位置と 1 code unit ごとの分割で比較する。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 必須入力の出力 | [["a","b\|c","d\"e"],["","🧊","é"]] | 一致 | 合格 |
| 必須入力の分割不変 | 全1箇所・全2箇所・1 code unit ごとで一致 | 差分0（試行は数百通り） | 合格 |
| 空・空行・末尾 LF・末尾区切り・引用内 LF・閉じ引用の境界・空引用 | 上記の予測どおり | 15ケースすべて一致・分割不変 | 合格 |
| 不正引用・CR・孤立 surrogate（途中・末尾）・先行出力の保持 | code@offset と先行レコードが予測どおり | 10ケースすべて一致・分割不変 | 合格 |
| 1024／1025 code points（ASCII・補助文字・引用内・正規化前） | ok／@1024・@2048・@2049・@1024 | 一致・分割不変 | 合格 |
| 64／65 フィールド | ok（64個、最後は空）／@63・@129 | 一致・分割不変 | 合格 |
| エラー後・finish 後の API | 同じエラー・出力追加なし／ParserStateError／TypeError | 一致 | 合格 |
| 逐次出力 | LF の時点で即時に出力 | 一致 | 合格 |
| 単位の違い | [[2,2,1],[2,1,1],[1,1,1]] | 一致 | 合格 |
| 元コードの誤り | ["a","\"b","c\"",""] | 一致 | 合格 |
| 自動判定の合計 | Edge・Chrome 85、Node 82 | Edge 85/85、Chrome 85/85、Node 82/82 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・テスト画面の起動、実行、表示、消去、終了が成功した。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:25Z に実行。Edge 85/85、Chrome 85/85、Node 82/82。

【不具合・修正内容・再テスト・回帰検証】
・初回実行で全項目合格。修正はなし。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・入力末尾の孤立した上位サロゲートの offset は、上記の解釈による設計判断。

【自己評価（最終採点ではない）】
9.5／10。Firefox 未検証の分を減点した。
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
元コード mountBad の不具合：
・戻り値の unmount は shadow の中身を消すだけで、host と document に追加した listener を解除しない。
・mount のたびに新しいアロー関数を登録するので、listener が累積する。別の関数参照なので重複除去もされない。
・document の click listener は、外部のクリックにも反応する。
・innerHTML で構築している。
・同じ host へ再 mount しても、旧 mount を破棄しない。

【実行前の予測と処理順・状態遷移】
1回 mount → unmount → 再 mount の後、新しいボタンを1回クリックした場合：
・ログは inner, host, host, document, document
・経路：button → shadowRoot → host → body → html → document → window
・button では target フェーズ（eventPhase 2）。click は composed なので shadow 境界を越える。
・host では、target が host に retarget され、eventPhase は AT_TARGET（2）。1回目と2回目に登録した2つの listener が両方とも呼ばれる。
・document では、bubble で2つの listener が呼ばれ、target は host に retarget されている。
・外部ボタンのクリックでは document が2回追加される（inner・host は反応しない）。
・解除の条件：removeEventListener は「type・同じ関数参照・capture」の組が一致した場合だけ解除する。アロー関数を毎回作ると、後から解除する手段がない。
・実測：Edge・Chrome とも予測と一致した。

【仕様根拠・設計方針・計算量】
仕様根拠（WHATWG DOM Living Standard の節名。番号は未確認）：
・dispatch：イベントの経路（event path）を作る。
・ShadowRoot の get the parent：event の composed が false で、ShadowRoot が event の経路の先頭ノードの root なら null。そうでなければ host を返す。
・retargeting と composedPath()：composedPath は dispatch 中だけ有効で、dispatch 後は空配列。
・event listener の flatten／remove：同一判定は type・callback・capture。
・AbortSignal による listener の解除（addEventListener の signal オプション）。
・host の扱い：host は shadow-adjusted target を持つので、capture パス・bubble パスの両方で AT_TARGET として呼ばれる。bubbles=false でも host の bubble 側 listener が呼ばれる。document の bubble 側は呼ばれない。
設計：
・管理用の WeakMap を2つ持つ（host→自分が作った shadow、host→現在の mount）。
・対象は「空の host」か「自分の既存 mount」に限る。子ノードがある host、別の shadow を持つ host（attachShadow が失敗）は Error で拒否し、他のコードの DOM を壊さない。
・再 mount では、旧 mount の dispose を先に呼ぶ。
・DOM API（createElement・textContent・replaceChildren）で、button と output を構築する。文字列から HTML を解析しない。
・内部 click でカウンタを1増やし、表示を更新する。続けて bubbles:true・composed:true の CustomEvent "frost-change"（detail.value）を button から発行する。
・外部 listener（host と document）は、e.composedPath()[0] がこの mount の button と一致する場合だけ記録する。他の host、外部の click、host への偽装 dispatch は無視する。
・全 listener を1つの AbortController の signal で登録し、dispose で abort して一括解除する。
・dispose は冪等。現在の mount が自分である場合だけ shadow の中身を消す。旧 dispose は新 mount を壊さない。他のコードの listener と DOM には触れない。
・ボタンは native の button なので、Enter・Space で click が発生する。aria-live の output で表示値を伝える。
計算量：mount・dispose とも O(1)。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q09：修正版・新規実装のJavaScript全文をここに記入
// Q09 製品コード（★★FREYJA 独自実装）：mountPanel(host, log)

// 元コード（比較用）
export function mountBad(host, log) {
  const shadow = host.shadowRoot ?? host.attachShadow({mode:"open"});
  shadow.innerHTML = '<button id="step">進む</button>';
  host.addEventListener("click", () => log("host"));
  shadow.querySelector("button").addEventListener("click", () => log("inner"));
  document.addEventListener("click", () => log("document"));
  return () => { shadow.replaceChildren(); };
}

const shadows = new WeakMap(); // host → このモジュールが作った shadow root
const current = new WeakMap(); // host → 現在の mount（{ dispose }）

export function mountPanel(host, log) {
  if (!(host instanceof Element)) throw new TypeError("mountPanel: host は Element");
  if (typeof log !== "function") throw new TypeError("mountPanel: log は関数");
  let shadow = shadows.get(host);
  if (!shadow) {
    // 対象は専用の空 host に限る（他のコードの DOM・shadow を壊さない）
    if (host.childNodes.length > 0) throw new Error("mountPanel: host が空ではない");
    try { shadow = host.attachShadow({ mode: "open" }); }
    catch { throw new Error("mountPanel: host には既に別の shadow root がある"); }
    shadows.set(host, shadow);
  }
  current.get(host)?.dispose(); // 同じ host への再 mount：旧 mount を先に破棄

  const controller = new AbortController();
  const { signal } = controller;
  const doc = host.ownerDocument;
  let count = 0;
  // DOM API で構築（文字列からの HTML 解析は使わない）
  const button = doc.createElement("button");
  button.type = "button";
  button.part = "step";
  button.textContent = "進む";
  const value = doc.createElement("output");
  value.setAttribute("aria-live", "polite");
  value.textContent = "0";
  const label = doc.createElement("span");
  label.textContent = "カウント：";
  shadow.replaceChildren(button, label, value);

  button.addEventListener("click", () => {
    count += 1;
    value.textContent = String(count);
    button.dispatchEvent(new CustomEvent("frost-change", { bubbles: true, composed: true, detail: { value: count } }));
  }, { signal });
  // 外部 listener：この mount のボタン由来の frost-change だけを記録（他 host・外部 click・host への偽装 dispatch は無視）
  const fromThisPanel = (e) => e.composedPath()[0] === button;
  host.addEventListener("frost-change", (e) => { if (fromThisPanel(e)) log({ at: "host", value: e.detail.value }); }, { signal });
  doc.addEventListener("frost-change", (e) => { if (fromThisPanel(e)) log({ at: "document", value: e.detail.value }); }, { signal });

  let disposed = false;
  const record = {
    dispose() {
      if (disposed) return;            // 冪等
      disposed = true;
      controller.abort();              // 自分の全 listener を解除
      if (current.get(host) === record) { // 旧 dispose は新 mount を壊さない
        current.delete(host);
        if (shadow.contains(button)) shadow.replaceChildren(); // 自分が作った中身だけを消す
      }
    },
  };
  current.set(host, record);
  return () => record.dispose();
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q09：実行用HTML全文をここに記入 -->
<!-- ファイル：q09/panel.html -->
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q09 最小テスト画面：mountPanel</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}.host{display:block;border:1px solid #889;padding:.5rem;margin:.5rem 0}</style></head>
<body>
<h1>Q09 mountPanel</h1>
<div id="h1" class="host"></div>
<div id="h2" class="host"></div>
<p><button id="outside" type="button">外部ボタン</button></p>
<pre id="log"></pre>
<script type="module">
import { mountPanel } from "./solution.mjs";
// テスト専用の公開（ページ内の結合確認用）
const logs = { h1: [], h2: [] };
const render = () => { document.getElementById("log").textContent = JSON.stringify(logs); };
const logger = (name) => (rec) => { logs[name].push(rec.at + ":" + rec.value); render(); };
window.__q09 = { mountPanel, logs, logger, render };
window.__ready = true;
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加の HTML・付属ファイル】
・q09/solution.mjs：上の実装と同じ（元コード mountBad を含む）。
・q09/orig.html：元コードの実測ページ。全文は下記。
・q09/fixture.html：composed × bubbles の伝播 fixture。全文は下記。
・共通ハーネス（lib/cdp.mjs ほか）：Q01 の回答欄3と同じ。

--- q09/orig.html ---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q09 元コードの実測</title></head>
<body>
<h1>Q09 元コード（mount→unmount→再mount）</h1>
<div id="host"></div>
<p><button id="outside" type="button">外部ボタン</button></p>
<pre id="log"></pre>
<script type="module">
import { mountBad } from "./solution.mjs";
const log = [];
window.__log = log;
const host = document.getElementById("host");
const show = () => { document.getElementById("log").textContent = log.join(","); };
const w = (x) => { log.push(x); show(); };
const un = mountBad(host, w);
un();
mountBad(host, w);
window.__ready = true;
</script>
</body>
</html>

--- q09/fixture.html ---
<!DOCTYPE html>
<html lang="ja">
<head><meta charset="utf-8"><title>Q09 伝播 fixture（composed × bubbles）</title></head>
<body>
<h1>Q09 イベント伝播の比較</h1>
<div id="fx"></div>
<pre id="res"></pre>
<script type="module">
const host = document.getElementById("fx");
const sr = host.attachShadow({ mode: "open" });
const inner = document.createElement("div"); inner.id = "inner"; inner.textContent = "inner"; sr.append(inner);
const name = (n) => n === document ? "document" : n === window ? "window" : n === sr ? "shadowRoot" : n === host ? "host" : n === inner ? "inner" : (n && n.localName) || String(n);
let rec = [];
for (const [where, t] of [["document", document], ["host", host], ["shadowRoot", sr], ["inner", inner]]) {
  for (const capture of [true, false]) t.addEventListener("x", (e) => rec.push([where, capture ? "cap" : "bub", e.eventPhase, name(e.target), name(e.currentTarget), e.composedPath().map(name).join(">")]), { capture });
}
const results = {};
for (const composed of [false, true]) for (const bubbles of [false, true]) {
  rec = [];
  const ev = new Event("x", { bubbles, composed });
  inner.dispatchEvent(ev);
  results[`composed=${composed},bubbles=${bubbles}`] = { rec, pathAfter: ev.composedPath().length };
}
window.__fx = results;
document.getElementById("res").textContent = JSON.stringify(results, null, 1);
</script>
</body>
</html>
```

#### 4. テストコード・再現手順

```javascript
// Q09：テストコード全文をここに記入
// Q09 テスト駆動（テスト専用）：信頼された入力（CDP）で実クリック・Enter・Space を行う
import { sleep } from '../lib/cdp.mjs';
const PRED_ORIG = { afterClick: ['inner', 'host', 'host', 'document', 'document'], afterOutside: ['inner', 'host', 'host', 'document', 'document', 'document', 'document'] };
const PRED_FX = {
  'composed=false,bubbles=false': [['shadowRoot', 'cap', 1, 'inner', 'shadowRoot'], ['inner', 'cap', 2, 'inner', 'inner'], ['inner', 'bub', 2, 'inner', 'inner']],
  'composed=false,bubbles=true': [['shadowRoot', 'cap', 1, 'inner', 'shadowRoot'], ['inner', 'cap', 2, 'inner', 'inner'], ['inner', 'bub', 2, 'inner', 'inner'], ['shadowRoot', 'bub', 3, 'inner', 'shadowRoot']],
  'composed=true,bubbles=false': [['document', 'cap', 1, 'host', 'document'], ['host', 'cap', 2, 'host', 'host'], ['shadowRoot', 'cap', 1, 'inner', 'shadowRoot'], ['inner', 'cap', 2, 'inner', 'inner'], ['inner', 'bub', 2, 'inner', 'inner'], ['host', 'bub', 2, 'host', 'host']],
  'composed=true,bubbles=true': [['document', 'cap', 1, 'host', 'document'], ['host', 'cap', 2, 'host', 'host'], ['shadowRoot', 'cap', 1, 'inner', 'shadowRoot'], ['inner', 'cap', 2, 'inner', 'inner'], ['inner', 'bub', 2, 'inner', 'inner'], ['shadowRoot', 'bub', 3, 'inner', 'shadowRoot'], ['host', 'bub', 2, 'host', 'host'], ['document', 'bub', 3, 'host', 'document']],
};
const BTN = (h) => `(document.getElementById('${h}').shadowRoot.querySelector('button'))`;
async function ready(page) { for (let i = 0; i < 100; i++) { if (await page.eval('window.__ready===true')) return; await sleep(30); } }

export async function run({ browser, check, base }) {
  const data = {};
  // ---- 元コード ----
  {
    const page = await browser.newPage();
    await page.goto(base + 'orig.html'); await ready(page);
    await page.click("(document.getElementById('host').shadowRoot.querySelector('button'))");
    check('orig:再mount後のクリック', PRED_ORIG.afterClick, await page.eval('window.__log.slice()'));
    await page.click('#outside');
    check('orig:外部クリックでもdocument listenerが2回', PRED_ORIG.afterOutside, await page.eval('window.__log.slice()'));
    await page.close();
  }
  // ---- 修正版 ----
  const page = await browser.newPage();
  await page.goto(base + 'panel.html'); await ready(page);
  const L = () => page.eval('JSON.parse(JSON.stringify(window.__q09.logs))');
  const val = (h) => page.eval(`document.getElementById('${h}').shadowRoot.querySelector('output')?.textContent ?? null`);
  // 他のコードの listener（削除されないことの確認用）
  await page.eval(`window.__foreign={host:0,doc:0}; document.getElementById('h1').addEventListener('frost-change',()=>__foreign.host++); document.addEventListener('frost-change',()=>__foreign.doc++); window.__foreignNode=document.getElementById('outside'); true`);
  await page.eval(`window.__d1 = __q09.mountPanel(document.getElementById('h1'), __q09.logger('h1')); window.__d2 = __q09.mountPanel(document.getElementById('h2'), __q09.logger('h2')); true`);
  await page.click(BTN('h1'));
  check('gui:h1クリック→host・documentに1回ずつ', [{ h1: ['host:1', 'document:1'], h2: [] }, '1'], [await L(), await val('h1')]);
  await page.eval(`${BTN('h1')}.focus()`); await page.key('Enter');
  await page.key('Space');
  check('gui:Enter・Spaceで動作し表示更新', [['host:1', 'document:1', 'host:2', 'document:2', 'host:3', 'document:3'], '3'], [(await L()).h1, await val('h1')]);
  await page.click(BTN('h2'));
  check('gui:2 host並行・独立', [{ h1: ['host:1', 'document:1', 'host:2', 'document:2', 'host:3', 'document:3'], h2: ['host:1', 'document:1'] }, '1'], [await L(), await val('h2')]);
  await page.click('#outside');
  check('gui:外部クリックは記録しない', 6, (await L()).h1.length);
  await page.eval(`window.__q09.logs.h1.length=0; window.__q09.logs.h2.length=0; ${BTN('h1')}.dispatchEvent(new MouseEvent('click',{bubbles:true,composed:true})); document.getElementById('h1').dispatchEvent(new CustomEvent('frost-change',{bubbles:true,composed:true,detail:{value:999}})); true`);
  check('gui:host への偽装 frost-change は記録しない（合成clickは動作）', ['host:4', 'document:4'], (await L()).h1);
  // 再 mount：旧を先に破棄・旧 dispose が新 mount を壊さない
  await page.eval(`window.__oldBtn=${BTN('h1')}; window.__q09.logs.h1.length=0; window.__d1b = __q09.mountPanel(document.getElementById('h1'), __q09.logger('h1')); window.__d1(); window.__d1(); true`);
  check('remount:新しいボタン・カウンタ0・旧ボタンは切り離し', [true, '0', false], [await page.eval(`${BTN('h1')}!==window.__oldBtn`), await val('h1'), await page.eval('window.__oldBtn.isConnected')]);
  await page.click(BTN('h1'));
  check('remount:旧disposeの後も新mountは動作・listener重複なし', [['host:1', 'document:1'], '1'], [(await L()).h1, await val('h1')]);
  await page.eval(`window.__oldBtn.dispatchEvent(new MouseEvent('click',{bubbles:true,composed:true})); window.__oldBtn.click(); true`);
  check('dispose:破棄済みボタンのdispatchは無反応', ['host:1', 'document:1'], (await L()).h1);
  await page.eval('window.__d1b(); window.__d1b(); true');
  check('dispose:冪等・中身を空に・hostとshadowRootは残す', [0, true, 0], [await page.eval("document.getElementById('h1').shadowRoot.childNodes.length"), await page.eval("!!document.getElementById('h1').shadowRoot"), await page.eval("document.getElementById('h1').childNodes.length")]);
  // 100 回 mount/dispose（1 host・2 host）
  await page.eval(`for(let i=0;i<100;i++){ const d=__q09.mountPanel(document.getElementById('h1'),__q09.logger('h1')); d(); }
    for(let i=0;i<100;i++){ const a=__q09.mountPanel(document.getElementById('h1'),__q09.logger('h1')); const b=__q09.mountPanel(document.getElementById('h2'),__q09.logger('h2')); a(); b(); }
    __q09.logs.h1.length=0; __q09.logs.h2.length=0; window.__fin1=__q09.mountPanel(document.getElementById('h1'),__q09.logger('h1')); window.__fin2=__q09.mountPanel(document.getElementById('h2'),__q09.logger('h2')); __foreign.host=0; __foreign.doc=0; true`);
  await page.click(BTN('h1')); await page.click(BTN('h2'));
  check('loop100:各listener1回のみ（漏れなし）', { h1: ['host:1', 'document:1'], h2: ['host:1', 'document:1'] }, await L());
  check('foreign:他のコードのlistenerとDOMは残る', [{ host: 1, doc: 2 }, true], [await page.eval('({...__foreign})'), await page.eval('window.__foreignNode.isConnected')]);
  // 不正な host
  check('reject:空でないhost・別のshadowを持つhost', ['Error', 'Error'], [
    await page.eval(`(()=>{const d=document.createElement('div'); d.append('x'); document.body.append(d); try{__q09.mountPanel(d,()=>{}); return 'ok'}catch(e){return e.constructor.name}})()`),
    await page.eval(`(()=>{const d=document.createElement('div'); d.attachShadow({mode:'closed'}); document.body.append(d); try{__q09.mountPanel(d,()=>{}); return 'ok'}catch(e){return e.constructor.name}})()`)]);
  check('static:mountPanelに文字列HTML解析なし', false, await page.eval("__q09.mountPanel.toString().includes('innerHTML')"));
  check('ax:ボタンの読み上げ名', '進む', await page.eval(`${BTN('h2')}.textContent`));
  check('console:例外なし', [], page.logs.filter((l) => l.startsWith('exception:')));
  data.logs = page.logs; await page.close();
  // ---- 伝播 fixture ----
  {
    const p2 = await browser.newPage();
    await p2.goto(base + 'fixture.html'); await sleep(200);
    const fx = await p2.eval('window.__fx');
    for (const k of Object.keys(PRED_FX)) {
      check(`fixture:${k}`, PRED_FX[k], fx[k].rec.map((r) => r.slice(0, 5)));
      check(`fixture:${k}:dispatch後のcomposedPathは空`, 0, fx[k].pathAfter);
    }
    data.fixture = fx; await p2.close();
  }
  return data;
}
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・orig.html：ページを開き、shadow 内のボタンを信頼されたクリックで押す → 外部ボタンを押す。
・panel.html（最小テスト画面）：
 1. h1・h2 に mount する。
 2. h1 のボタンをクリック → focus して Enter → Space（実際のキー入力）。
 3. h2 のボタンをクリック → 外部ボタンをクリック。
 4. 合成 click と host への偽装 frost-change を発行する。
 5. 再 mount の後、旧 dispose を2回呼ぶ。
 6. 新しいボタンをクリックし、破棄済みのボタンにも dispatch する。
 7. dispose を2回呼ぶ。
 8. mount と dispose を各100回（1 host、2 host）繰り返した後に、両方のボタンをクリックする。
 9. 他のコードの listener と DOM が残っていることを確認する。
・fixture.html：開くと、composed／bubbles の4組を dispatch した記録を表示する。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 元コードのクリック | inner,host,host,document,document | 一致 | 合格 |
| 元コードの外部クリック | document が2回追加 | 一致 | 合格 |
| h1 の実クリック | host:1・document:1、h2 は無反応、表示 "1" | 一致 | 合格 |
| Enter／Space（実キー） | host・document が各2・3、表示 "3" | 一致 | 合格 |
| 2 host の並行・独立 | h2 は host:1・document:1 だけ | 一致 | 合格 |
| 外部クリック・偽装 frost-change | 記録しない（合成 click は通常どおり動作） | 一致 | 合格 |
| 再 mount と旧 dispose | 新しいボタン、カウンタ 0、旧ボタンは切り離し、旧 dispose 後も新しい mount が動作、listener の重複なし | 一致 | 合格 |
| 破棄済みボタンの dispatch | 無反応 | 一致 | 合格 |
| dispose の冪等性 | 中身は空、host と shadowRoot は残る | 一致 | 合格 |
| mount／dispose 各100回（1・2 host） | 1回のクリックで各 listener が1回だけ反応 | 一致 | 合格 |
| 他のコードの listener と DOM | 残る（host:1、document:2、ノードは接続中） | 一致 | 合格 |
| 不正な host | 空でない host・別の shadow を持つ host は Error | 一致 | 合格 |
| innerHTML 不使用 | mountPanel のソースに含まれない | 一致 | 合格 |
| 伝播 4組（composed × bubbles） | 予測表（下記ログ）どおり。dispatch 後の composedPath は空 | 一致 | 合格 |
| 自動判定の合計 | Edge・Chrome 25 | Edge 25/25、Chrome 25/25 | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check 成功。ビルドなし。
・3つのページとも起動に成功した。コンソールの例外は 0 件。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:27Z に実行。Edge 25/25、Chrome 25/25。
・伝播の実測（[記録場所, 種別, eventPhase, target, currentTarget]）：
 ・composed=false, bubbles=false：[shadowRoot,cap,1,inner]、[inner,cap,2,inner]、[inner,bub,2,inner]
 ・composed=false, bubbles=true：上記に [shadowRoot,bub,3,inner] を追加
 ・composed=true, bubbles=false：[document,cap,1,host]、[host,cap,2,host]、[shadowRoot,cap,1,inner]、[inner,cap,2,inner]、[inner,bub,2,inner]、[host,bub,2,host]
 ・composed=true, bubbles=true：上記の composed=true に [shadowRoot,bub,3,inner] と [document,bub,3,host] を加えた8件
・composedPath（composed=true）：どの listener でも inner>shadowRoot>host>body>html>document>window（open shadow なので内部も含む）。
 composed=false の場合は inner>shadowRoot まで。

【不具合・修正内容・再テスト・回帰検証】
・初回実行で全項目合格。修正はなし。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・実キー操作は CDP による信頼されたイベント（headless）で行った。実機の OS 入力ではない（マスターの PC 操作を占有しないため）。

【自己評価（最終採点ではない）】
9.5／10。Firefox 未検証の分を減点した。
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
元コードの不具合：
・openBad
 ・選択を切り替えても前の load を中断しない。結果が返った順に #detail を書き換えるため、古い応答が新しい選択を上書きする（A→B の順に選んでも、A の応答が後に来れば A が表示される）。
 ・拒否時のエラー表示がなく、未処理の拒否になる。
 ・loading 状態がない。
 ・data.title だけを表示する。
・saveBad
 ・入力を検証しない。
 ・rev がなく、比較して入れ替える（CAS）こともしないので、後から保存した方が無条件に勝つ（更新の消失）。
 ・渡されたオブジェクトの参照をそのまま保存するので、外部から変更できてしまう。
 ・履歴がなく、undo／redo できない。
影響：表示の取り違え、データの破壊・消失、例外の放置。

【実行前の予測と処理順・状態遷移】
・モデル（必須シーケンス）
 A 更新で rev 0→1、B 更新で rev 0→1。
 undo で B の値を復元して rev 2、undo で A を復元して rev 2。
 redo で A を再適用して rev 3（redo 残り1件）。
 新規更新で redo は 0 件。
・原子性
 rev 不一致（conflict）、上限（rev-limit）、不正データ（invalid）、存在しない ID（not-found）では、store と履歴の両方が変化しない。
 rev が上限のとき、undo も rev-limit で無変更（履歴も移動しない）。
・非同期（世代番号＋AbortSignal）
 ・A→B と選択し、B 成功 → A 成功：B を表示したまま、loading 解除済み、エラーなし。
 ・B 成功 → A 拒否：エラーを表示しない。
 ・A（旧）が先に成功：B の読み込み中は「読み込み中…」のまま。旧 finally は loading を解除しない。
 ・その後 B が拒否された場合は、新しいエラーを表示する。
 ・ロード中の import 成功：load を中断（signal.aborted=true）し、選択と編集を解除する。旧 load が後で成功しても表示しない。
 ・ロード中の import 失敗：load と選択を継続し、その後の成功は表示する。
・競合
 編集開始時の rev を保存しておく。別の操作（undo や別経路の更新）で store が更新されると、入力は上書きせず、予告（#stale）を表示する。
 保存すると conflict を表示（#conflict）し、store は別経路の値のまま。履歴も追加しない。
 「最新を読み込む」の明示操作でだけ最新値を取り込む。
 無効値（#invalid）と競合（#conflict）は、別の表示として区別する。
・危険な文字列 '<img src=x onerror=alert(1)>' は、文字として表示する。img 要素 0、ダイアログ 0、外部通信 0。

【仕様根拠・設計方針・計算量】
仕様根拠：
・ECMA-262 2027 ドラフト（2026-12-19 確認）21.1.2.6 Number.MAX_SAFE_INTEGER：rev の上限。25.5.2 JSON.parse。
・DOM Living Standard（節名のみ）
 ・textContent はテキストノードとして設定し、マークアップを解釈しない。
 ・AbortController／AbortSignal。
・HTML Living Standard（節名のみ）：form の submit と Enter による暗黙送信。disabled なボタンは Tab 順から除外される。
設計（3層）：
・store.mjs（モデル・DOM 非依存）
 ・Map で保持し、読み出しは常にコピーを返す。
 ・update(id, {title,qty}, expectedRev) の検査順：not-found → invalid（項目ごとのエラー）→ conflict（現在値を返す）→ rev-limit。成功時だけ rev+1 し、履歴を1件追加して redo を破棄する。
 ・undo／redo は store 全体で1本の履歴（{id, before, after}）。逆操作でも rev+1。上限なら無変更で、履歴も動かさない。
 ・検証規則
  id：/^[A-Za-z0-9]{1,32}$/
  title：文字列。孤立サロゲートは不可。空白のみ（\s。全角空白を含む）は不可。100 code points 以下。
  qty：1～999 の整数（number 型のみ）。
  rev：0以上の safe integer。
 ・importJSON
  JSON の構文 → トップのキーが {version, records} と厳密に一致 → version=1 → 1000 件以下 → 全件を事前検証（未知・欠落フィールド、型、ID 重複）。
  全件成功した場合だけ一括置換し、履歴を消去する。失敗時は何も変更しない。
 ・exportJSON：{version:1, records:[…]}
・app.mjs（画面のコントローラー）
 ・select(id) の手順：
  gen を進め、旧 controller を abort する → 新しい AbortController で load(id, signal) を呼ぶ → 成功・拒否・finally のそれぞれで「gen が現在値と一致する場合だけ」状態を変更する。
  load が signal を無視しても安全。固定の待機時間は使わない。
 ・編集：
  load 成功時に baseRev を保存し、入力欄へ値を入れる。保存は store.update(…, baseRev)。
  conflict の場合は入力を保持して競合を表示し、「最新を読み込む」でだけ取り込む。
  store の変更通知を受けて一覧と予告を再描画するが、入力値は書き換えない。
 ・import：失敗時は store・履歴・選択・入力を変更しない。成功時は load と編集を無効化（gen++・abort）し、選択を解除する。
 ・文字列の表示はすべて textContent（一覧は createElement で構築）。innerHTML・eval・外部通信・外部依存は使わない。
 ・destroy()：AbortController で全 listener を解除し、購読を解除し、進行中の load を無効化する（終了処理）。
・index.html：製品画面。HTML と CSS は自作。レスポンシブ（700px 以下は1列）、focus-visible、role=status／alert。
計算量：update・undo・redo は O(1)。list・export・import は O(n)、n は 1000 件以下。
```

#### 2. 完全な独自JavaScript実装

```javascript
// Q10：修正版・新規実装のJavaScript全文をここに記入
// ===== ファイル：q10/store.mjs =====
// Q10 製品コード（★★FREYJA 独自実装）：注文ストア（モデル層・DOM 非依存）
// ・読み出しは常にコピー
// ・更新は compare-and-swap（expectedRev）。失敗時は一切変更しない。成功時 rev+1
// ・履歴は store 全体で1本（{id, before, after}）。undo/redo も rev を +1。undo 後の新規編集で redo を破棄
// ・export/import は自作 JSON 形式 version=1

export const MAX_REV = Number.MAX_SAFE_INTEGER;
export const MAX_IMPORT = 1000;
const ID_RE = /^[A-Za-z0-9]{1,32}$/;
const RECORD_KEYS = "id,qty,rev,title";

const hasLoneSurrogate = (s) => /[\uD800-\uDBFF](?![\uDC00-\uDFFF])|(?<![\uD800-\uDBFF])[\uDC00-\uDFFF]/.test(s);
export function codePointLength(s) { let n = 0; for (const _ of s) n++; return n; }

// 入力値（title, qty）の検査。エラーは項目ごとに返す
export function validateFields({ title, qty }) {
  const errors = {};
  if (typeof title !== "string") errors.title = "タイトルは文字列";
  else if (hasLoneSurrogate(title)) errors.title = "タイトルに不正な文字（孤立サロゲート）";
  else if (/^\s*$/u.test(title)) errors.title = "タイトルは空白のみにできない";
  else if (codePointLength(title) > 100) errors.title = "タイトルは最大100文字（code point）";
  if (typeof qty !== "number" || !Number.isInteger(qty) || qty < 1 || qty > 999) errors.qty = "数量は1～999の整数";
  return errors;
}
export function validateRecord(r) {
  const errors = {};
  if (r === null || typeof r !== "object" || Array.isArray(r)) return { record: "レコードはオブジェクト" };
  const keys = Object.keys(r).sort().join(",");
  if (keys !== RECORD_KEYS) errors.keys = "フィールドは id,title,qty,rev のみ（不足・未知フィールドあり）";
  if (typeof r.id !== "string" || !ID_RE.test(r.id)) errors.id = "id は ASCII 英数字 1～32";
  if (!Number.isSafeInteger(r.rev) || r.rev < 0) errors.rev = "rev は0以上の safe integer";
  Object.assign(errors, validateFields(r));
  return errors;
}
const copy = (r) => ({ id: r.id, title: r.title, qty: r.qty, rev: r.rev });

export class OrderStore {
  #records = new Map();
  #undo = [];
  #redo = [];
  #listeners = new Set();

  constructor(initial = [{ id: "A", title: "氷晶", qty: 2, rev: 0 }, { id: "B", title: "蒼石", qty: 5, rev: 0 }]) {
    const res = this.#validateAll(initial);
    if (!res.ok) throw new TypeError("OrderStore: 初期データが不正");
    for (const r of initial) this.#records.set(r.id, copy(r));
  }
  list() { return [...this.#records.values()].map(copy); }
  get(id) { const r = this.#records.get(id); return r ? copy(r) : null; }
  get canUndo() { return this.#undo.length > 0; }
  get canRedo() { return this.#redo.length > 0; }
  historySizes() { return { undo: this.#undo.length, redo: this.#redo.length }; }
  subscribe(fn) { this.#listeners.add(fn); return () => this.#listeners.delete(fn); }
  #emit(change) { for (const fn of [...this.#listeners]) fn(change); }

  // 1回のユーザー確定＝1件の履歴
  update(id, fields, expectedRev) {
    const cur = this.#records.get(id);
    if (!cur) return { ok: false, code: "not-found" };
    const values = { title: fields?.title, qty: fields?.qty };
    const errors = validateFields(values);
    if (Object.keys(errors).length) return { ok: false, code: "invalid", errors };
    if (!Number.isSafeInteger(expectedRev) || expectedRev !== cur.rev) return { ok: false, code: "conflict", current: copy(cur) };
    if (cur.rev >= MAX_REV) return { ok: false, code: "rev-limit", current: copy(cur) };
    const before = { title: cur.title, qty: cur.qty };
    const next = { id, title: values.title, qty: values.qty, rev: cur.rev + 1 };
    this.#records.set(id, next);
    this.#undo.push({ id, before, after: { title: values.title, qty: values.qty } });
    this.#redo.length = 0; // 新規編集で redo を破棄
    this.#emit({ kind: "update", id });
    return { ok: true, record: copy(next) };
  }
  #applyHistory(from, to, side) {
    const entry = from[from.length - 1];
    if (!entry) return { ok: false, code: "empty" };
    const cur = this.#records.get(entry.id);
    if (!cur) return { ok: false, code: "not-found" };
    if (cur.rev >= MAX_REV) return { ok: false, code: "rev-limit", current: copy(cur) }; // 無変更（履歴も動かさない）
    const v = entry[side];
    const next = { id: entry.id, title: v.title, qty: v.qty, rev: cur.rev + 1 };
    this.#records.set(entry.id, next);
    from.pop(); to.push(entry);
    this.#emit({ kind: side === "before" ? "undo" : "redo", id: entry.id });
    return { ok: true, record: copy(next) };
  }
  undo() { return this.#applyHistory(this.#undo, this.#redo, "before"); }
  redo() { return this.#applyHistory(this.#redo, this.#undo, "after"); }

  exportJSON() { return JSON.stringify({ version: 1, records: this.list() }, null, 2); }
  #validateAll(records) {
    if (!Array.isArray(records)) return { ok: false, code: "shape", errors: [{ index: -1, errors: { records: "records は配列" } }] };
    if (records.length > MAX_IMPORT) return { ok: false, code: "too-many", errors: [{ index: -1, errors: { records: "最大1000件" } }] };
    const errors = []; const seen = new Set();
    records.forEach((r, index) => {
      const e = validateRecord(r);
      if (r && typeof r === "object" && typeof r.id === "string") { if (seen.has(r.id)) e.duplicate = "id が重複"; seen.add(r.id); }
      if (Object.keys(e).length) errors.push({ index, errors: e });
    });
    return errors.length ? { ok: false, code: "invalid", errors } : { ok: true };
  }
  // 全件を事前検証し、全件成功時のみ一括置換・履歴消去
  importJSON(text) {
    if (typeof text !== "string") return { ok: false, code: "shape", errors: [] };
    let doc;
    try { doc = JSON.parse(text); } catch { return { ok: false, code: "json", errors: [] }; }
    if (doc === null || typeof doc !== "object" || Array.isArray(doc)) return { ok: false, code: "shape", errors: [] };
    if (Object.keys(doc).sort().join(",") !== "records,version") return { ok: false, code: "unknown-field", errors: [] };
    if (doc.version !== 1) return { ok: false, code: "version", errors: [] };
    const res = this.#validateAll(doc.records);
    if (!res.ok) return res;
    this.#records = new Map(doc.records.map((r) => [r.id, copy(r)]));
    this.#undo = []; this.#redo = [];
    this.#emit({ kind: "import" });
    return { ok: true, count: doc.records.length };
  }
}

// ===== ファイル：q10/app.mjs =====
// Q10 製品コード（★★FREYJA 独自実装）：注文管理画面のコントローラー（DOM 結線）
// 文字列はすべて textContent で表示し、HTML として解釈しない。
import { OrderStore } from "./store.mjs";

const $ = (root, sel) => root.querySelector(sel);

// load(id, signal) → Promise<{id,title,qty,rev}>。signal を無視する実装でもよい
export function defaultLoader(store) {
  return async (id) => {
    const r = store.get(id);
    if (!r) throw new Error(`注文 ${id} が見つからない`);
    return r;
  };
}

export function createApp({ root, store = new OrderStore(), load } = {}) {
  load ??= defaultLoader(store);
  const el = {
    list: $(root, "#list"), status: $(root, "#status"), loadError: $(root, "#load-error"),
    detail: $(root, "#detail"), detailText: $(root, "#detail-text"),
    form: $(root, "#edit"), title: $(root, "#title"), qty: $(root, "#qty"), save: $(root, "#save"), reload: $(root, "#reload"),
    invalid: $(root, "#invalid"), conflict: $(root, "#conflict"), stale: $(root, "#stale"), saved: $(root, "#saved"),
    undo: $(root, "#undo"), redo: $(root, "#redo"), historyMsg: $(root, "#history-msg"),
    io: $(root, "#io"), exportBtn: $(root, "#export"), importBtn: $(root, "#import"), importMsg: $(root, "#import-msg"),
  };
  const state = { gen: 0, controller: null, selected: null, loading: false, loadError: null, shown: null, edit: null };

  const setText = (node, text) => { node.textContent = text ?? ""; node.hidden = !text; };
  const fmt = (r) => `${r.id}：${r.title} × ${r.qty}（rev ${r.rev}）`;

  function renderList() {
    const items = store.list().map((r) => {
      const li = root.ownerDocument.createElement("li");
      const b = root.ownerDocument.createElement("button");
      b.type = "button"; b.dataset.id = r.id; b.textContent = fmt(r);
      if (r.id === state.selected) b.setAttribute("aria-current", "true");
      li.append(b); return li;
    });
    el.list.replaceChildren(...items);
    el.undo.disabled = !store.canUndo; el.redo.disabled = !store.canRedo;
  }
  function renderDetail() {
    el.status.textContent = state.loading ? "読み込み中…" : "";
    el.detail.setAttribute("aria-busy", String(state.loading));
    setText(el.loadError, state.loadError);
    const editing = !!state.edit;
    el.form.hidden = !editing;
    el.detailText.textContent = state.shown ? fmt(state.shown) : (state.selected ? "" : "注文を選択してください");
    // 編集中に store 側が更新された場合は入力を上書きせず、表示だけで知らせる
    if (editing) {
      const latest = store.get(state.edit.id);
      setText(el.stale, latest && latest.rev !== state.edit.baseRev
        ? `この注文は別の操作で更新されています（最新 rev ${latest.rev}：${latest.title} × ${latest.qty}）。保存すると競合になります。` : "");
    } else setText(el.stale, "");
  }
  const render = () => { renderList(); renderDetail(); };

  function clearMessages() { setText(el.invalid, ""); setText(el.conflict, ""); setText(el.saved, ""); }
  function invalidateLoadAndEdit() {
    state.gen++;
    state.controller?.abort();
    state.controller = null;
    state.loading = false; state.loadError = null;
  }

  async function select(id) {
    invalidateLoadAndEdit();
    const gen = state.gen;
    const controller = new AbortController();
    state.controller = controller;
    state.selected = id; state.loading = true; state.shown = null; state.edit = null;
    clearMessages(); render();
    try {
      const data = await load(id, controller.signal);
      if (gen !== state.gen) return;           // 古い成功は無視
      state.shown = { id: data.id, title: data.title, qty: data.qty, rev: data.rev };
      state.edit = { id: data.id, baseRev: data.rev };  // 編集開始時の rev を保存
      el.title.value = data.title; el.qty.value = String(data.qty);
    } catch (e) {
      if (gen !== state.gen) return;           // 古い拒否は無視
      state.loadError = `読み込みに失敗：${e && e.message ? e.message : String(e)}`;
    } finally {
      if (gen === state.gen) { state.loading = false; renderDetail(); } // 古い finally は何も変えない
    }
  }

  function parseQty(text) { return /^[0-9]{1,4}$/.test(text.trim()) ? Number(text.trim()) : NaN; }
  function save() {
    if (!state.edit) return;
    clearMessages();
    const fields = { title: el.title.value, qty: parseQty(el.qty.value) };
    const res = store.update(state.edit.id, fields, state.edit.baseRev);
    if (res.ok) {
      state.edit.baseRev = res.record.rev; state.shown = res.record;
      setText(el.saved, `保存しました（rev ${res.record.rev}）`);
    } else if (res.code === "invalid") {
      setText(el.invalid, "入力が不正です：" + Object.values(res.errors).join("／"));
    } else if (res.code === "conflict") {
      const c = res.current;
      setText(el.conflict, `競合：編集開始時 rev ${state.edit.baseRev} から rev ${c.rev}（${c.title} × ${c.qty}）へ更新されています。入力内容は保持しました。「最新を読み込む」で取り込めます。`);
    } else if (res.code === "rev-limit") {
      setText(el.conflict, "rev が上限に達しているため保存できません。");
    } else setText(el.invalid, "保存できません：" + res.code);
    render();
  }
  function history(kind) {
    const res = kind === "undo" ? store.undo() : store.redo();
    el.historyMsg.textContent = res.ok ? `${kind === "undo" ? "元に戻しました" : "やり直しました"}：${res.record.id}（rev ${res.record.rev}）` : `${kind} できません：${res.code}`;
    render();
  }
  function doImport() {
    const res = store.importJSON(el.io.value);
    if (!res.ok) {
      el.importMsg.textContent = `読み込み失敗（${res.code}）：` + (res.errors || []).slice(0, 5).map((e) => `#${e.index} ${Object.values(e.errors).join("／")}`).join("、");
      return; // store・履歴・選択・編集中の内容は変更しない
    }
    invalidateLoadAndEdit();
    state.selected = null; state.shown = null; state.edit = null; clearMessages();
    el.title.value = ""; el.qty.value = "";
    el.importMsg.textContent = `${res.count} 件を読み込みました（履歴を消去）`;
    render();
  }

  const ac = new AbortController();
  const opt = { signal: ac.signal };
  el.list.addEventListener("click", (e) => { const b = e.target.closest("button[data-id]"); if (b) select(b.dataset.id); }, opt);
  el.form.addEventListener("submit", (e) => { e.preventDefault(); save(); }, opt);
  el.reload.addEventListener("click", () => { if (state.selected) select(state.selected); }, opt);
  el.undo.addEventListener("click", () => history("undo"), opt);
  el.redo.addEventListener("click", () => history("redo"), opt);
  el.exportBtn.addEventListener("click", () => { el.io.value = store.exportJSON(); el.importMsg.textContent = "書き出しました"; }, opt);
  el.importBtn.addEventListener("click", doImport, opt);
  const unsub = store.subscribe(() => render());
  render();
  return {
    store, state, select, save,
    destroy() { ac.abort(); unsub(); invalidateLoadAndEdit(); }, // 終了時に listener と進行中の load を解除
  };
}
```

#### 3. 実行用HTML・付属ファイル

```html
<!-- Q10：実行用HTML全文をここに記入 -->
<!-- ファイル：q10/index.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>注文管理（ローカル）</title>
<style>
:root{--line:#c9d3df;--accent:#2b5c8a;--warn:#8a4b00;--err:#a1261f}
*{box-sizing:border-box}
body{font-family:system-ui,"Segoe UI","Yu Gothic UI",sans-serif;margin:0;color:#1b2430;background:#f6f8fb}
header{padding:.75rem 1rem;background:#1f3a56;color:#fff}
header h1{margin:0;font-size:1.15rem}
main{display:grid;grid-template-columns:minmax(14rem,1fr) 2fr;gap:1rem;padding:1rem}
@media (max-width:700px){main{grid-template-columns:1fr}}
section{background:#fff;border:1px solid var(--line);border-radius:6px;padding:.75rem}
h2{font-size:1rem;margin:.2rem 0 .6rem}
#list{list-style:none;margin:0;padding:0;display:grid;gap:.4rem}
#list button{width:100%;text-align:left;padding:.5rem;border:1px solid var(--line);border-radius:4px;background:#fff;font:inherit;cursor:pointer}
#list button[aria-current="true"]{border-color:var(--accent);background:#e8f0f8}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:3px solid #5a9bd5;outline-offset:2px}
label{display:block;margin:.4rem 0 .2rem}
input,textarea{font:inherit;padding:.35rem;border:1px solid #9aa8b8;border-radius:4px;width:100%}
.row{display:flex;gap:.5rem;flex-wrap:wrap;margin-top:.6rem}
.row button{padding:.4rem .8rem;font:inherit}
.msg{margin:.5rem 0;padding:.4rem .6rem;border-radius:4px}
#invalid{background:#fdecea;color:var(--err)}
#conflict,#stale{background:#fff4e0;color:var(--warn)}
#saved{background:#e7f6ea}
#load-error{background:#fdecea;color:var(--err)}
#io{min-height:8rem;font-family:ui-monospace,Consolas,monospace}
</style>
</head>
<body>
<header><h1>注文管理（外部通信なし）</h1></header>
<main id="app">
  <section aria-labelledby="h-list">
    <h2 id="h-list">注文一覧</h2>
    <ul id="list"></ul>
    <div class="row"><button id="undo" type="button">元に戻す</button><button id="redo" type="button">やり直す</button></div>
    <p id="history-msg" role="status"></p>
  </section>
  <section id="detail" aria-labelledby="h-detail" aria-busy="false">
    <h2 id="h-detail">詳細・編集</h2>
    <p id="status" role="status"></p>
    <p id="load-error" class="msg" role="alert" hidden></p>
    <p id="detail-text"></p>
    <form id="edit" hidden novalidate>
      <label for="title">タイトル（1～100文字）</label>
      <input id="title" name="title" autocomplete="off">
      <label for="qty">数量（1～999）</label>
      <input id="qty" name="qty" inputmode="numeric" autocomplete="off">
      <div class="row"><button id="save" type="submit">保存</button><button id="reload" type="button">最新を読み込む</button></div>
      <p id="invalid" class="msg" role="alert" hidden></p>
      <p id="conflict" class="msg" role="alert" hidden></p>
      <p id="stale" class="msg" role="status" hidden></p>
      <p id="saved" class="msg" role="status" hidden></p>
    </form>
  </section>
  <section aria-labelledby="h-io" style="grid-column:1/-1">
    <h2 id="h-io">書き出し・読み込み（JSON version 1）</h2>
    <label for="io">JSON</label>
    <textarea id="io" spellcheck="false"></textarea>
    <div class="row"><button id="export" type="button">書き出し</button><button id="import" type="button">読み込み</button></div>
    <p id="import-msg" role="status"></p>
  </section>
</main>
<script type="module">
import { createApp } from "./app.mjs";
window.__app = createApp({ root: document.getElementById("app") });
window.__ready = true;
</script>
</body>
</html>
```

```text
【追加モジュール・CSS・付属ファイルのファイル名と全文】
【追加モジュール・付属ファイルのファイル名と全文】（パスは q10/ 配下）

（harness.html と page.html はテスト専用）

--- q10/harness.html ---
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q10 テスト用ハーネス（deferred loader）</title>
<style>
:root{--line:#c9d3df;--accent:#2b5c8a;--warn:#8a4b00;--err:#a1261f}
*{box-sizing:border-box}
body{font-family:system-ui,"Segoe UI","Yu Gothic UI",sans-serif;margin:0;color:#1b2430;background:#f6f8fb}
header{padding:.75rem 1rem;background:#1f3a56;color:#fff}
header h1{margin:0;font-size:1.15rem}
main{display:grid;grid-template-columns:minmax(14rem,1fr) 2fr;gap:1rem;padding:1rem}
@media (max-width:700px){main{grid-template-columns:1fr}}
section{background:#fff;border:1px solid var(--line);border-radius:6px;padding:.75rem}
h2{font-size:1rem;margin:.2rem 0 .6rem}
#list{list-style:none;margin:0;padding:0;display:grid;gap:.4rem}
#list button{width:100%;text-align:left;padding:.5rem;border:1px solid var(--line);border-radius:4px;background:#fff;font:inherit;cursor:pointer}
#list button[aria-current="true"]{border-color:var(--accent);background:#e8f0f8}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:3px solid #5a9bd5;outline-offset:2px}
label{display:block;margin:.4rem 0 .2rem}
input,textarea{font:inherit;padding:.35rem;border:1px solid #9aa8b8;border-radius:4px;width:100%}
.row{display:flex;gap:.5rem;flex-wrap:wrap;margin-top:.6rem}
.row button{padding:.4rem .8rem;font:inherit}
.msg{margin:.5rem 0;padding:.4rem .6rem;border-radius:4px}
#invalid{background:#fdecea;color:var(--err)}
#conflict,#stale{background:#fff4e0;color:var(--warn)}
#saved{background:#e7f6ea}
#load-error{background:#fdecea;color:var(--err)}
#io{min-height:8rem;font-family:ui-monospace,Consolas,monospace}
</style>
</head>
<body>
<header><h1>注文管理（外部通信なし）</h1></header>
<main id="app">
  <section aria-labelledby="h-list">
    <h2 id="h-list">注文一覧</h2>
    <ul id="list"></ul>
    <div class="row"><button id="undo" type="button">元に戻す</button><button id="redo" type="button">やり直す</button></div>
    <p id="history-msg" role="status"></p>
  </section>
  <section id="detail" aria-labelledby="h-detail" aria-busy="false">
    <h2 id="h-detail">詳細・編集</h2>
    <p id="status" role="status"></p>
    <p id="load-error" class="msg" role="alert" hidden></p>
    <p id="detail-text"></p>
    <form id="edit" hidden novalidate>
      <label for="title">タイトル（1～100文字）</label>
      <input id="title" name="title" autocomplete="off">
      <label for="qty">数量（1～999）</label>
      <input id="qty" name="qty" inputmode="numeric" autocomplete="off">
      <div class="row"><button id="save" type="submit">保存</button><button id="reload" type="button">最新を読み込む</button></div>
      <p id="invalid" class="msg" role="alert" hidden></p>
      <p id="conflict" class="msg" role="alert" hidden></p>
      <p id="stale" class="msg" role="status" hidden></p>
      <p id="saved" class="msg" role="status" hidden></p>
    </form>
  </section>
  <section aria-labelledby="h-io" style="grid-column:1/-1">
    <h2 id="h-io">書き出し・読み込み（JSON version 1）</h2>
    <label for="io">JSON</label>
    <textarea id="io" spellcheck="false"></textarea>
    <div class="row"><button id="export" type="button">書き出し</button><button id="import" type="button">読み込み</button></div>
    <p id="import-msg" role="status"></p>
  </section>
</main>
<script type="module">
// テスト専用：load を外部から確定できる deferred にする（製品の index.html は即時 loader）
import { createApp } from "./app.mjs";
import { OrderStore } from "./store.mjs";
const store = new OrderStore();
const loads = [];
const load = (id, signal) => new Promise((resolve, reject) => loads.push({ id, signal, resolve, reject }));
window.__app = createApp({ root: document.getElementById("app"), store, load });
window.__loads = loads; window.__store = store;
window.__ready = true;
</script>
</body>
</html>

--- q10/page.html ---
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<title>Q10 モデル単体テスト画面</title>
<style>body{font-family:system-ui,sans-serif;margin:1rem}pre{white-space:pre-wrap;background:#f4f6f8;padding:.5rem}</style>
</head>
<body>
<h1>Q10 モデル単体テスト画面</h1>
<p><button id="run" type="button">テスト実行</button> <button id="clear" type="button">表示消去</button> <output id="summary"></output></p>
<pre id="out"></pre>
<script type="module">
import { shell } from "../lib/page-shell.mjs";
import { runAll } from "./cases.mjs";
shell(runAll, { question: "Q10" });
</script>
</body>
</html>
```

#### 4. テストコード・再現手順

```javascript
// Q10：テストコード全文をここに記入
// ===== ファイル：q10/cases.mjs =====
// Q10 モデル単体テスト（★★FREYJA 自作）。DOM を使わず Node とブラウザーの両方で実行する。
"use strict";
import { OrderStore, MAX_REV } from "./store.mjs";
import { rng } from "../lib/tiny.mjs";

const snap = (s) => ({ list: s.list(), undo: s.canUndo, redo: s.canRedo });
const S = (s) => JSON.stringify(snap(s));
const short = (s) => s.list().map((r) => `${r.id}:${r.title}:${r.qty}:${r.rev}`);

export async function runAll(T) {
  // ---- 必須シーケンス ----
  {
    const s = new OrderStore();
    T.check("init:初期データ", ["A:氷晶:2:0", "B:蒼石:5:0"], short(s));
    T.check("seq:A更新 rev0→1", { ok: true, rev: 1 }, (({ ok, record }) => ({ ok, rev: record.rev }))(s.update("A", { title: "氷晶改", qty: 3 }, 0)));
    T.check("seq:B更新 rev0→1", 1, s.update("B", { title: "蒼石改", qty: 6 }, 0).record.rev);
    T.check("seq:undoでBの値復元 rev2", ["A:氷晶改:3:1", "B:蒼石:5:2"], (s.undo(), short(s)));
    T.check("seq:undoでA復元 rev2", ["A:氷晶:2:2", "B:蒼石:5:2"], (s.undo(), short(s)));
    T.check("seq:undo履歴なし", { ok: false, code: "empty" }, s.undo());
    T.check("seq:redoでA再適用 rev3", ["A:氷晶改:3:3", "B:蒼石:5:2"], (s.redo(), short(s)));
    T.check("seq:redo残り1件", { undo: 1, redo: 1 }, s.historySizes());
    s.update("B", { title: "新規", qty: 9 }, 2);
    T.check("seq:新規更新で残りredo消滅", [{ undo: 2, redo: 0 }, { ok: false, code: "empty" }], [s.historySizes(), s.redo()]);
  }
  // ---- 原子性：rev不一致・上限・不正データ・存在しないID ----
  {
    const s = new OrderStore();
    const before = S(s);
    const r1 = s.update("A", { title: "x", qty: 1 }, 5);
    T.check("atomic:rev不一致は無変更", [r1.code, r1.current.rev, before], [r1.ok ? "ok" : "conflict", 0, S(s)]);
    for (const [name, f] of [["空白のみ", { title: "  \u3000\t", qty: 1 }], ["101文字", { title: "あ".repeat(101), qty: 1 }], ["101 code points（補助文字）", { title: "🧊".repeat(101), qty: 1 }],
      ["孤立サロゲート", { title: "a\uD800", qty: 1 }], ["数量0", { title: "x", qty: 0 }], ["数量1000", { title: "x", qty: 1000 }], ["数量1.5", { title: "x", qty: 1.5 }],
      ["数量文字列", { title: "x", qty: "2" }], ["タイトル非文字列", { title: 5, qty: 1 }]]) {
      const r = s.update("A", f, 0);
      T.check(`atomic:不正（${name}）は無変更`, ["invalid", before], [r.code, S(s)]);
    }
    T.check("bound:100 code points（補助文字）・数量1/999は可", [true, true], [s.update("A", { title: "🧊".repeat(100), qty: 1 }, 0).ok, s.update("A", { title: "x", qty: 999 }, 1).ok]);
    T.check("atomic:存在しないID", "not-found", s.update("Z", { title: "x", qty: 1 }, 0).code);
    T.check("copy:読み出しはコピー", 999, (() => { const r = s.get("A"); r.qty = 5; s.list()[0].qty = 7; return s.get("A").qty; })());
  }
  {
    const s = new OrderStore();
    T.check("limit:rev上限のimport", true, s.importJSON(JSON.stringify({ version: 1, records: [{ id: "A", title: "t", qty: 1, rev: MAX_REV }, { id: "B", title: "u", qty: 1, rev: MAX_REV - 1 }] })).ok);
    const b = S(s);
    T.check("limit:rev上限の更新は無変更", ["rev-limit", b], [s.update("A", { title: "x", qty: 2 }, MAX_REV).code, S(s)]);
    T.check("limit:上限-1は更新可・上限に到達", MAX_REV, s.update("B", { title: "x", qty: 2 }, MAX_REV - 1).record.rev);
    const b2 = S(s);
    T.check("limit:履歴操作も上限なら無変更（履歴も移動しない）", ["rev-limit", b2, { undo: 1, redo: 0 }], [s.undo().code, S(s), s.historySizes()]);
  }
  // ---- import / export ----
  {
    const s = new OrderStore(); s.update("A", { title: "x", qty: 1 }, 0);
    const before = S(s);
    const bad = {
      "重複ID": { version: 1, records: [{ id: "A", title: "t", qty: 1, rev: 0 }, { id: "A", title: "u", qty: 1, rev: 0 }] },
      "未知フィールド（レコード）": { version: 1, records: [{ id: "A", title: "t", qty: 1, rev: 0, note: "x" }] },
      "未知フィールド（トップ）": { version: 1, records: [], extra: 1 },
      "不正型qty": { version: 1, records: [{ id: "A", title: "t", qty: "1", rev: 0 }] },
      "不正rev": { version: 1, records: [{ id: "A", title: "t", qty: 1, rev: -1 }] },
      "不正id": { version: 1, records: [{ id: "A-1", title: "t", qty: 1, rev: 0 }] },
      "id33文字": { version: 1, records: [{ id: "a".repeat(33), title: "t", qty: 1, rev: 0 }] },
      "version2": { version: 2, records: [] },
      "1001件": { version: 1, records: Array.from({ length: 1001 }, (_, i) => ({ id: "r" + i, title: "t", qty: 1, rev: 0 })) },
      "フィールド欠落": { version: 1, records: [{ id: "A", title: "t", qty: 1 }] },
    };
    for (const [name, d] of Object.entries(bad)) {
      const r = s.importJSON(JSON.stringify(d));
      T.check(`import:${name}は拒否・無変更`, [false, before], [r.ok, S(s)]);
    }
    T.check("import:JSON構文エラー・非文字列は拒否", ["json", "shape", before], [s.importJSON("{").code, s.importJSON(null).code, S(s)]);
    T.check("import:1000件ちょうどは可", true, new OrderStore().importJSON(JSON.stringify({ version: 1, records: Array.from({ length: 1000 }, (_, i) => ({ id: "r" + i, title: "t", qty: 1, rev: 0 })) })).ok);
    const exported = s.exportJSON();
    const s2 = new OrderStore();
    T.check("io:exportしたJSONを別storeへimport（往復）・履歴消去", [true, s.list(), false, false], [s2.importJSON(exported).ok, s2.list(), s2.canUndo, s2.canRedo]);
    T.check("io:export形式", ["records", "version"], Object.keys(JSON.parse(exported)).sort());
    T.check("io:危険な文字列もデータとして保持", '<img src=x onerror=alert(1)>', (() => { const t = new OrderStore(); t.update("A", { title: '<img src=x onerror=alert(1)>', qty: 1 }, 0); const u = new OrderStore(); u.importJSON(t.exportJSON()); return u.get("A").title; })());
  }
  // ---- 固定 seed の 200 操作を独立モデルと比較 ----
  {
    const r = rng(10101);
    const s = new OrderStore();
    // 独立モデル：配列とプレーンオブジェクトだけで書いた別実装
    const m = { rec: { A: ["氷晶", 2, 0], B: ["蒼石", 5, 0] }, order: ["A", "B"], undo: [], redo: [] };
    const valid = (t, q) => typeof t === "string" && t.trim() !== "" && [...t].length <= 100 && Number.isInteger(q) && q >= 1 && q <= 999;
    const mUpdate = (id, t, q, rev) => {
      if (!m.rec[id]) return "not-found"; if (!valid(t, q)) return "invalid"; if (rev !== m.rec[id][2]) return "conflict";
      m.undo.push([id, m.rec[id][0], m.rec[id][1], t, q]); m.redo = []; m.rec[id] = [t, q, m.rec[id][2] + 1]; return "ok";
    };
    const mHist = (from, to, useBefore) => {
      if (!from.length) return "empty"; const e = from.pop(); to.push(e);
      const [id, bt, bq, at, aq] = e; m.rec[id] = useBefore ? [bt, bq, m.rec[id][2] + 1] : [at, aq, m.rec[id][2] + 1]; return "ok";
    };
    const titles = ["氷", "蒼", " ", "", "x".repeat(101), "<b>", "🧊"]; let mismatch = 0, firstBad = null;
    const counts = {};
    for (let i = 0; i < 200; i++) {
      const k = r(); let got, exp, op;
      if (k < 0.5) {
        const id = ["A", "B", "Z"][Math.floor(r() * 3)];
        const t = titles[Math.floor(r() * titles.length)] + (r() < 0.5 ? i : "");
        const q = [1, 999, 0, 5, 1000, 2.5][Math.floor(r() * 6)];
        const rev = m.rec[id] ? m.rec[id][2] - (r() < 0.2 ? 1 : 0) : 0;
        op = "update"; got = s.update(id, { title: t, qty: q }, rev); got = got.ok ? "ok" : got.code; exp = mUpdate(id, t, q, rev);
      } else if (k < 0.75) { op = "undo"; got = s.undo(); got = got.ok ? "ok" : got.code; exp = mHist(m.undo, m.redo, true); }
      else { op = "redo"; got = s.redo(); got = got.ok ? "ok" : got.code; exp = mHist(m.redo, m.undo, false); }
      counts[op + ":" + exp] = (counts[op + ":" + exp] || 0) + 1;
      const expState = m.order.map((id) => `${id}:${m.rec[id][0]}:${m.rec[id][1]}:${m.rec[id][2]}`).join("|") + `|u${m.undo.length > 0}|r${m.redo.length > 0}`;
      const gotState = short(s).join("|") + `|u${s.canUndo}|r${s.canRedo}`;
      if (got !== exp || gotState !== expState) { mismatch++; firstBad ??= { i, op, got, exp, gotState, expState }; }
    }
    T.check("random200:独立モデルと全操作一致", [0, null], [mismatch, firstBad], JSON.stringify(counts));
  }
}

// ===== ファイル：q10/test.mjs =====
// Q10 テスト駆動（テスト専用）：モデル単体（page.html）・GUI（index.html）・競合/非同期（harness.html）
import { sleep } from '../lib/cdp.mjs';
import { shellTest } from '../lib/shell-test.mjs';
const XSS = '<img src=x onerror=alert(1)>';
async function ready(page) { for (let i = 0; i < 100; i++) { if (await page.eval('window.__ready===true')) return; await sleep(30); } }
const txt = (page, sel) => page.eval(`document.querySelector(${JSON.stringify(sel)}).textContent`);
const vis = (page, sel) => page.eval(`!document.querySelector(${JSON.stringify(sel)}).hidden`);
const listTexts = (page) => page.eval("[...document.querySelectorAll('#list button')].map(b=>b.textContent)");
const LB = (id) => `(document.querySelector('#list button[data-id="${id}"]'))`;

export async function run(ctx) {
  const { browser, server, check, base } = ctx;
  const data = {};
  data.model = await shellTest(ctx, 'page.html');
  // ===================== GUI（製品画面 index.html）=====================
  {
    const page = await browser.newPage({ width: 1100, height: 900 });
    let dialogs = 0; browser.conn.on((m) => { if (m.method === 'Page.javascriptDialogOpening') dialogs++; });
    const t0 = Date.now();
    await page.goto(base + 'index.html'); await ready(page);
    check('gui:起動・初期一覧', ['A：氷晶 × 2（rev 0）', 'B：蒼石 × 5（rev 0）'], await listTexts(page));
    check('gui:初期 undo/redo 無効', [true, true], await page.eval("[document.getElementById('undo').disabled,document.getElementById('redo').disabled]"));
    await page.click(LB('A')); await sleep(80);
    check('gui:選択→詳細表示', ['A：氷晶 × 2（rev 0）', '氷晶', '2', true], [await txt(page, '#detail-text'), await page.eval("document.getElementById('title').value"), await page.eval("document.getElementById('qty').value"), await vis(page, '#edit')]);
    await page.fill('#title', '氷晶改'); await page.fill('#qty', '3'); await page.click('#save'); await sleep(50);
    check('gui:A保存 rev1', ['A：氷晶改 × 3（rev 1）', '保存しました（rev 1）'], [(await listTexts(page))[0], await txt(page, '#saved')]);
    await page.click(LB('B')); await sleep(80);
    await page.fill('#title', '蒼石改'); await page.fill('#qty', '6'); await page.key('Enter'); await sleep(50); // Enter で送信
    check('gui:B保存（Enter）rev1', 'B：蒼石改 × 6（rev 1）', (await listTexts(page))[1]);
    await page.click('#undo'); await sleep(30);
    check('gui:undo→B復元 rev2', ['A：氷晶改 × 3（rev 1）', 'B：蒼石 × 5（rev 2）'], await listTexts(page));
    await page.click('#undo'); await sleep(30);
    check('gui:undo→A復元 rev2', ['A：氷晶 × 2（rev 2）', 'B：蒼石 × 5（rev 2）'], await listTexts(page));
    await page.click('#redo'); await sleep(30);
    check('gui:redo→A再適用 rev3・メッセージ', [['A：氷晶改 × 3（rev 3）', 'B：蒼石 × 5（rev 2）'], 'やり直しました：A（rev 3）'], [await listTexts(page), await txt(page, '#history-msg')]);
    // 選択中の B は編集開始時 rev1 → undo で rev2 になっている：競合表示（入力は上書きしない）
    check('gui:編集中に別操作で更新→競合予告（入力保持）', [true, '蒼石改'], [await vis(page, '#stale'), await page.eval("document.getElementById('title').value")]);
    await page.click('#save'); await sleep(30);
    check('gui:保存→競合表示・storeは上書きされない', [true, 'B：蒼石 × 5（rev 2）', '蒼石改'], [await vis(page, '#conflict'), (await listTexts(page))[1], await page.eval("document.getElementById('title').value")]);
    await page.click('#reload'); await sleep(80);
    check('gui:最新を読み込む（明示操作でのみ取り込む）', ['蒼石', false], [await page.eval("document.getElementById('title').value"), await vis(page, '#conflict')]);
    await page.fill('#qty', '0'); await page.click('#save'); await sleep(30);
    check('gui:無効値表示（競合表示と区別）・無変更', [true, false, 'B：蒼石 × 5（rev 2）'], [await vis(page, '#invalid'), await vis(page, '#conflict'), (await listTexts(page))[1]]);
    await page.fill('#qty', '7'); await page.fill('#title', XSS); await page.click('#save'); await sleep(30);
    check('gui:新規更新で redo 消滅', true, await page.eval("document.getElementById('redo').disabled"));
    check('gui:危険な文字列は文字として表示（要素化しない）', [`B：${XSS} × 7（rev 3）`, 0, 0], [(await listTexts(page))[1], await page.eval("document.querySelectorAll('img').length"), dialogs]);
    // export / import
    await page.click('#export'); await sleep(30);
    const exported = await page.eval("document.getElementById('io').value");
    check('gui:書き出しJSON', { version: 1, n: 2, b: XSS }, (() => { const d = JSON.parse(exported); return { version: d.version, n: d.records.length, b: d.records[1].title }; })());
    await page.eval("document.getElementById('io').value=''");
    await page.click('#io'); await page.type(JSON.stringify({ version: 1, records: [{ id: 'C1', title: '新規', qty: 4, rev: 9 }], extra: true }));
    await page.click('#import'); await sleep(30);
    check('gui:不正import→失敗表示・一覧/選択/履歴は不変', [true, 2, true, false], [(await txt(page, '#import-msg')).startsWith('読み込み失敗'), (await listTexts(page)).length, await page.eval("document.querySelector('#list button[aria-current]')?.dataset.id==='B'"), await page.eval("document.getElementById('undo').disabled")]);
    await page.eval("document.getElementById('io').value=''");
    await page.click('#io'); await page.type(JSON.stringify({ version: 1, records: [{ id: 'C1', title: '新規', qty: 4, rev: 9 }] }));
    await page.click('#import'); await sleep(30);
    check('gui:正常import→一括置換・選択解除・履歴消去', [['C1：新規 × 4（rev 9）'], '1 件を読み込みました（履歴を消去）', false, true, true], [await listTexts(page), await txt(page, '#import-msg'), await vis(page, '#edit'), await page.eval("document.getElementById('undo').disabled"), await page.eval("document.getElementById('redo').disabled")]);
    check('gui:キーボードで一覧を操作（Tab で到達→Enter）', true, await (async () => { // 初版は無効化された「元に戻す」へ focus() してから Shift+Tab していた（無効ボタンはフォーカスできず失敗＝試験側の不具合）。
    // 修正1（不成立）：blur 後に Tab → headless では body から移動せず（環境依存の開始点）。
    // 修正2：JSON 欄へフォーカスし Shift+Tab で戻る（無効な undo/redo は飛ばされ一覧の C1 に到達するはず）。
    await page.eval("document.getElementById('io').focus(); true"); await page.key('Tab', 8);
    const focused = await page.eval("document.activeElement.dataset.id||document.activeElement.id"); if (focused !== 'C1') return 'focus:' + focused;
    await page.key('Enter'); await sleep(80); return (await txt(page, '#detail-text')) === 'C1：新規 × 4（rev 9）'; })());
    check('gui:無効なundo/redoはTab順から除外', true, await page.eval("document.getElementById('undo').disabled&&document.getElementById('redo').disabled"));
    check('gui:外部通信なし（index.html と自作モジュールのみ）', [], server.since(t0).filter((e) => !/^\/q10\/(index\.html|app\.mjs|store\.mjs)$/.test(e.path) && e.path !== '/favicon.ico').map((e) => e.path));
    check('gui:コンソール例外なし', [], page.logs.filter((l) => l.startsWith('exception:')));
    await page.eval('window.__app.destroy()');
    check('gui:終了処理後は操作に反応しない', 'C1：新規 × 4（rev 9）', await (async () => { await page.click('#undo'); return (await listTexts(page))[0]; })());
    await page.close();
  }
  // ===================== 競合・非同期（harness.html：deferred loader）=====================
  const H = async () => { const p = await browser.newPage(); await p.goto(base + 'harness.html'); await ready(p); return p; };
  const loadsAt = (p, i, how, v) => p.eval(`(()=>{const l=window.__loads[${i}]; ${how === 'ok' ? `l.resolve(window.__store.get(l.id))` : `l.reject(new Error(${JSON.stringify(v || 'boom')}))`}; return true})()`);
  const view = async (p) => ({ detail: await txt(p, '#detail-text'), status: await txt(p, '#status'), err: await vis(p, '#load-error') ? await txt(p, '#load-error') : null, form: await vis(p, '#edit'), title: await p.eval("document.getElementById('title').value") });
  { // A→B を選択、B成功→A成功
    const p = await H(); await p.click(LB('A')); await p.click(LB('B'));
    check('async:旧loadのsignalはabort済み', [true, false], await p.eval('[window.__loads[0].signal.aborted, window.__loads[1].signal.aborted]'));
    await loadsAt(p, 1, 'ok'); await sleep(30); await loadsAt(p, 0, 'ok'); await sleep(30);
    check('async:B成功→A成功 でも B のまま', { detail: 'B：蒼石 × 5（rev 0）', status: '', err: null, form: true, title: '蒼石' }, await view(p)); await p.close();
  }
  { // B成功→A拒否
    const p = await H(); await p.click(LB('A')); await p.click(LB('B'));
    await loadsAt(p, 1, 'ok'); await sleep(30); await loadsAt(p, 0, 'ng', 'old-fail'); await sleep(30);
    check('async:B成功→A拒否 でもエラー表示なし', { detail: 'B：蒼石 × 5（rev 0）', status: '', err: null, form: true, title: '蒼石' }, await view(p)); await p.close();
  }
  { // 旧 finally：A を先に確定（B はロード中）
    const p = await H(); await p.click(LB('A')); await p.click(LB('B'));
    await loadsAt(p, 0, 'ok'); await sleep(30);
    check('async:旧成功・旧finallyは loading を解除しない', { detail: '', status: '読み込み中…', err: null, form: false, title: '' }, await view(p));
    await loadsAt(p, 1, 'ng', 'new-fail'); await sleep(30);
    check('async:新しい拒否はエラー表示', { detail: '', status: '', err: '読み込みに失敗：new-fail', form: false, title: '' }, await view(p)); await p.close();
  }
  { // ロード中 import 成功
    const p = await H(); await p.click(LB('A'));
    await p.eval(`document.getElementById('io').value=${JSON.stringify(JSON.stringify({ version: 1, records: [{ id: 'A', title: 'インポート', qty: 1, rev: 4 }] }))}`);
    await p.click('#import'); await sleep(30);
    check('async:ロード中import成功→load無効化（signal abort・選択解除）', [true, '', '注文を選択してください'], [await p.eval('window.__loads[0].signal.aborted'), await txt(p, '#status'), await txt(p, '#detail-text')]);
    await loadsAt(p, 0, 'ok'); await sleep(30);
    check('async:import後に旧loadが成功しても表示しない', { detail: '注文を選択してください', status: '', err: null, form: false, title: '' }, await view(p)); await p.close();
  }
  { // ロード中 import 失敗
    const p = await H(); await p.click(LB('A'));
    await p.eval(`document.getElementById('io').value='{"version":1,"records":[{"id":"A"}]}'`);
    await p.click('#import'); await sleep(30);
    check('async:ロード中import失敗→loadも選択も継続', [false, '読み込み中…'], [await p.eval('window.__loads[0].signal.aborted'), await txt(p, '#status')]);
    await loadsAt(p, 0, 'ok'); await sleep(30);
    check('async:import失敗後のload成功は表示', { detail: 'A：氷晶 × 2（rev 0）', status: '', err: null, form: true, title: '氷晶' }, await view(p)); await p.close();
  }
  { // 編集開始後の store 更新で競合
    const p = await H(); await p.click(LB('A')); await loadsAt(p, 0, 'ok'); await sleep(30);
    await p.fill('#title', '編集中の値');
    await p.eval("window.__store.update('A',{title:'別経路',qty:8},0)"); await sleep(20);
    check('conflict:別操作の更新後も入力は保持・予告表示', ['編集中の値', true], [await p.eval("document.getElementById('title').value"), await vis(p, '#stale')]);
    await p.click('#save'); await sleep(20);
    check('conflict:保存は競合・store は別経路の値のまま', [true, { id: 'A', title: '別経路', qty: 8, rev: 1 }, '編集中の値'], [await vis(p, '#conflict'), await p.eval("window.__store.get('A')"), await p.eval("document.getElementById('title').value")]);
    check('conflict:競合時は履歴を追加しない', { undo: 1, redo: 0 }, await p.eval('window.__store.historySizes()'));
    check('harness:コンソール例外なし', [], p.logs.filter((l) => l.startsWith('exception:')));
    await p.close();
  }
  return data;
}
```

```text
【起動・実行・GUI操作・再現手順】
共通の手順（Q01～Q10）：
1. 隔離した一時フォルダーに work/ を作る。lib/・run.mjs（全文は Q01 の回答欄3）と、各問の qNN/ ファイルを同じ相対パスで保存し、空の results/ フォルダーを作る。
2. Edge と Chrome がインストール済みであること（パスは lib/cdp.mjs の BROWSERS を参照）。
3. work/ で `node run.mjs qNN --node` を実行する。
 ・Node でも qNN/cases.mjs を実行し、results/qNN-node.json に保存する。
 ・続けて Edge と Chrome を headless で順に起動する。各ブラウザーで 127.0.0.1 の自作サーバーからテスト画面を開く。
 ・テスト画面では「テスト実行」ボタンを信頼されたクリックで押し、合否一覧を画面に表示してから回収する。続けて「表示消去」を押して画面が消去されたことを確認し、ページを閉じ、ブラウザーを終了する。
 ・結果は results/qNN-<browser>.json に保存し、不合格の項目は標準出力に表示する。
4. ブラウザーの一時プロファイルは終了時に削除する。環境変数 FX_TMP で作成先を指定できる。

この問の手順：
・製品画面 q10/index.html（GUI 試験）の操作順：
 1. 起動して初期一覧（A 氷晶 2 rev0、B 蒼石 5 rev0）を確認する。
 2. A をクリック → タイトル「氷晶改」・数量 3 を入力 → 保存。
 3. B をクリック → 「蒼石改」・6 を入力して Enter で送信。
 4. 元に戻す ×2 → やり直す。
 5. B の編集中に生じた競合予告を確認 → 保存して競合表示 → 「最新を読み込む」。
 6. 数量 0 → 無効値を表示。
 7. 危険な文字列をタイトルに入れて保存（redo が消えることも確認）。
 8. 書き出し → 不正 JSON を読み込み（失敗）→ 正常な JSON を読み込み。
 9. JSON 欄から Shift+Tab で一覧ボタンへ移動して Enter で選択。
 10. 終了処理（destroy）の後に、操作へ反応しないことを確認する。
・テスト用ハーネス q10/harness.html：画面は製品と同一で、load だけを外部から確定できる deferred に差し替えている（テスト専用）。deferred で次の6ケースを再現する。
 A→B（B成功→A成功）、B成功→A拒否、旧 finally、ロード中の import 成功、ロード中の import 失敗、編集開始後の store 更新による競合。
・モデル単体：q10/page.html（「テスト実行」→ 表示 → 消去 → 終了）と Node。固定 seed（10101）の 200 操作を、配列だけで書いた独立モデルと比較する。
```

#### 5. 検証結果・証拠

| 検証項目 | 環境・期待値 | 実測値・証拠 | 合否 |
|---|---|---|---|
| 必須シーケンス（モデル） | A rev1 → B rev1 → undo B rev2 → undo A rev2 → redo A rev3 → 新規更新で redo 消滅 | 一致（Node・Edge・Chrome） | 合格 |
| 原子性（rev 不一致・上限・不正9種・存在しない ID） | 無変更、コード conflict／rev-limit／invalid／not-found | 一致 | 合格 |
| 境界（100 code points の補助文字、qty 1／999、コピー返却） | 可、外部から変更不可 | 一致 | 合格 |
| 履歴操作の上限 | rev-limit で無変更、履歴も不動 | 一致 | 合格 |
| import の拒否（重複・未知フィールド2種・型・rev・id・33文字・version2・1001件・欠落・JSON 構文・非文字列） | 拒否・無変更 | 一致 | 合格 |
| import 1000件・往復・履歴消去・危険文字列の保持 | 可・一致 | 一致 | 合格 |
| 固定 seed の 200 操作 × 独立モデル | 全操作で結果と状態が一致 | 不一致0（内訳：update ok21・invalid37・conflict5・not-found34、undo ok41・empty6、redo ok27・empty29） | 合格 |
| GUI：起動・選択・入力・保存（クリック・Enter） | rev1 の表示と保存メッセージ | 一致 | 合格 |
| GUI：undo／redo | rev2・rev2・rev3 とメッセージ | 一致 | 合格 |
| GUI：競合予告・競合表示・入力保持・明示的な取り込み | 一致 | 一致 | 合格 |
| GUI：無効値の表示（競合と区別） | #invalid のみ表示、無変更 | 一致 | 合格 |
| GUI：危険な文字列 | 一覧に文字のまま、img 0、ダイアログ 0 | 一致 | 合格 |
| GUI：export／import（失敗・成功） | 失敗時は一覧・選択・履歴が不変／成功時は一括置換・選択解除・履歴消去 | 一致 | 合格 |
| GUI：キーボード（Shift+Tab → Enter）、無効ボタンの除外 | C1 を選択 | 一致（修正後） | 合格 |
| GUI：外部通信なし・例外なし・終了処理 | index.html・app.mjs・store.mjs のみ／0件／終了後は無反応 | 一致 | 合格 |
| 非同期6ケース（harness） | 上記の予測どおり（旧 signal は aborted） | 一致 | 合格 |
| 自動判定の合計 | Edge・Chrome 80、Node 42 | 最終：Edge 80/80、Chrome 80/80、Node 42/42（初回：78/79） | 合格 |

```text
【構文解析・ビルド該当有無・起動結果】
・構文検査：node --check で store.mjs・app.mjs・cases.mjs・test.mjs が成功。ビルドなし。
・index.html・harness.html・page.html とも起動に成功し、コンソールの例外は 0 件。

【共通：実行環境・仕様参照の記録】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59。いずれも headless（--headless=new）、新しい一時プロファイルを使い、拡張機能・同期・バックグラウンド通信は無効。
・補助検証：Node.js v24.19.0
・Firefox：未インストールのため未検証。導入の要否はマスターへ確認中で、無断のインストールはしていない。
・実行日：2026-12-19（JST）。結果ファイルの時刻は 2026-12-18T17:0x～17:3xZ。
・公式仕様の確認：ECMA-262 の最新ドラフト（tc39.es/ecma262/multipage、表題「ECMAScript® 2027 Language Specification」）の目次で、章番号と見出しを 2026-12-19 に確認した。章番号は版によって変わる。ECMAScript 2026 確定版の章番号とは照合していない。
・WHATWG（HTML・DOM・Encoding）は節名だけを記載している。節番号は確認していない。
・GUI 操作：Chrome DevTools Protocol の Input.dispatchMouseEvent／dispatchKeyEvent／insertText で、信頼されたイベントとして入力した。OS のマウス・キーボードは使っていない（マスターの PC 操作を占有しない）。
・外部通信：なし。127.0.0.1 の自作静的サーバーだけを使った。
・外部ライブラリ・第三者コード：不使用。実装・テスト・ハーネスはすべて自作。

【実測ログ・GUI操作・正常動作】
・2026-12-18T17:33Z に最終実行。Edge 80/80、Chrome 80/80。Node 42/42（17:31Z）。
・GUI の実操作は、すべて信頼された入力（CDP）で行った。クリック、文字入力（insertText）、Enter、Shift+Tab。

【不具合・修正内容・再テスト・回帰検証】
・試験側の不具合（キーボード試験。製品コードの変更なし）
 ・初版：無効化された「元に戻す」ボタンへ focus() してから Shift+Tab した。import の直後は履歴が空で、このボタンは disabled のためフォーカスできず失敗した（Edge・Chrome とも 78/79）。
 ・修正1（不成立）：フォーカスを外し、文書の先頭から Tab。headless では body からフォーカスが移動せず、失敗した。開始点の扱いは環境に依存する。
 ・修正2（採用）：JSON 欄へフォーカスし、Shift+Tab で戻る。無効な undo／redo を飛ばして一覧の C1 へ到達し、Enter で選択できた。無効ボタンが Tab 順から除外されることの確認項目も追加した。
・回帰：Q10 だけを Edge・Chrome で再実行し、80/80 を確認した。モデルの変更はないため、Node は再実行していない。

【未実装・未解決・未検証・環境差】
・Firefox は未検証。
・実機の OS 入力（物理マウス・キーボード）では検証していない。理由は、マスターの PC 操作を占有しない方針のため。CDP の信頼されたイベントで代替した。
・画面の見た目（スクリーンショットの目視）は確認していない。DOM・状態・表示テキストで判定した。

【自己評価（最終採点ではない）】
9.0／10。機能・競合・非同期・GUI は全項目合格。試験側の修正が2回必要だったことと、Firefox 未検証の分を減点した。
```

---

## ★★FREYJA 最終提出報告【記入欄】

| 問題 | 自己評価（10点） | 未検証・未達項目 | 証拠 |
|---|---|---|---|
| Q01 | 9.5 | Firefox 未検証 | Edge 67/67・Chrome 67/67・Node 64/64（回答欄5） |
| Q02 | 9.0 | Firefox 未検証。next が失敗した側も解放するという解釈（問題文の文言に準拠） | Edge 52/52・Chrome 52/52・Node 49/49 |
| Q03 | 9.5 | Firefox 未検証 | Edge 55/55・Chrome 55/55・Node 46/46、unhandledrejection は陽性対照のみ |
| Q04 | 8.5 | Firefox 未検証。予測の誤り1件と試験設計の誤り1件（修正済み） | Edge 33/33・Chrome 33/33（初回 32・30）、Node 補助 |
| Q05 | 9.0 | Firefox 未検証。試験側の不具合1件と期待値の誤り1件（修正済み） | Edge 59/59・Chrome 59/59・Node 56/56、ランダム60件の違反0 |
| Q06 | 9.5 | Firefox 未検証 | Edge 42/42・Chrome 42/42・Node 39/39、往復1000件・不正1000件 |
| Q07 | 8.0（初回 9.0） | Firefox 未検証。試験側の不具合1件（修正済み）。BigInt 上限の製品欠陥（最終評価の指摘を受けて再提出で修正） | 再提出：Edge 59/59・Chrome 59/59・Node 56/56、5000ノードの循環（初回：52/52・52/52・49/49） |
| Q08 | 9.5 | Firefox 未検証 | Edge 85/85・Chrome 85/85・Node 82/82、全分割で不変 |
| Q09 | 9.5 | Firefox 未検証 | Edge 25/25・Chrome 25/25（実クリック・Enter・Space） |
| Q10 | 9.0 | Firefox 未検証。試験側の修正2回（修正済み）。見た目の目視は未確認 | Edge 80/80・Chrome 80/80（初回 78/79）・Node 42/42、200操作の不一致0 |
| 合計（100点） | 91.0（自己評価。最終採点ではない。初回提出時は 92.0） | Firefox は全問未検証 | 最終実行で全自動判定項目が合格 |

```text
【実行環境・使用技術・構文解析／ビルド結果】
・OS：Windows 11 Pro 10.0.26200 x64
・ブラウザー：Microsoft Edge 159.0.4402.55、Google Chrome 159.0.8154.59（headless、一時プロファイル）
・補助：Node.js v24.19.0
・Firefox：未インストールのため未検証（導入はマスターの判断待ち、無断インストールなし）
・使用技術：ECMAScript の標準 JavaScript（ES Modules）、標準 Web API（DOM・Shadow DOM・AbortController・TextEncoder／TextDecoder・Intl.Segmenter・CustomEvent）、HTML／CSS（実行用 GUI のみ）
・外部ライブラリ・フレームワーク・ビルドツール：不使用
・構文解析：全ファイルで node --check が成功。ビルド工程はない（ES Modules をそのまま配信）。
・仕様参照：ECMA-262 2027 ドラフトの目次（tc39.es/ecma262/multipage）で章番号を 2026-12-19 に確認。WHATWG の HTML・DOM・Encoding は節名のみ。

【実施したGUI・単体・統合テストと結果】
・単体：Q01～Q08 と Q10 のモデルは、各問の cases.mjs を Node とブラウザー（最小テスト画面）の両方で実行した。
・統合：
 ・Q03：classic script 1タスクの実測と、隔離ページでの未処理拒否の監視
 ・Q04：モジュールの評価順とゲートを、ケースごとに新しいコンテキストで確認
 ・Q09：伝播 fixture
 ・Q10：deferred loader による非同期と競合の6ケース
・GUI（CDP の信頼された入力、headless）：
 ・全問：テスト画面の起動、実行ボタンのクリック、結果表示、消去、終了
 ・Q09：実クリック・Enter・Space
 ・Q10：製品画面での選択、入力、保存（クリック・Enter）、エラー、undo／redo、export／import、Shift+Tab と Enter、終了処理
・最終の自動判定（Edge／Chrome／Node）：
 Q01 67／67／64、Q02 52／52／49、Q03 55／55／46、Q04 33／33／補助、Q05 59／59／56、Q06 42／42／39、Q07 59／59／56（再提出後。初回 52／52／49）、Q08 85／85／82、Q09 25／25／－、Q10 80／80／42。いずれも全件合格。

【正常動作を確認した機能】
・Q01：wrapMeter（serial F-09、count 4→6→7、add の同一参照・brand 維持、記述子一致、書込拒否、raw 不変）
・Q02：zipStrict（遅延取得、長さ検査、右→左の解放、例外の優先）
・Q03：observeOnce（ネイティブ同化、onSettle 1回、コールバック例外の隔離、不要な未処理拒否なし）
・Q04：循環 north／south の安全な初期化と live binding（9→15、評価順に依存しない）、top-level await ゲート
・Q05：runGraph（検査、入力順の選択、limit、失敗伝播、abort、listener 解除）
・Q06：FrostFrame の encode／decode（境界、BOM、UTF-8 検証、subarray）
・Q07：packGraph／unpackGraph（循環・共有・型の保存、非信頼入力の防御、prototype 汚染なし）
・Q08：逐次パーサー（分割不変、NFC、上限、絶対 offset）
・Q09：mountPanel（独立した複数 host、冪等な dispose、キーボード操作）
・Q10：注文管理画面（CAS、全体履歴の undo／redo、世代番号と AbortSignal、競合表示、atomic な import、textContent による安全な表示）

【発見した不具合・修正・再テスト】
初回提出では「製品コードの不具合はなく、各問の不具合はすべて試験側または予測側のもの」と報告した。最終評価の指摘を受けて確認したところ、Q07 に製品の欠陥があったため、この記載は誤りだった。
・Q04：予測の誤り（dynamic.html の評価順）。保証のない import の確定順を、試験が比較していた。
・Q05：協調終了させ忘れによる試験の待機。DAG の幅を見落とした期待値。
・Q07：テスト用ヘルパーの再帰によるスタックオーバーフロー。
・Q07（製品・再提出で修正）：BigInt の桁数上限が pack と unpack で不一致（pack が無検査で、unpack が拒否する文書を出力）、負の数の上限が符号の分だけ短い、"-0" を受け入れる。
・Q10：無効ボタンへの focus と、headless での Tab の開始点。
いずれも、原因・修正理由・修正前の値を各回答欄に記録した。該当する問だけを再実行し、全合格を確認した。合格済みで影響のない問は再実行していない。

【未実装・未解決・未検証】
・Firefox：全問未検証（未インストール）。
・物理的な OS 入力による GUI 操作は未実施。マスターの PC 操作を占有しないため、CDP の信頼されたイベントで代替した。
・Q10：画面の見た目は目視していない（DOM・状態・表示テキストで判定）。
・Q04：モジュールの取得順は記録した1回分の実例で、毎回は保証されない。
・解釈に基づく設計判断（各回答欄に根拠を記載）：
 ・Q02：失敗した側の解放
 ・Q05：同一 checkpoint 内の確定の基準
 ・Q06：-0 は +0 になる
 ・Q08：末尾の孤立サロゲートの offset
 ・Q07：BigInt の桁数上限（問題文にない自作の上限、符号を除いて 100000 桁）
・未実装：なし。

【第三者コード不使用・ライセンス確認結果】
・リポジトリの LICENSE.md（All Rights Reserved。所有者が指示したテストに必要な範囲で、読み取り・検証用コピー・実行・回答の記入とコミットを許可）を確認し、その範囲で作業した。
・解答コード・テストコード・テストデータ・ハーネスはすべて自作。第三者の完成コード、教材、外部ライブラリは使っていない。
・公式仕様は、章番号と見出しの確認だけに使った（本文の転載なし）。
・問題や解答を外部サービスへ送信していない。仕様ページの閲覧以外に外部通信はない。
・公開リポジトリへの提出は、受験要項8の「外部公開禁止」と両立しない可能性があるため、push 前にマスターの許可を求める。

【最終提出報告】
・全10問について、回答欄と最終提出報告を作業用の複製に記入した。
・最終実行では、全自動判定項目が Edge・Chrome（Q01～Q08 と Q10 は Node も）で合格した。
・Firefox は未検証。
・問題文・元コード・要求仕様・必須検証・採点基準は変更していない。
・自己評価の合計は 92.0 点（最終採点ではない）。（初回提出）
・再提出（2026-12-19）：Q07 の BigInt 復元処理を修正し、Q07 だけを3環境で再検証した（Edge 59/59、Chrome 59/59、Node 56/56）。自己評価の合計は 91.0 点（最終採点ではない）。
・状態：マスター確認待ち。最終採点と合否判定は Phantom Nightmare が行う。
```

最終採点・合否判定はPhantom Nightmareが行う。指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。
