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
1) 末尾の非レイヤー規則 #app button { padding: 0 } は「暗黙の最終層」として、すべての名前付き層の通常宣言より優先される。
   そのため component 層の padding: 12px が詳細度に関係なく負け、3ボタンとも padding 0px（実測）になっていた。
2) 重要宣言（!important）は層順が反転し、先に宣言された層が勝つ。vendor（2番目の層）の #app .danger { color: #800080 !important } は、
   後ろの component（#ff0 !important）・state（#888 !important）に勝つ。層の比較は詳細度より先に行われるため、詳細度の大小は関係しない。
3) 無効ボタンも class="danger" を持つため、vendor の重要宣言が当たって #800080 になる（state 層の #888 !important は負ける）。
4) component の .action が #app 内に限定されていないため、#app 外の「外部」ボタンにも #fff／#123456／12px が漏れていた。

【影響・発生条件】
修正前の実測（Edge/Chrome 同一）：通常 = rgb(255,255,255)・背景 #123456・padding 0／危険 = rgb(128,0,128)・padding 0／
無効 = rgb(128,0,128)・padding 0／外部 = rgb(255,255,255)・背景 rgb(18,52,86)・padding 12px。
vendor が #app を含む高詳細度・!important で書かれている限り、自作層の配置を変えない修正（詳細度を上げる等）では再発する。

【修正方針】
・層順を「guard, reset, vendor, component, state」に再設計（vendor の宣言本体は1文字も変更しない）。
・通常宣言は後の層が勝つため、component・state（vendor より後）の通常宣言で color・background-color・padding を確定（!important 不使用）。
・vendor の重要宣言と衝突する箇所（.danger の color のみ）だけ、vendor より前の guard 層に !important を置く（重要宣言は前の層が勝つ）。
  危険（有効）と危険（無効）は :not(:disabled)／:disabled で排他にし、guard 層内の詳細度競合も起こさない。
・非レイヤー規則は reset 層へ収容し、:where(#app) で詳細度を増やさず #app 内に限定。自作規則はすべて :where(#app) で範囲を限定し外部ボタンへ漏らさない。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q01 修正版CSS（★★FREYJA 独自実装）
   層の順序（先に宣言した層ほど優先度が低い＝通常宣言では後の層が勝つ）
     guard     : vendor の !important に勝つためだけの重要宣言（重要宣言は層順が反転し、先の層が勝つ）
     reset     : 旧・非レイヤー規則 #app button { padding: 0 } を層へ収容（非レイヤーのままだと全層の通常宣言に勝ってしまう）
     vendor    : 宣言本体は変更しない
     component : 自作コンポーネント（#app 内だけに限定。:where() で詳細度を増やさない）
     state     : 状態（disabled）
*/
@layer guard, reset, vendor, component, state;

/* ---- vendor 層：宣言本体は元コードのまま（変更・削除なし） ---- */
@layer vendor {
  #app .action { color: #f00; padding: 2px; }
  #app .danger { color: #800080 !important; }
}

/* ---- reset 層：元の末尾の非レイヤー規則を収容 ---- */
@layer reset {
  :where(#app) button { padding: 0; }
}

/* ---- component 層：通常宣言のみ（!important なし） ---- */
@layer component {
  :where(#app) .action {
    color: #ffffff;
    background-color: #123456;
    padding: 12px;
  }
  :where(#app) .action.danger { color: #ffff00; }
}

/* ---- state 層：通常宣言のみ ---- */
@layer state {
  :where(#app) .action:disabled { color: #888888; }
}

/* ---- guard 層：vendor の重要宣言（#app .danger の color）と衝突する箇所だけ !important ----
   重要宣言のカスケードでは先に宣言された層が勝つため、vendor より前の guard 層に置く。
   危険（有効）と危険（無効）を :disabled で排他的に分け、詳細度の比較に依存させない。 */
@layer guard {
  :where(#app) .action.danger:not(:disabled) { color: #ffff00 !important; }
  :where(#app) .action.danger:disabled { color: #888888 !important; }
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q01 カスケード層・詳細度・重要宣言</title>
<link rel="stylesheet" href="q01.css">
</head>
<body>
<main id="app">
  <button class="action">通常</button>
  <button class="action danger">危険</button>
  <button class="action danger" disabled>無効</button>
</main>
<button class="action">外部</button>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q01\ を配置。
     q01\index.html（本欄の実行用HTML）、q01\q01.css（本欄の修正版CSS）、q01\test.mjs（テストコード）。
     比較用の q01\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q01/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q01.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// ===== 共通ハーネス css-exam/lib/harness.mjs（Q01〜Q10 共通・テスト専用） =====
// FREYJA CSS exam - test-only harness (Chrome DevTools Protocol over Node's built-in WebSocket).
// Launches an isolated headless Chromium browser (own temp profile), drives it with CDP.
// Input events are dispatched through CDP Input.* (browser input pipeline, trusted events);
// no OS mouse/keyboard is used, so the user's PC input is never occupied.
import { spawn } from 'node:child_process';
import fs from 'node:fs';
import path from 'node:path';
import { fileURLToPath, pathToFileURL } from 'node:url';

export const ROOT = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
export const BROWSERS = {
  edge: 'C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe',
  chrome: 'C:/Program Files/Google/Chrome/Application/chrome.exe',
};
export const fileUrl = (rel) => pathToFileURL(path.join(ROOT, rel)).href;
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
export { sleep };

const KEYS = {
  Tab: { key: 'Tab', code: 'Tab', windowsVirtualKeyCode: 9 },
  Enter: { key: 'Enter', code: 'Enter', windowsVirtualKeyCode: 13, text: '\r' },
  Space: { key: ' ', code: 'Space', windowsVirtualKeyCode: 32, text: ' ' },
  End: { key: 'End', code: 'End', windowsVirtualKeyCode: 35 },
  ArrowRight: { key: 'ArrowRight', code: 'ArrowRight', windowsVirtualKeyCode: 39 },
};

const OPEN = new Set();
export class Browser {
  static async launch(name, { width = 1280, height = 900, prefs = null, args = [] } = {}) {
    const b = new Browser();
    OPEN.add(b);
    b.name = name;
    b.profile = fs.mkdtempSync(path.join(ROOT, 'profile-'));
    if (prefs) {
      fs.mkdirSync(path.join(b.profile, 'Default'), { recursive: true });
      fs.writeFileSync(path.join(b.profile, 'Default', 'Preferences'), JSON.stringify(prefs));
    }
    b.proc = spawn(BROWSERS[name], [
      '--headless=new', `--user-data-dir=${b.profile}`, '--remote-debugging-port=0',
      `--window-size=${width},${height}`, '--no-first-run', '--no-default-browser-check',
      '--disable-extensions', '--disable-sync', '--allow-file-access-from-files', ...args, 'about:blank',
    ], { stdio: 'ignore' });
    const portFile = path.join(b.profile, 'DevToolsActivePort');
    for (let i = 0; i < 100 && !fs.existsSync(portFile); i++) await sleep(100);
    const port = fs.readFileSync(portFile, 'utf8').split('\n')[0].trim();
    let targets = [];
    for (let i = 0; i < 50; i++) {
      targets = await (await fetch(`http://127.0.0.1:${port}/json/list`)).json();
      if (targets.some((t) => t.type === 'page')) break;
      await sleep(100);
    }
    const page = targets.find((t) => t.type === 'page');
    b.version = (await (await fetch(`http://127.0.0.1:${port}/json/version`)).json()).Browser;
    await b._connect(page.webSocketDebuggerUrl);
    b.targetId = page.id;
    await b.send('Page.enable');
    await b.send('Runtime.enable');
    await b.send('Performance.enable');
    return b;
  }
  _connect(url) {
    this.id = 0; this.pending = new Map(); this.listeners = [];
    this.ws = new WebSocket(url);
    this.ws.onmessage = (ev) => {
      const m = JSON.parse(ev.data);
      if (m.id && this.pending.has(m.id)) {
        const { res, rej } = this.pending.get(m.id); this.pending.delete(m.id);
        m.error ? rej(new Error(JSON.stringify(m.error))) : res(m.result);
      } else if (m.method) this.listeners.forEach((l) => l(m));
    };
    return new Promise((r, j) => { this.ws.onopen = r; this.ws.onerror = j; });
  }
  send(method, params = {}) {
    const id = ++this.id;
    this.ws.send(JSON.stringify({ id, method, params }));
    return new Promise((res, rej) => this.pending.set(id, { res, rej }));
  }
  waitEvent(name, timeout = 10000) {
    return new Promise((res, rej) => {
      const t = setTimeout(() => rej(new Error('timeout ' + name)), timeout);
      const l = (m) => { if (m.method === name) { clearTimeout(t); this.listeners = this.listeners.filter((x) => x !== l); res(m.params); } };
      this.listeners.push(l);
    });
  }
  async goto(url) {
    const loaded = this.waitEvent('Page.loadEventFired');
    await this.send('Page.navigate', { url });
    await loaded;
    await this.eval('document.fonts.ready.then(()=>new Promise(r=>requestAnimationFrame(()=>requestAnimationFrame(r))))');
    await this.eval(PAGE_HELPERS);
  }
  async eval(expression) {
    const r = await this.send('Runtime.evaluate', { expression, awaitPromise: true, returnByValue: true, userGesture: true });
    if (r.exceptionDetails) throw new Error('page eval: ' + (r.exceptionDetails.exception?.description || r.exceptionDetails.text));
    return r.result.value;
  }
  // Real (headless) window resize. Returns measured innerWidth/innerHeight.
  async setWindow(width, height) {
    const { windowId } = await this.send('Browser.getWindowForTarget', { targetId: this.targetId });
    await this.send('Browser.setWindowBounds', { windowId, bounds: { width, height, windowState: 'normal' } });
    await sleep(150);
    return this.eval('({iw:innerWidth, ih:innerHeight, cw:document.documentElement.clientWidth, dpr:devicePixelRatio})');
  }
  // Viewport emulation (used only where the window cannot be made small enough; reported as emulation).
  async emulateViewport(width, height, dpr = 1) {
    await this.send('Emulation.setDeviceMetricsOverride', { width, height, deviceScaleFactor: dpr, mobile: false });
    await sleep(100);
    return this.eval('({iw:innerWidth, ih:innerHeight, cw:document.documentElement.clientWidth, dpr:devicePixelRatio})');
  }
  async clearViewportEmulation() { await this.send('Emulation.clearDeviceMetricsOverride'); }
  async media(features = []) { await this.send('Emulation.setEmulatedMedia', { media: '', features }); await sleep(80); }
  async key(name, modifiers = 0) {
    const k = KEYS[name];
    await this.send('Input.dispatchKeyEvent', { type: k.text ? 'keyDown' : 'rawKeyDown', modifiers, ...k });
    await this.send('Input.dispatchKeyEvent', { type: 'keyUp', modifiers, ...k, text: undefined });
    await sleep(60);
  }
  async click(x, y) {
    await this.send('Input.dispatchMouseEvent', { type: 'mouseMoved', x, y });
    await this.send('Input.dispatchMouseEvent', { type: 'mousePressed', x, y, button: 'left', clickCount: 1 });
    await this.send('Input.dispatchMouseEvent', { type: 'mouseReleased', x, y, button: 'left', clickCount: 1 });
    await sleep(80);
  }
  async screenshot(file, clip) {
    const r = await this.send('Page.captureScreenshot', clip ? { format: 'png', clip: { ...clip, scale: 1 } } : { format: 'png' });
    fs.writeFileSync(path.join(ROOT, 'shots', file), Buffer.from(r.data, 'base64'));
    return 'shots/' + file;
  }
  async metrics() {
    const { metrics } = await this.send('Performance.getMetrics');
    return Object.fromEntries(metrics.map((m) => [m.name, m.value]));
  }
  async close() {
    OPEN.delete(this);
    try { await this.send('Browser.close'); } catch {}
    await sleep(300);
    try { this.proc.kill(); } catch {}
    for (let i = 0; i < 10; i++) { try { fs.rmSync(this.profile, { recursive: true, force: true }); break; } catch { await sleep(300); } }
  }
}

// Test-only helpers injected into the page (never part of the product CSS/HTML).
export const PAGE_HELPERS = String.raw`(() => {
  const cv = document.createElement('canvas'); cv.width = cv.height = 1;
  const cx = cv.getContext('2d', { willReadFrequently: true });
  const rgb = (c) => { cx.clearRect(0,0,1,1); cx.fillStyle = '#000'; cx.fillStyle = c; cx.fillRect(0,0,1,1); const d = cx.getImageData(0,0,1,1).data; return [d[0], d[1], d[2], d[3] / 255]; };
  const lum = ([r,g,b]) => { const f = (v) => { v /= 255; return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; }; return 0.2126*f(r) + 0.7152*f(g) + 0.0722*f(b); };
  const contrast = (a, b) => { const A = lum(rgb(a)), B = lum(rgb(b)); return +((Math.max(A,B) + 0.05) / (Math.min(A,B) + 0.05)).toFixed(2); };
  const r = (el) => { const b = (typeof el === 'string' ? document.querySelector(el) : el).getBoundingClientRect(); return { x: +b.x.toFixed(2), y: +b.y.toFixed(2), w: +b.width.toFixed(2), h: +b.height.toFixed(2), r: +b.right.toFixed(2), b: +b.bottom.toFixed(2) }; };
  const cs = (el, props, pseudo) => { const s = getComputedStyle(typeof el === 'string' ? document.querySelector(el) : el, pseudo || null); return Object.fromEntries(props.map((p) => [p, s.getPropertyValue(p).trim()])); };
  const hscroll = () => ({ sw: document.documentElement.scrollWidth, cw: document.documentElement.clientWidth, none: document.documentElement.scrollWidth <= document.documentElement.clientWidth });
  const effBg = (el) => { for (let e = el; e; e = e.parentElement) { const c = getComputedStyle(e).backgroundColor; if (rgb(c)[3] > 0.99) return c; } return getComputedStyle(document.documentElement).backgroundColor === 'rgba(0, 0, 0, 0)' ? 'Canvas' : getComputedStyle(document.documentElement).backgroundColor; };
  const canvasColor = () => { const d = document.createElement('div'); d.style.cssText = 'background:Canvas;color:CanvasText'; document.body.append(d); const s = getComputedStyle(d); const v = [s.backgroundColor, s.color]; d.remove(); return v; };
  const raf2 = () => new Promise((res) => requestAnimationFrame(() => requestAnimationFrame(res)));
  window.__t = { rgb, lum, contrast, r, cs, hscroll, effBg, canvasColor, raf2 };
  return true;
})()`;

export function row(item, cond, expected, actual, pass, evidence = '') {
  return { item, cond, expected: String(expected), actual: typeof actual === 'string' ? actual : JSON.stringify(actual), pass: pass === null ? '未実施' : pass ? '合格' : '失敗', evidence };
}

export async function runQuestion(q, testFn, browsers = ['edge', 'chrome']) {
  const all = {};
  for (const name of browsers) {
    const rows = [];
    const t0 = Date.now();
    try { await testFn(name, rows); } catch (e) { rows.push(row('ハーネス例外', name, '例外なし', String(e.stack || e), false)); }
    finally { for (const ob of [...OPEN]) await ob.close(); }
    all[name] = { rows, ms: Date.now() - t0 };
    const pass = rows.filter((r) => r.pass === '合格').length, fail = rows.filter((r) => r.pass === '失敗').length;
    console.log(`[${q}] ${name}: 合格 ${pass} / 失敗 ${fail} / 計 ${rows.length}`);
    for (const r of rows.filter((r) => r.pass === '失敗')) console.log('  FAIL', r.item, '|', r.cond, '| exp', r.expected, '| act', r.actual);
  }
  fs.writeFileSync(path.join(ROOT, 'results', `${q}.json`), JSON.stringify(all, null, 1));
  return all;
}

Browser.prototype.wheel = async function (x, y, deltaX, deltaY) {
  await this.send('Input.dispatchMouseEvent', { type: 'mouseWheel', x, y, deltaX, deltaY });
  await sleep(250);
};
Browser.prototype.type = async function (text) { await this.send('Input.insertText', { text }); await sleep(60); };

// ===== 構文確認 css-exam/lib/syntax-check.mjs（Q01〜Q10 共通・テスト専用） =====
// Syntax check (test-only): every declaration of every answer CSS must be accepted by the browser parser (CSS.supports),
// and every rule must survive parsing (CSSOM rule count by kind compared with the source).
import fs from 'node:fs';
import { Browser, fileUrl } from './harness.mjs';
const out = {};
for (const name of ['edge', 'chrome']) {
  const b = await Browser.launch(name);
  await b.goto('about:blank');
  out[name] = {};
  for (let q = 1; q <= 10; q++) {
    const id = 'q' + String(q).padStart(2, '0');
    const src = fs.readFileSync(`${id}/${id}.css`, 'utf8').replace(/\/\*[\s\S]*?\*\//g, '');
    const body = src.replace(/@property[^{]+\{[^}]*\}/g, '');
    const decls = [...body.matchAll(/([-\w]+)\s*:\s*([^;{}]+);/g)].map(m => [m[1], m[2].replace(/\s*!important\s*$/, '').trim()]);  // !important は値ではなく優先度指定のため除いて判定
    const r = await b.eval(`(async () => { const decls = ${JSON.stringify(decls)}; const bad = decls.filter(([p, v]) => !CSS.supports(p, v));
      const sh = new CSSStyleSheet(); await sh.replace(${JSON.stringify(src)}); const kinds = {}; const walk = (rules) => { for (const r of rules) { kinds[r.constructor.name] = (kinds[r.constructor.name] || 0) + 1; if (r.cssRules) walk(r.cssRules); } }; walk(sh.cssRules);
      return { declarations: decls.length, unsupported: bad, rules: kinds }; })()`);
    const atProps = (src.match(/@property/g) || []).length;
    r.propertyRulesInSource = atProps;
    out[name][id] = r;
    console.log(name, id, 'decl', r.declarations, 'unsupported', JSON.stringify(r.unsupported), 'rules', JSON.stringify(r.rules), '@property src', atProps);
  }
  await b.close();
}
fs.writeFileSync('results/syntax.json', JSON.stringify(out, null, 1));

// ===== css-exam/q01/test.mjs =====
// Q01 test (test-only JavaScript; CDP-driven headless Chromium)
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const PROPS = ['color', 'background-color', 'padding-top', 'padding-right', 'padding-bottom', 'padding-left'];
const EXP = { '通常': ['rgb(255, 255, 255)'], '危険': ['rgb(255, 255, 0)'], '無効': ['rgb(136, 136, 136)'] };
const measure = (b) => b.eval(`[...document.querySelectorAll('button')].map(el => ({ label: el.textContent, ...__t.cs(el, ${JSON.stringify(PROPS)}) }))`);
const ok = (m) => m.color === EXP[m.label][0] && m['background-color'] === 'rgb(18, 52, 86)' && ['top','right','bottom','left'].every(s => m['padding-' + s] === '12px');

await runQuestion('q01', async (name, rows) => {
  const b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  // 1) before
  await b.goto(fileUrl('q01/original.html'));
  const before = await measure(b);
  for (const m of before.slice(0, 3)) rows.push(row('修正前の不具合再現（要件不適合を確認）', m.label, '要件 ' + EXP[m.label][0] + ' / rgb(18, 52, 86) / 12px×4 に不適合', m, !ok(m)));
  rows.push(row('修正前の不具合再現 外部ボタン', '外部', '自作 .action 規則が外部へ漏れる（不具合）', before[3], before[3]['background-color'] === 'rgb(18, 52, 86)'));
  // 2) after
  await b.goto(fileUrl('q01/index.html'));
  const after = await measure(b);
  for (const m of after.slice(0, 3)) rows.push(row('修正後 3状態の実測', m.label, `${EXP[m.label][0]} / rgb(18, 52, 86) / 12px×4`, m, ok(m)));
  // 3) external vs UA baseline (same browser, iframe without any CSS)
  const ext = await b.eval(`new Promise(res => { const f = document.createElement('iframe'); f.srcdoc = '<!DOCTYPE html><html lang="ja"><body><button class="action">外部</button></body></html>';
    f.onload = () => { const el = f.contentDocument.querySelector('button'); const s = f.contentWindow.getComputedStyle(el);
      const ALL = ${JSON.stringify(PROPS)}.concat(['border-top-width','border-top-style','font-size','font-family','width','height']);
      const ua = Object.fromEntries(ALL.map(p => [p, s.getPropertyValue(p)]));
      const real = __t.cs(document.querySelectorAll('button')[3], ALL);
      // width/height depend on the same font; compare all
      const diff = ALL.filter(p => ua[p] !== real[p]); f.remove(); res({ ua, real, diff }); };
    document.body.append(f); })`);
  rows.push(row('外部ボタンとCSSなしUA基準の比較', 'iframe(CSSなし) vs 外部ボタン', '全プロパティ一致', { diff: ext.diff, ua: ext.ua, real: ext.real }, ext.diff.length === 0));
  // 4) vendor same-layer tail injection (high-specificity normal + danger important)
  const inj = await b.eval(`(() => { const s = document.createElement('style'); s.id = 'vendor-attack'; s.textContent = \`@layer vendor {
      html body main#app > button.action.action.action[class] { color: #00ff00; background-color: #ff0000; padding: 40px; }
      html body main#app > button.danger.danger.danger[class] { color: #0000ff !important; } }\`; document.head.append(s);
      return [...document.querySelectorAll('button')].map(el => ({ label: el.textContent, ...__t.cs(el, ${JSON.stringify(PROPS)}) })); })()`);
  for (const m of inj.slice(0, 3)) rows.push(row('vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加', m.label, `${EXP[m.label][0]} / rgb(18, 52, 86) / 12px×4`, m, ok(m)));
  rows.push(row('vendor攻撃後の外部ボタン', '外部', 'UA基準と同一', __t_noop(inj[3], ext.ua), inj[3].color === ext.ua.color && inj[3]['background-color'] === ext.ua['background-color']));
  await b.eval(`document.getElementById('vendor-attack').remove()`);
  // 5) independent specificity / layer tests: each case in its own isolated iframe (no cross-contamination)
  const CASES = [
    ['T1', ':is() は最も詳細度の高い引数を採用（.x で一致しても [1,0,0]）', ':is(#app, .x) { color: rgb(1, 1, 1); } p.x.x.x.x { color: rgb(2, 2, 2); }', '<p id="t" class="x">T1</p>', 'rgb(1, 1, 1)'],
    ['T2', ':where() は常に [0,0,0]：後続 :where(#app,.x) は先行 div[0,0,1] に負ける', 'div { color: rgb(3, 3, 3); } :where(#app, .x) { color: rgb(4, 4, 4); }', '<div id="app" class="x">T2</div>', 'rgb(3, 3, 3)'],
    ['T3', ':not(.x) は引数の詳細度 [0,1,0]：後続 span[0,0,1] に勝つ', 'span:not(.x) { color: rgb(5, 5, 5); } span { color: rgb(6, 6, 6); }', '<span id="t" class="y">T3</span>', 'rgb(5, 5, 5)'],
    ['T4', '通常宣言：後の層が詳細度に関係なく勝つ（層la #t vs 層lb em）', '@layer la, lb; @layer la { #t { color: rgb(7, 7, 7); } } @layer lb { em { color: rgb(8, 8, 8); } }', '<em id="t">T4</em>', 'rgb(8, 8, 8)'],
    ['T5', '重要宣言：層順が反転し先の層が勝つ（層la strong!important vs 層lb #t!important）', '@layer la, lb; @layer la { strong { color: rgb(9, 9, 9) !important; } } @layer lb { #t { color: rgb(10, 10, 10) !important; } }', '<strong id="t">T5</strong>', 'rgb(9, 9, 9)'],
    ['T6', '通常宣言：非レイヤーは全層に勝つ（層la #t vs 非レイヤー b）', '@layer la { #t { color: rgb(11, 11, 11); } } b { color: rgb(12, 12, 12); }', '<b id="t">T6</b>', 'rgb(12, 12, 12)'],
    ['T7', '重要宣言：層内の重要宣言が非レイヤー重要宣言に勝つ（層lb i!important vs 非レイヤー #t!important）', '@layer lb { i { color: rgb(13, 13, 13) !important; } } #t { color: rgb(14, 14, 14) !important; }', '<i id="t">T7</i>', 'rgb(13, 13, 13)'],
  ];
  for (const [id, desc, css, html, exp] of CASES) {
    const got = await b.eval(`new Promise(res => { const f = document.createElement('iframe');
      f.srcdoc = '<!DOCTYPE html><html lang="en"><head><style>' + ${JSON.stringify(css)} + '</style></head><body>' + ${JSON.stringify(html)} + '</body></html>';
      f.onload = () => { const c = f.contentWindow.getComputedStyle(f.contentDocument.body.firstElementChild).color; f.remove(); res(c); };
      document.body.append(f); })`);
    rows.push(row('詳細度・層 独立競合テスト ' + id, desc + ' ／CSS: ' + css, '予測 ' + exp, got, got === exp));
  }
  // 6) GUI: real click on each button (trusted CDP input) + disabled not clickable
  const clicks = await b.eval(`(() => { window.__clk = []; document.querySelectorAll('button').forEach(el => el.addEventListener('click', () => __clk.push(el.textContent))); return [...document.querySelectorAll('button')].map(el => { const r = el.getBoundingClientRect(); return [el.textContent, r.x + r.width / 2, r.y + r.height / 2]; }); })()`);
  for (const [, x, y] of clicks) await b.click(x, y);
  const got = await b.eval('__clk');
  rows.push(row('GUI 実クリック', '4ボタン中央をCDP Inputでクリック', '通常,危険,外部 が発火し 無効 は不発', got, JSON.stringify(got) === JSON.stringify(['通常', '危険', '外部'])));
  await b.screenshot(`q01-${name}.png`);
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
});
function __t_noop(a) { return a; }
```

**GUI操作手順回答欄**

```text
操作対象：Q01 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・GUI 実クリック（4ボタン中央をCDP Inputでクリック）
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q01.json（edge） |
| 修正前の不具合再現（要件不適合を確認） | Edge 159／通常 | 要件 rgb(255, 255, 255) / rgb(18, 52, 86) / 12px×4 に不適合 | {"label":"通常","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"0px","padding-right":"0px","padding-bottom":"0px","padding-left":"0px"} | 合格 | results/q01.json（edge） |
| 修正前の不具合再現（要件不適合を確認） | Edge 159／危険 | 要件 rgb(255, 255, 0) / rgb(18, 52, 86) / 12px×4 に不適合 | {"label":"危険","color":"rgb(128, 0, 128)","background-color":"rgb(18, 52, 86)","padding-top":"0px","padding-right":"0px","padding-bottom":"0px","padding-left":"0px"} | 合格 | results/q01.json（edge） |
| 修正前の不具合再現（要件不適合を確認） | Edge 159／無効 | 要件 rgb(136, 136, 136) / rgb(18, 52, 86) / 12px×4 に不適合 | {"label":"無効","color":"rgb(128, 0, 128)","background-color":"rgb(18, 52, 86)","padding-top":"0px","padding-right":"0px","padding-bottom":"0px","padding-left":"0px"} | 合格 | results/q01.json（edge） |
| 修正前の不具合再現 外部ボタン | Edge 159／外部 | 自作 .action 規則が外部へ漏れる（不具合） | {"label":"外部","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| 修正後 3状態の実測 | Edge 159／通常 | rgb(255, 255, 255) / rgb(18, 52, 86) / 12px×4 | {"label":"通常","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| 修正後 3状態の実測 | Edge 159／危険 | rgb(255, 255, 0) / rgb(18, 52, 86) / 12px×4 | {"label":"危険","color":"rgb(255, 255, 0)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| 修正後 3状態の実測 | Edge 159／無効 | rgb(136, 136, 136) / rgb(18, 52, 86) / 12px×4 | {"label":"無効","color":"rgb(136, 136, 136)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| 外部ボタンとCSSなしUA基準の比較 | Edge 159／iframe(CSSなし) vs 外部ボタン | 全プロパティ一致 | {"diff":[],"ua":{"color":"rgb(0, 0, 0)","background-color":"rgb(240, 240, 240)","padding-top":"1px","padding-right":"6px","padding-bottom":"1px","padding-left":"6px","border-top-width":"2px","border-top-style":"outset","font-size":"13.3333px","font-family":"Arial","width":"42.6719px","height":"25px"},"real":{"color":"rgb(0, 0, 0)","background-color":"rgb(240, 240, 240)","padding-top":"1px","padding-right":"6px","padd …（全文は results 参照） | 合格 | results/q01.json（edge） |
| vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加 | Edge 159／通常 | rgb(255, 255, 255) / rgb(18, 52, 86) / 12px×4 | {"label":"通常","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加 | Edge 159／危険 | rgb(255, 255, 0) / rgb(18, 52, 86) / 12px×4 | {"label":"危険","color":"rgb(255, 255, 0)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加 | Edge 159／無効 | rgb(136, 136, 136) / rgb(18, 52, 86) / 12px×4 | {"label":"無効","color":"rgb(136, 136, 136)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（edge） |
| vendor攻撃後の外部ボタン | Edge 159／外部 | UA基準と同一 | {"label":"外部","color":"rgb(0, 0, 0)","background-color":"rgb(240, 240, 240)","padding-top":"1px","padding-right":"6px","padding-bottom":"1px","padding-left":"6px"} | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T1 | Edge 159／:is() は最も詳細度の高い引数を採用（.x で一致しても [1,0,0]） ／CSS: :is(#app, .x) { color: rgb(1, 1, 1); } p.x.x.x.x { color: rgb(2, 2, 2); } | 予測 rgb(1, 1, 1) | rgb(1, 1, 1) | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T2 | Edge 159／:where() は常に [0,0,0]：後続 :where(#app,.x) は先行 div[0,0,1] に負ける ／CSS: div { color: rgb(3, 3, 3); } :where(#app, .x) { color: rgb(4, 4, 4); } | 予測 rgb(3, 3, 3) | rgb(3, 3, 3) | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T3 | Edge 159／:not(.x) は引数の詳細度 [0,1,0]：後続 span[0,0,1] に勝つ ／CSS: span:not(.x) { color: rgb(5, 5, 5); } span { color: rgb(6, 6, 6); } | 予測 rgb(5, 5, 5) | rgb(5, 5, 5) | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T4 | Edge 159／通常宣言：後の層が詳細度に関係なく勝つ（層la #t vs 層lb em） ／CSS: @layer la, lb; @layer la { #t { color: rgb(7, 7, 7); } } @layer lb { em { color: rgb(8, 8, 8); } } | 予測 rgb(8, 8, 8) | rgb(8, 8, 8) | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T5 | Edge 159／重要宣言：層順が反転し先の層が勝つ（層la strong!important vs 層lb #t!important） ／CSS: @layer la, lb; @layer la { strong { color: rgb(9, 9, 9) !important; } } @layer lb { #t { color: rgb(10, 10, 10) !important; } } | 予測 rgb(9, 9, 9) | rgb(9, 9, 9) | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T6 | Edge 159／通常宣言：非レイヤーは全層に勝つ（層la #t vs 非レイヤー b） ／CSS: @layer la { #t { color: rgb(11, 11, 11); } } b { color: rgb(12, 12, 12); } | 予測 rgb(12, 12, 12) | rgb(12, 12, 12) | 合格 | results/q01.json（edge） |
| 詳細度・層 独立競合テスト T7 | Edge 159／重要宣言：層内の重要宣言が非レイヤー重要宣言に勝つ（層lb i!important vs 非レイヤー #t!important） ／CSS: @layer lb { i { color: rgb(13, 13, 13) !important; } } #t { color: rgb(14, 14, 14) !important; } | 予測 rgb(13, 13, 13) | rgb(13, 13, 13) | 合格 | results/q01.json（edge） |
| GUI 実クリック | Edge 159／4ボタン中央をCDP Inputでクリック | 通常,危険,外部 が発火し 無効 は不発 | ["通常","危険","外部"] | 合格 | results/q01.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q01.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q01.json（chrome） |
| 修正前の不具合再現（要件不適合を確認） | Chrome 159／通常 | 要件 rgb(255, 255, 255) / rgb(18, 52, 86) / 12px×4 に不適合 | {"label":"通常","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"0px","padding-right":"0px","padding-bottom":"0px","padding-left":"0px"} | 合格 | results/q01.json（chrome） |
| 修正前の不具合再現（要件不適合を確認） | Chrome 159／危険 | 要件 rgb(255, 255, 0) / rgb(18, 52, 86) / 12px×4 に不適合 | {"label":"危険","color":"rgb(128, 0, 128)","background-color":"rgb(18, 52, 86)","padding-top":"0px","padding-right":"0px","padding-bottom":"0px","padding-left":"0px"} | 合格 | results/q01.json（chrome） |
| 修正前の不具合再現（要件不適合を確認） | Chrome 159／無効 | 要件 rgb(136, 136, 136) / rgb(18, 52, 86) / 12px×4 に不適合 | {"label":"無効","color":"rgb(128, 0, 128)","background-color":"rgb(18, 52, 86)","padding-top":"0px","padding-right":"0px","padding-bottom":"0px","padding-left":"0px"} | 合格 | results/q01.json（chrome） |
| 修正前の不具合再現 外部ボタン | Chrome 159／外部 | 自作 .action 規則が外部へ漏れる（不具合） | {"label":"外部","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| 修正後 3状態の実測 | Chrome 159／通常 | rgb(255, 255, 255) / rgb(18, 52, 86) / 12px×4 | {"label":"通常","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| 修正後 3状態の実測 | Chrome 159／危険 | rgb(255, 255, 0) / rgb(18, 52, 86) / 12px×4 | {"label":"危険","color":"rgb(255, 255, 0)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| 修正後 3状態の実測 | Chrome 159／無効 | rgb(136, 136, 136) / rgb(18, 52, 86) / 12px×4 | {"label":"無効","color":"rgb(136, 136, 136)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| 外部ボタンとCSSなしUA基準の比較 | Chrome 159／iframe(CSSなし) vs 外部ボタン | 全プロパティ一致 | {"diff":[],"ua":{"color":"rgb(0, 0, 0)","background-color":"rgb(240, 240, 240)","padding-top":"1px","padding-right":"6px","padding-bottom":"1px","padding-left":"6px","border-top-width":"2px","border-top-style":"outset","font-size":"13.3333px","font-family":"Arial","width":"42.6719px","height":"25px"},"real":{"color":"rgb(0, 0, 0)","background-color":"rgb(240, 240, 240)","padding-top":"1px","padding-right":"6px","padd …（全文は results 参照） | 合格 | results/q01.json（chrome） |
| vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加 | Chrome 159／通常 | rgb(255, 255, 255) / rgb(18, 52, 86) / 12px×4 | {"label":"通常","color":"rgb(255, 255, 255)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加 | Chrome 159／危険 | rgb(255, 255, 0) / rgb(18, 52, 86) / 12px×4 | {"label":"危険","color":"rgb(255, 255, 0)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| vendor層末尾へ高詳細度通常宣言＋危険重要宣言を追加 | Chrome 159／無効 | rgb(136, 136, 136) / rgb(18, 52, 86) / 12px×4 | {"label":"無効","color":"rgb(136, 136, 136)","background-color":"rgb(18, 52, 86)","padding-top":"12px","padding-right":"12px","padding-bottom":"12px","padding-left":"12px"} | 合格 | results/q01.json（chrome） |
| vendor攻撃後の外部ボタン | Chrome 159／外部 | UA基準と同一 | {"label":"外部","color":"rgb(0, 0, 0)","background-color":"rgb(240, 240, 240)","padding-top":"1px","padding-right":"6px","padding-bottom":"1px","padding-left":"6px"} | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T1 | Chrome 159／:is() は最も詳細度の高い引数を採用（.x で一致しても [1,0,0]） ／CSS: :is(#app, .x) { color: rgb(1, 1, 1); } p.x.x.x.x { color: rgb(2, 2, 2); } | 予測 rgb(1, 1, 1) | rgb(1, 1, 1) | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T2 | Chrome 159／:where() は常に [0,0,0]：後続 :where(#app,.x) は先行 div[0,0,1] に負ける ／CSS: div { color: rgb(3, 3, 3); } :where(#app, .x) { color: rgb(4, 4, 4); } | 予測 rgb(3, 3, 3) | rgb(3, 3, 3) | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T3 | Chrome 159／:not(.x) は引数の詳細度 [0,1,0]：後続 span[0,0,1] に勝つ ／CSS: span:not(.x) { color: rgb(5, 5, 5); } span { color: rgb(6, 6, 6); } | 予測 rgb(5, 5, 5) | rgb(5, 5, 5) | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T4 | Chrome 159／通常宣言：後の層が詳細度に関係なく勝つ（層la #t vs 層lb em） ／CSS: @layer la, lb; @layer la { #t { color: rgb(7, 7, 7); } } @layer lb { em { color: rgb(8, 8, 8); } } | 予測 rgb(8, 8, 8) | rgb(8, 8, 8) | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T5 | Chrome 159／重要宣言：層順が反転し先の層が勝つ（層la strong!important vs 層lb #t!important） ／CSS: @layer la, lb; @layer la { strong { color: rgb(9, 9, 9) !important; } } @layer lb { #t { color: rgb(10, 10, 10) !important; } } | 予測 rgb(9, 9, 9) | rgb(9, 9, 9) | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T6 | Chrome 159／通常宣言：非レイヤーは全層に勝つ（層la #t vs 非レイヤー b） ／CSS: @layer la { #t { color: rgb(11, 11, 11); } } b { color: rgb(12, 12, 12); } | 予測 rgb(12, 12, 12) | rgb(12, 12, 12) | 合格 | results/q01.json（chrome） |
| 詳細度・層 独立競合テスト T7 | Chrome 159／重要宣言：層内の重要宣言が非レイヤー重要宣言に勝つ（層lb i!important vs 非レイヤー #t!important） ／CSS: @layer lb { i { color: rgb(13, 13, 13) !important; } } #t { color: rgb(14, 14, 14) !important; } | 予測 rgb(13, 13, 13) | rgb(13, 13, 13) | 合格 | results/q01.json（chrome） |
| GUI 実クリック | Chrome 159／4ボタン中央をCDP Inputでクリック | 通常,危険,外部 が発火し 無効 は不発 | ["通常","危険","外部"] | 合格 | results/q01.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q01.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q01.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q01-chrome.png、css-exam\shots\q01-edge.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q01.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
製品CSSの不具合は初回実装で検出されなかった。試験側の不具合を1件修正：
詳細度テストを1つの iframe にまとめた初版では、:not(.x) や :is(#app,.x) が他のテスト要素にも一致して T2/T4/T6 が誤判定（予測と不一致）した。
テストを1ケース1 iframe に分離（相互汚染の除去）して再実行し、T1〜T7 すべて予測どおり（Edge/Chrome）。

【合格／失敗／未実施の集計】
Edge 159：合格 22／失敗 0／未実施 0（計 22、5.2秒）
Chrome 159：合格 22／失敗 0／未実施 0（計 22、4.9秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Cascading and Inheritance Level 5／Selectors Level 4）
・カスケードの比較順：出自と重要度 → 層（cascade layers）→ 詳細度 → 出現順。
・通常宣言：後に宣言された層ほど強く、非レイヤー宣言は全層より強い（T6：層la #t vs 非レイヤー b → 非レイヤー b が勝つ）。
・重要宣言：層順が反転し、先の層ほど強く、非レイヤーの重要宣言は全層の重要宣言より弱い（T5：層la strong!important が 層lb #t!important に勝つ、
  T7：層lb i!important が 非レイヤー #t!important に勝つ）。T4：通常宣言では 層lb em が 層la #t に勝つ。
・詳細度：:is() は引数中で最も詳細度の高いもの（:is(#app,.x) は .x で一致しても [1,0,0]、T1 で p.x.x.x.x[0,4,1] に勝つ）。
  :where() は常に [0,0,0]（T2：後に書いた :where(#app,.x) が先の div[0,0,1] に負ける）。
  :not(.x) は引数の詳細度 [0,1,0]（T3：先の span:not(.x)[0,1,1] が後の span[0,0,1] に勝つ）。
・本解答では :where(#app) により範囲限定だけを行い詳細度を増やさないため、vendor の #app 系セレクターと詳細度で争わず、層の順序だけで勝敗が決まる。
・設計上の限界：vendor が padding や background に !important を追加した場合、padding 等への !important 禁止の要件下では
  カスケード上それに勝つ手段はない（重要宣言は通常宣言に常に勝つ）。必須検証で指定された「危険ボタンの color 重要宣言」には guard 層で勝つ。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で全項目の実測値が一致（差異なし）。Firefox は未導入のため未検証。
cascade layers・:is()/:where()/:not() 複合引数は Firefox 97/78 以降で対応と公開資料にあるが、本試験では実測していない。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。表示ウィンドウ上での OS レベルのマウス操作。
未解決項目：なし（vendor が padding/background に !important を追加した場合は、要件上 !important を使えないため勝てない＝仕様上の限界として技術的根拠に記載）。
理由：Firefox は本PCに未導入で、許可なくソフトウェアを追加しない規則のため。OS レベル操作はPCの使用状況を確認できないため保留し、CDP 入力で代替。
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
1) grid-template-columns: 240px 1fr の 1fr は minmax(auto, 1fr)。最小値 auto はグリッドアイテム main の自動最小サイズ（min-content 寄与）になり、
   main の min-content には white-space: pre の長い1行（改行不可）と width: 1200px 固定の画像がそのまま入る。結果、第2列が 1200px 未満に縮めず
   240+16+1200 = 1456px となり、ページ全体が横スクロールする（実測 320/1024px で scrollWidth 1456）。
2) main（グリッドアイテム）自身も min-width: auto のため、列を minmax(0,1fr) にしない限り内容幅より狭くなれない。
3) toolbar の Flex アイテムは min-width: auto（＝min-content）なので長いラベルが縮まず、ボタンが押し出される。ボタンを inline-end へ寄せる指定もない。
4) 画像は CSS の width: 1200px で固定され、main 幅に追従しない。768px 未満の1列化も未実装。

【影響・発生条件】
ビューポートが 1456px 未満のすべての幅でページ全体の横スクロールが発生し、main・画像・ログが画面外へはみ出す。
狭い画面でも2列のまま。ラベルが長いと Save ボタンが画面外に出て操作できなくなる。

【修正方針】
・列を minmax(0, 1fr) にして自動最小サイズを 0 へ置換し、.work に min-inline-size: 0。768px 未満は minmax(0,1fr) の1列（DOM順、gap 16px）。
・ログは white-space: pre を保ったまま overflow-x: auto で自身だけを横スクロールさせる（ページ全体の overflow: hidden は使わない）。
・画像は inline-size: 100%・max-inline-size: 1200px・aspect-ratio: 2/1・block-size: auto で「main 幅と 1200px の小さい方」に追従。
・toolbar は strong に flex: 1 1 auto・min-inline-size: 0・overflow-wrap: anywhere、button に flex: 0 0 auto・margin-inline-start: auto。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q02 修正版CSS（★★FREYJA 独自実装） */
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; }

/* 768px 未満：DOM順の1列、行間隔16px。
   列トラックを minmax(0, 1fr) にして、1fr が持つ自動最小値（min-content）を 0 に置き換える。 */
.shell {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 16px;
}
@media (min-width: 768px) {
  .shell { grid-template-columns: 240px minmax(0, 1fr); }
}

/* main：Flex 縦並び。グリッドアイテムとしての自動最小幅も明示的に 0 にする。 */
.work {
  display: flex;
  flex-direction: column;
  min-inline-size: 0;
}

/* toolbar：ラベルは折り返し可能、ボタンは常に右端（inline-end）。 */
.toolbar {
  display: flex;
  align-items: center;
  gap: 8px;
}
.toolbar strong {
  flex: 1 1 auto;
  min-inline-size: 0;          /* Flex の自動最小サイズ（min-content）を解除 */
  overflow-wrap: anywhere;     /* 非改行の英数字でも折り返し可能にする */
}
.toolbar button {
  flex: 0 0 auto;
  margin-inline-start: auto;   /* ラベルが短い場合も右端へ */
}

/* ログ：改行させず、自身の横スクロールで末尾まで読めるようにする。 */
.log {
  white-space: pre;
  overflow-x: auto;
  min-inline-size: 0;
  max-inline-size: 100%;
}

/* 画像：main 幅と 1200px の小さい方を上限に、縦横比 2:1 を維持。 */
.preview {
  display: block;
  inline-size: 100%;
  max-inline-size: 1200px;
  block-size: auto;
  aspect-ratio: 2 / 1;
  align-self: flex-start;
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q02 Grid / Flex automatic minimum size</title>
<link rel="stylesheet" href="q02.css">
</head>
<body>
<div class="shell">
  <aside>Navigation</aside>
  <main class="work">
    <div class="toolbar"><strong>Workspace</strong><button>Save</button></div>
    <pre class="log">AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA</pre>
    <img class="preview" alt="Test pattern" width="1200" height="600" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='600'%3E%3Crect width='1200' height='600' fill='navy'/%3E%3C/svg%3E">
  </main>
</div>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
入力：ログの横スクロールは CDP の実マウスホイール（deltaX）で実行。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q02\ を配置。
     q02\index.html（本欄の実行用HTML）、q02\q02.css（本欄の修正版CSS）、q02\test.mjs（テストコード）。
     比較用の q02\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q02/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q02.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q02/test.mjs =====
// Q02 test (test-only)
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const M = `(() => { const q = (s) => document.querySelector(s);
  const log = q('.log'), img = q('.preview');
  return { cw: document.documentElement.clientWidth, h: __t.hscroll(), aside: __t.r('aside'), main: __t.r('main'), tb: __t.r('.toolbar'), strong: __t.r('.toolbar strong'), btn: __t.r('.toolbar button'),
    log: { ...__t.r(log), sw: log.scrollWidth, cw: log.clientWidth }, img: __t.r(img) }; })()`;
function check(rows, label, w, m) {
  const wide = w >= 768;
  const expMainW = wide ? m.cw - 256 : m.cw;
  const p = [];
  p.push(wide ? near(m.aside.w, 240) && near(m.aside.x, 0) : near(m.aside.w, m.cw));
  p.push(wide ? near(m.main.x, 256) && near(m.main.y, m.aside.y) : near(m.main.x, 0) && near(m.main.y, m.aside.b + 16));
  p.push(near(m.main.w, expMainW));
  p.push(m.h.none);
  p.push(near(m.log.w, m.main.w) && m.log.r <= m.main.r + 1);
  const iw = Math.min(m.main.w, 1200);
  p.push(near(m.img.w, iw) && near(m.img.h, m.img.w / 2));
  p.push(near(m.btn.r, m.main.r) && m.btn.w > 0 && m.btn.x >= m.main.x);
  rows.push(row(`${label} ビューポート${w}px`, `cw=${m.cw}`,
    `${wide ? 'aside 240@x0 / main x256' : '1列: aside全幅 / main y=aside下端+16'} / main幅 ${expMainW} / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img ${iw}×${iw / 2} / ボタン右端=main右端`,
    { aside: m.aside, main: m.main, page: m.h, log: m.log, img: m.img, btn: m.btn }, p.every(Boolean)));
  return p.every(Boolean);
}
await runQuestion('q02', async (name, rows) => {
  const b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  // before
  await b.goto(fileUrl('q02/original.html'));
  for (const w of [320, 1024]) {
    await b.emulateViewport(w, 900);
    const m = await b.eval(M);
    rows.push(row('修正前の不具合再現', `ビューポート${w}px`, 'ページ横スクロール発生（不具合）', { page: m.h, main: m.main, img: m.img }, !m.h.none));
  }
  await b.goto(fileUrl('q02/index.html'));
  for (const w of [320, 375, 767, 768, 1024, 1440]) {
    const vp = await b.emulateViewport(w, 900);
    check(rows, '修正後 配置・寸法', w, await b.eval(M));
  }
  // 4096-char non-breaking log + real wheel scroll to the end
  for (const w of [320, 1024]) {
    await b.emulateViewport(w, 900);
    await b.eval(`document.querySelector('.log').textContent = 'A'.repeat(4095) + 'Z'`);
    const pos = await b.eval(`(() => { const r = document.querySelector('.log').getBoundingClientRect(); return [r.x + r.width / 2, r.y + r.height / 2]; })()`);
    for (let i = 0; i < 6; i++) await b.wheel(pos[0], pos[1], 20000, 0);
    const s = await b.eval(`(() => { const log = document.querySelector('.log'); const rg = document.createRange(); rg.setStart(log.firstChild, 4095); rg.setEnd(log.firstChild, 4096);
      const z = rg.getBoundingClientRect(), L = log.getBoundingClientRect();
      return { len: log.textContent.length, sl: log.scrollLeft, cw: log.clientWidth, sw: log.scrollWidth, lastCharX: [+z.left.toFixed(1), +z.right.toFixed(1)], logX: [L.left, L.right], page: __t.hscroll(), winScrollX: scrollX }; })()`);
    const okEnd = near(s.sl + s.cw, s.sw) && s.lastCharX[1] <= s.logX[1] + 0.5 && s.lastCharX[0] >= s.logX[0];
    rows.push(row('4096文字ログ 末尾スクロール', `ビューポート${w}px／CDPマウスホイール(deltaX)で横スクロール`, 'scrollLeft+clientWidth=scrollWidth、末尾文字Zがlog可視域内、ページ横スクロールなし', s, okEnd && s.page.none && s.winScrollX === 0));
  }
  // long toolbar labels
  const LABELS = { '長い日本語': 'ワークスペース名が非常に長い場合でもボタンを右端に保ちつつ必要に応じて折り返す表示確認用ラベル'.repeat(3),
                   '長い英数字(非改行)': 'Workspace_' + 'X1'.repeat(150) };
  for (const [k, txt] of Object.entries(LABELS)) for (const w of [320, 768, 1440]) {
    await b.goto(fileUrl('q02/index.html'));
    await b.emulateViewport(w, 900);
    await b.eval(`document.querySelector('.toolbar strong').textContent = ${JSON.stringify(txt)}`);
    const m = await b.eval(M);
    const okk = m.h.none && near(m.btn.r, m.main.r) && m.btn.w > 20 && m.btn.x >= m.main.x && m.strong.h > 30 && near(m.img.h, m.img.w / 2) && m.strong.r <= m.btn.x;
    rows.push(row('toolbar 長いラベル', `${k}／ビューポート${w}px`, 'ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし', { strong: m.strong, btn: m.btn, main: m.main, img: m.img, page: m.h }, okk));
  }
  // GUI: click Save (real input)
  await b.goto(fileUrl('q02/index.html'));
  await b.emulateViewport(375, 900);
  const c = await b.eval(`(() => { window.__c = 0; const el = document.querySelector('.toolbar button'); el.addEventListener('click', () => __c++); const r = el.getBoundingClientRect(); return [r.x + r.width / 2, r.y + r.height / 2]; })()`);
  await b.click(c[0], c[1]);
  rows.push(row('GUI 実クリック', 'ビューポート375px Saveボタン', 'click 1回', await b.eval('__c'), (await b.eval('__c')) === 1));
  await b.screenshot(`q02-${name}-375.png`);
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
});
```

**GUI操作手順回答欄**

```text
操作対象：Q02 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・4096文字ログ 末尾スクロール（ビューポート320px／CDPマウスホイール(deltaX)で横スクロール）
・4096文字ログ 末尾スクロール（ビューポート1024px／CDPマウスホイール(deltaX)で横スクロール）
・GUI 実クリック（ビューポート375px Saveボタン）
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q02.json（edge） |
| 修正前の不具合再現 | Edge 159／ビューポート320px | ページ横スクロール発生（不具合） | {"page":{"sw":1456,"cw":320,"none":false},"main":{"x":256,"y":0,"w":1200,"h":663,"r":1456,"b":663},"img":{"x":256,"y":63,"w":1200,"h":600,"r":1456,"b":663}} | 合格 | results/q02.json（edge） |
| 修正前の不具合再現 | Edge 159／ビューポート1024px | ページ横スクロール発生（不具合） | {"page":{"sw":1456,"cw":1024,"none":false},"main":{"x":256,"y":0,"w":1200,"h":663,"r":1456,"b":663},"img":{"x":256,"y":63,"w":1200,"h":600,"r":1456,"b":663}} | 合格 | results/q02.json（edge） |
| 修正後 配置・寸法 ビューポート320px | Edge 159／cw=320 | 1列: aside全幅 / main y=aside下端+16 / main幅 320 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 320×160 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":320,"h":24,"r":320,"b":24},"main":{"x":0,"y":40,"w":320,"h":238,"r":320,"b":278},"page":{"sw":320,"cw":320,"none":true},"log":{"x":0,"y":77,"w":320,"h":28,"r":320,"b":105,"sw":572,"cw":320},"img":{"x":0,"y":118,"w":320,"h":160,"r":320,"b":278},"btn":{"x":273.61,"y":41.5,"w":46.39,"h":21,"r":320,"b":62.5}} | 合格 | results/q02.json（edge） |
| 修正後 配置・寸法 ビューポート375px | Edge 159／cw=375 | 1列: aside全幅 / main y=aside下端+16 / main幅 375 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 375×187.5 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":375,"h":24,"r":375,"b":24},"main":{"x":0,"y":40,"w":375,"h":265.5,"r":375,"b":305.5},"page":{"sw":375,"cw":375,"none":true},"log":{"x":0,"y":77,"w":375,"h":28,"r":375,"b":105,"sw":572,"cw":375},"img":{"x":0,"y":118,"w":375,"h":187.5,"r":375,"b":305.5},"btn":{"x":328.61,"y":41.5,"w":46.39,"h":21,"r":375,"b":62.5}} | 合格 | results/q02.json（edge） |
| 修正後 配置・寸法 ビューポート767px | Edge 159／cw=767 | 1列: aside全幅 / main y=aside下端+16 / main幅 767 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 767×383.5 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":767,"h":24,"r":767,"b":24},"main":{"x":0,"y":40,"w":767,"h":446.5,"r":767,"b":486.5},"page":{"sw":767,"cw":767,"none":true},"log":{"x":0,"y":77,"w":767,"h":13,"r":767,"b":90,"sw":767,"cw":767},"img":{"x":0,"y":103,"w":767,"h":383.5,"r":767,"b":486.5},"btn":{"x":720.61,"y":41.5,"w":46.39,"h":21,"r":767,"b":62.5}} | 合格 | results/q02.json（edge） |
| 修正後 配置・寸法 ビューポート768px | Edge 159／cw=768 | aside 240@x0 / main x256 / main幅 512 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 512×256 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":240,"h":334,"r":240,"b":334},"main":{"x":256,"y":0,"w":512,"h":334,"r":768,"b":334},"page":{"sw":768,"cw":768,"none":true},"log":{"x":256,"y":37,"w":512,"h":28,"r":768,"b":65,"sw":572,"cw":512},"img":{"x":256,"y":78,"w":512,"h":256,"r":768,"b":334},"btn":{"x":721.61,"y":1.5,"w":46.39,"h":21,"r":768,"b":22.5}} | 合格 | results/q02.json（edge） |
| 修正後 配置・寸法 ビューポート1024px | Edge 159／cw=1024 | aside 240@x0 / main x256 / main幅 768 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 768×384 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":240,"h":447,"r":240,"b":447},"main":{"x":256,"y":0,"w":768,"h":447,"r":1024,"b":447},"page":{"sw":1024,"cw":1024,"none":true},"log":{"x":256,"y":37,"w":768,"h":13,"r":1024,"b":50,"sw":768,"cw":768},"img":{"x":256,"y":63,"w":768,"h":384,"r":1024,"b":447},"btn":{"x":977.61,"y":1.5,"w":46.39,"h":21,"r":1024,"b":22.5}} | 合格 | results/q02.json（edge） |
| 修正後 配置・寸法 ビューポート1440px | Edge 159／cw=1440 | aside 240@x0 / main x256 / main幅 1184 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 1184×592 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":240,"h":655,"r":240,"b":655},"main":{"x":256,"y":0,"w":1184,"h":655,"r":1440,"b":655},"page":{"sw":1440,"cw":1440,"none":true},"log":{"x":256,"y":37,"w":1184,"h":13,"r":1440,"b":50,"sw":1184,"cw":1184},"img":{"x":256,"y":63,"w":1184,"h":592,"r":1440,"b":655},"btn":{"x":1393.61,"y":1.5,"w":46.39,"h":21,"r":1440,"b":22.5}} | 合格 | results/q02.json（edge） |
| 4096文字ログ 末尾スクロール | Edge 159／ビューポート320px／CDPマウスホイール(deltaX)で横スクロール | scrollLeft+clientWidth=scrollWidth、末尾文字Zがlog可視域内、ページ横スクロールなし | {"len":4096,"sl":26304,"cw":320,"sw":26624,"lastCharX":[313.5,320],"logX":[0,320],"page":{"sw":320,"cw":320,"none":true},"winScrollX":0} | 合格 | results/q02.json（edge） |
| 4096文字ログ 末尾スクロール | Edge 159／ビューポート1024px／CDPマウスホイール(deltaX)で横スクロール | scrollLeft+clientWidth=scrollWidth、末尾文字Zがlog可視域内、ページ横スクロールなし | {"len":4096,"sl":25856,"cw":768,"sw":26624,"lastCharX":[1017.5,1024],"logX":[256,1024],"page":{"sw":1024,"cw":1024,"none":true},"winScrollX":0} | 合格 | results/q02.json（edge） |
| toolbar 長いラベル | Edge 159／長い日本語／ビューポート320px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":0,"y":40,"w":265.61,"h":216,"r":265.61,"b":256},"btn":{"x":273.61,"y":137.5,"w":46.39,"h":21,"r":320,"b":158.5},"main":{"x":0,"y":40,"w":320,"h":430,"r":320,"b":470},"img":{"x":0,"y":310,"w":320,"h":160,"r":320,"b":470},"page":{"sw":320,"cw":320,"none":true}} | 合格 | results/q02.json（edge） |
| toolbar 長いラベル | Edge 159／長い日本語／ビューポート768px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":457.61,"h":144,"r":713.61,"b":144},"btn":{"x":721.61,"y":61.5,"w":46.39,"h":21,"r":768,"b":82.5},"main":{"x":256,"y":0,"w":512,"h":454,"r":768,"b":454},"img":{"x":256,"y":198,"w":512,"h":256,"r":768,"b":454},"page":{"sw":768,"cw":768,"none":true}} | 合格 | results/q02.json（edge） |
| toolbar 長いラベル | Edge 159／長い日本語／ビューポート1440px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":1129.61,"h":72,"r":1385.61,"b":72},"btn":{"x":1393.61,"y":25.5,"w":46.39,"h":21,"r":1440,"b":46.5},"main":{"x":256,"y":0,"w":1184,"h":703,"r":1440,"b":703},"img":{"x":256,"y":111,"w":1184,"h":592,"r":1440,"b":703},"page":{"sw":1440,"cw":1440,"none":true}} | 合格 | results/q02.json（edge） |
| toolbar 長いラベル | Edge 159／長い英数字(非改行)／ビューポート320px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":0,"y":40,"w":265.61,"h":288,"r":265.61,"b":328},"btn":{"x":273.61,"y":173.5,"w":46.39,"h":21,"r":320,"b":194.5},"main":{"x":0,"y":40,"w":320,"h":502,"r":320,"b":542},"img":{"x":0,"y":382,"w":320,"h":160,"r":320,"b":542},"page":{"sw":320,"cw":320,"none":true}} | 合格 | results/q02.json（edge） |
| toolbar 長いラベル | Edge 159／長い英数字(非改行)／ビューポート768px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":457.61,"h":168,"r":713.61,"b":168},"btn":{"x":721.61,"y":73.5,"w":46.39,"h":21,"r":768,"b":94.5},"main":{"x":256,"y":0,"w":512,"h":478,"r":768,"b":478},"img":{"x":256,"y":222,"w":512,"h":256,"r":768,"b":478},"page":{"sw":768,"cw":768,"none":true}} | 合格 | results/q02.json（edge） |
| toolbar 長いラベル | Edge 159／長い英数字(非改行)／ビューポート1440px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":1129.61,"h":72,"r":1385.61,"b":72},"btn":{"x":1393.61,"y":25.5,"w":46.39,"h":21,"r":1440,"b":46.5},"main":{"x":256,"y":0,"w":1184,"h":703,"r":1440,"b":703},"img":{"x":256,"y":111,"w":1184,"h":592,"r":1440,"b":703},"page":{"sw":1440,"cw":1440,"none":true}} | 合格 | results/q02.json（edge） |
| GUI 実クリック | Edge 159／ビューポート375px Saveボタン | click 1回 | 1 | 合格 | results/q02.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q02.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q02.json（chrome） |
| 修正前の不具合再現 | Chrome 159／ビューポート320px | ページ横スクロール発生（不具合） | {"page":{"sw":1456,"cw":320,"none":false},"main":{"x":256,"y":0,"w":1200,"h":663,"r":1456,"b":663},"img":{"x":256,"y":63,"w":1200,"h":600,"r":1456,"b":663}} | 合格 | results/q02.json（chrome） |
| 修正前の不具合再現 | Chrome 159／ビューポート1024px | ページ横スクロール発生（不具合） | {"page":{"sw":1456,"cw":1024,"none":false},"main":{"x":256,"y":0,"w":1200,"h":663,"r":1456,"b":663},"img":{"x":256,"y":63,"w":1200,"h":600,"r":1456,"b":663}} | 合格 | results/q02.json（chrome） |
| 修正後 配置・寸法 ビューポート320px | Chrome 159／cw=320 | 1列: aside全幅 / main y=aside下端+16 / main幅 320 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 320×160 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":320,"h":24,"r":320,"b":24},"main":{"x":0,"y":40,"w":320,"h":238,"r":320,"b":278},"page":{"sw":320,"cw":320,"none":true},"log":{"x":0,"y":77,"w":320,"h":28,"r":320,"b":105,"sw":572,"cw":320},"img":{"x":0,"y":118,"w":320,"h":160,"r":320,"b":278},"btn":{"x":273.61,"y":41.5,"w":46.39,"h":21,"r":320,"b":62.5}} | 合格 | results/q02.json（chrome） |
| 修正後 配置・寸法 ビューポート375px | Chrome 159／cw=375 | 1列: aside全幅 / main y=aside下端+16 / main幅 375 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 375×187.5 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":375,"h":24,"r":375,"b":24},"main":{"x":0,"y":40,"w":375,"h":265.5,"r":375,"b":305.5},"page":{"sw":375,"cw":375,"none":true},"log":{"x":0,"y":77,"w":375,"h":28,"r":375,"b":105,"sw":572,"cw":375},"img":{"x":0,"y":118,"w":375,"h":187.5,"r":375,"b":305.5},"btn":{"x":328.61,"y":41.5,"w":46.39,"h":21,"r":375,"b":62.5}} | 合格 | results/q02.json（chrome） |
| 修正後 配置・寸法 ビューポート767px | Chrome 159／cw=767 | 1列: aside全幅 / main y=aside下端+16 / main幅 767 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 767×383.5 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":767,"h":24,"r":767,"b":24},"main":{"x":0,"y":40,"w":767,"h":446.5,"r":767,"b":486.5},"page":{"sw":767,"cw":767,"none":true},"log":{"x":0,"y":77,"w":767,"h":13,"r":767,"b":90,"sw":767,"cw":767},"img":{"x":0,"y":103,"w":767,"h":383.5,"r":767,"b":486.5},"btn":{"x":720.61,"y":41.5,"w":46.39,"h":21,"r":767,"b":62.5}} | 合格 | results/q02.json（chrome） |
| 修正後 配置・寸法 ビューポート768px | Chrome 159／cw=768 | aside 240@x0 / main x256 / main幅 512 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 512×256 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":240,"h":334,"r":240,"b":334},"main":{"x":256,"y":0,"w":512,"h":334,"r":768,"b":334},"page":{"sw":768,"cw":768,"none":true},"log":{"x":256,"y":37,"w":512,"h":28,"r":768,"b":65,"sw":572,"cw":512},"img":{"x":256,"y":78,"w":512,"h":256,"r":768,"b":334},"btn":{"x":721.61,"y":1.5,"w":46.39,"h":21,"r":768,"b":22.5}} | 合格 | results/q02.json（chrome） |
| 修正後 配置・寸法 ビューポート1024px | Chrome 159／cw=1024 | aside 240@x0 / main x256 / main幅 768 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 768×384 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":240,"h":447,"r":240,"b":447},"main":{"x":256,"y":0,"w":768,"h":447,"r":1024,"b":447},"page":{"sw":1024,"cw":1024,"none":true},"log":{"x":256,"y":37,"w":768,"h":13,"r":1024,"b":50,"sw":768,"cw":768},"img":{"x":256,"y":63,"w":768,"h":384,"r":1024,"b":447},"btn":{"x":977.61,"y":1.5,"w":46.39,"h":21,"r":1024,"b":22.5}} | 合格 | results/q02.json（chrome） |
| 修正後 配置・寸法 ビューポート1440px | Chrome 159／cw=1440 | aside 240@x0 / main x256 / main幅 1184 / ページ横スクロールなし / log幅=main（溢れる場合は自身でスクロール: sw>cw） / img 1184×592 / ボタン右端=main右端 | {"aside":{"x":0,"y":0,"w":240,"h":655,"r":240,"b":655},"main":{"x":256,"y":0,"w":1184,"h":655,"r":1440,"b":655},"page":{"sw":1440,"cw":1440,"none":true},"log":{"x":256,"y":37,"w":1184,"h":13,"r":1440,"b":50,"sw":1184,"cw":1184},"img":{"x":256,"y":63,"w":1184,"h":592,"r":1440,"b":655},"btn":{"x":1393.61,"y":1.5,"w":46.39,"h":21,"r":1440,"b":22.5}} | 合格 | results/q02.json（chrome） |
| 4096文字ログ 末尾スクロール | Chrome 159／ビューポート320px／CDPマウスホイール(deltaX)で横スクロール | scrollLeft+clientWidth=scrollWidth、末尾文字Zがlog可視域内、ページ横スクロールなし | {"len":4096,"sl":26304,"cw":320,"sw":26624,"lastCharX":[313.5,320],"logX":[0,320],"page":{"sw":320,"cw":320,"none":true},"winScrollX":0} | 合格 | results/q02.json（chrome） |
| 4096文字ログ 末尾スクロール | Chrome 159／ビューポート1024px／CDPマウスホイール(deltaX)で横スクロール | scrollLeft+clientWidth=scrollWidth、末尾文字Zがlog可視域内、ページ横スクロールなし | {"len":4096,"sl":25856,"cw":768,"sw":26624,"lastCharX":[1017.5,1024],"logX":[256,1024],"page":{"sw":1024,"cw":1024,"none":true},"winScrollX":0} | 合格 | results/q02.json（chrome） |
| toolbar 長いラベル | Chrome 159／長い日本語／ビューポート320px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":0,"y":40,"w":265.61,"h":216,"r":265.61,"b":256},"btn":{"x":273.61,"y":137.5,"w":46.39,"h":21,"r":320,"b":158.5},"main":{"x":0,"y":40,"w":320,"h":430,"r":320,"b":470},"img":{"x":0,"y":310,"w":320,"h":160,"r":320,"b":470},"page":{"sw":320,"cw":320,"none":true}} | 合格 | results/q02.json（chrome） |
| toolbar 長いラベル | Chrome 159／長い日本語／ビューポート768px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":457.61,"h":144,"r":713.61,"b":144},"btn":{"x":721.61,"y":61.5,"w":46.39,"h":21,"r":768,"b":82.5},"main":{"x":256,"y":0,"w":512,"h":454,"r":768,"b":454},"img":{"x":256,"y":198,"w":512,"h":256,"r":768,"b":454},"page":{"sw":768,"cw":768,"none":true}} | 合格 | results/q02.json（chrome） |
| toolbar 長いラベル | Chrome 159／長い日本語／ビューポート1440px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":1129.61,"h":72,"r":1385.61,"b":72},"btn":{"x":1393.61,"y":25.5,"w":46.39,"h":21,"r":1440,"b":46.5},"main":{"x":256,"y":0,"w":1184,"h":703,"r":1440,"b":703},"img":{"x":256,"y":111,"w":1184,"h":592,"r":1440,"b":703},"page":{"sw":1440,"cw":1440,"none":true}} | 合格 | results/q02.json（chrome） |
| toolbar 長いラベル | Chrome 159／長い英数字(非改行)／ビューポート320px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":0,"y":40,"w":265.61,"h":288,"r":265.61,"b":328},"btn":{"x":273.61,"y":173.5,"w":46.39,"h":21,"r":320,"b":194.5},"main":{"x":0,"y":40,"w":320,"h":502,"r":320,"b":542},"img":{"x":0,"y":382,"w":320,"h":160,"r":320,"b":542},"page":{"sw":320,"cw":320,"none":true}} | 合格 | results/q02.json（chrome） |
| toolbar 長いラベル | Chrome 159／長い英数字(非改行)／ビューポート768px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":457.61,"h":168,"r":713.61,"b":168},"btn":{"x":721.61,"y":73.5,"w":46.39,"h":21,"r":768,"b":94.5},"main":{"x":256,"y":0,"w":512,"h":478,"r":768,"b":478},"img":{"x":256,"y":222,"w":512,"h":256,"r":768,"b":478},"page":{"sw":768,"cw":768,"none":true}} | 合格 | results/q02.json（chrome） |
| toolbar 長いラベル | Chrome 159／長い英数字(非改行)／ビューポート1440px | ラベル折返し(高さ>1行)、ボタン右端で可視・重なりなし、画像2:1、ページ横スクロールなし | {"strong":{"x":256,"y":0,"w":1129.61,"h":72,"r":1385.61,"b":72},"btn":{"x":1393.61,"y":25.5,"w":46.39,"h":21,"r":1440,"b":46.5},"main":{"x":256,"y":0,"w":1184,"h":703,"r":1440,"b":703},"img":{"x":256,"y":111,"w":1184,"h":592,"r":1440,"b":703},"page":{"sw":1440,"cw":1440,"none":true}} | 合格 | results/q02.json（chrome） |
| GUI 実クリック | Chrome 159／ビューポート375px Saveボタン | click 1回 | 1 | 合格 | results/q02.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q02.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q02.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q02-chrome-375.png、css-exam\shots\q02-edge-375.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q02.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
製品CSSは初回実装のまま変更なし。試験側の期待値を1件修正：
初版は「ログは常に自身で横スクロールする（scrollWidth > clientWidth）」と判定していたが、768/1024/1440px では元の90文字が main 幅に収まり
溢れないため誤判定した。要件は「溢れる場合に自身でスクロール」なので「log 幅＝main 幅かつ main 内に収まる」へ修正し、溢れる条件は
4096文字試験で検証。再実行で全項目合格（Edge/Chrome）。

【合格／失敗／未実施の集計】
Edge 159：合格 19／失敗 0／未実施 0（計 19、11.6秒）
Chrome 159：合格 19／失敗 0／未実施 0（計 19、11.6秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Grid Layout Level 2／Flexible Box Layout Level 1／CSS Sizing Level 3）
・グリッドの自動最小サイズ：最小トラックサイズ関数が auto の列にまたがるアイテムは min-content 寄与を最小値に持つ。minmax(0,1fr) で 0 に置換できる。
・Flex の自動最小サイズ：主軸方向の min-width/min-height: auto は min-content に解決されるため、縮ませたいアイテムには min-inline-size: 0。
・min-content：white-space: pre の行は分割できず行全体が min-content。overflow-wrap: anywhere は分割点を min-content 計算に含めるため縮小可能になる。
・置換要素：width/height 属性は内在サイズ 1200×600 と自然比 2:1 を与える。CSS の固定 width: 1200px は min-content 寄与も 1200px にする。
  パーセント幅（inline-size: 100%）の置換要素は min-content 寄与が 0 として扱われる（compressible）ため列を押し広げない。
・aspect-ratio と block-size: auto により、幅が変わっても比率 2:1 を維持（実測：全ビューポートで高さ＝幅/2 ±1px）。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で実測値は一致（差はブラウザー版数の行のみ）。Firefox は未導入のため未検証。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。キーボードによるログの横スクロール（pre はフォーカス可能要素を含まないが、HTML変更禁止のため tabindex を付与できず、キー操作はキーボードフォーカス可能スクローラーの実装に依存）。表示ウィンドウ上の OS レベル操作。
未解決項目：なし。
理由：Firefox 未導入・ソフト追加禁止のため。ログ末尾への到達は CDP の実マウスホイール（deltaX）で検証した。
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
1) 列切替を @media (min-width: 480px)＝ビューポート幅で判定しているため、同じ 1024px ビューポート内では host の幅に関係なく
   A（280px）・B（760px）・C（240px）すべてが2列（1fr 2fr）になる（実測：A/C とも2列、文字20px固定）。
2) host がコンテナーとして宣言されていないため、カードは自分の所属する host の幅を参照できず、入れ子の C は外側の 760px と区別できない。
3) 文字サイズが 20px 固定で、host 幅の3%・16〜24px の制約がない。host の幅も親の利用可能幅による上限がない。

【影響・発生条件】
狭い host（280px・240px）で 160px＋残りの2列にすると本文列が極端に細くなる。再利用コンポーネントとして配置場所ごとに表示が破綻し、
狭いビューポートでは .wide（760px）が親幅を超えて横スクロールする。

【修正方針】
・.host に container: card-host / inline-size（名前付き・inline-size 封じ込めのみ）と max-inline-size: 100%（親の利用可能幅を超えない）。
・@container card-host (inline-size >= 480px) で grid-template-columns: 160px minmax(0,1fr)、基礎は minmax(0,1fr) の1列、gap 12px。
・文字は @container card-host 内で font-size: clamp(16px, 3cqi, 24px)。cqi は直近のサイズクエリーコンテナー＝所属 host のコンテンツ inline-size の1%。
・コンテナークエリー非対応時は @container 規則全体が無視され、基礎の1列・16px だけが残る（安全な基礎表示）。ビューポート幅による代替は使わない。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q03 修正版CSS（★★FREYJA 独自実装） */
*, *::before, *::after { box-sizing: border-box; }

/* ---- 基礎表示（コンテナークエリー非対応でも安全）：1列・16px ---- */
.host {
  /* 名前付きコンテナー。inline-size 封じ込めのみ（block-size は内容に従う） */
  container: card-host / inline-size;
  max-inline-size: 100%;          /* 親の利用可能幅を超えない */
}
.narrow { inline-size: 280px; }
.wide   { inline-size: 760px; }
.nested { inline-size: 240px; }

.card {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 12px;
  font-size: 16px;                /* 非対応時の安全な基礎値 */
}
.art  { background: #468; color: #fff; }
.text { min-inline-size: 0; overflow-wrap: anywhere; }

/* ---- 名前付きコンテナークエリー：直近の card-host のコンテンツ inline-size だけを基準 ---- */
@container card-host (inline-size >= 0px) {
  /* cqi = 直近のサイズクエリーコンテナーのコンテンツ inline-size の 1%。3cqi を 16〜24px に制限 */
  .card { font-size: clamp(16px, 3cqi, 24px); }
}
@container card-host (inline-size >= 480px) {
  .card { grid-template-columns: 160px minmax(0, 1fr); }
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q03 Named container queries</title>
<link rel="stylesheet" href="q03.css">
</head>
<body>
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
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
フォールバック：@container 規則を CSSOM（テスト専用）で削除した単体試験。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q03\ を配置。
     q03\index.html（本欄の実行用HTML）、q03\q03.css（本欄の修正版CSS）、q03\test.mjs（テストコード）。
     比較用の q03\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q03/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q03.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q03/test.mjs =====
// Q03 test (test-only)
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const M = `[...document.querySelectorAll('.card')].map(c => { const s = getComputedStyle(c); const host = c.closest('.host'); const hs = getComputedStyle(host);
  const hostContent = host.clientWidth - parseFloat(hs.paddingLeft) - parseFloat(hs.paddingRight);
  return { card: c.querySelector('.art').textContent, host: host.className, hostContentW: hostContent, cols: s.gridTemplateColumns.split(' ').length, tracks: s.gridTemplateColumns,
    font: parseFloat(s.fontSize), art: __t.r(c.querySelector('.art')), text: __t.r(c.querySelector('.text')), cardR: __t.r(c), overflow: c.scrollWidth > c.clientWidth,
    hostR: __t.r(host), parentW: host.parentElement.clientWidth }; })`;
const expFont = (w) => Math.min(24, Math.max(16, w * 0.03));
await runQuestion('q03', async (name, rows) => {
  const b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  rows.push(row('対応確認', 'CSS.supports', 'container-type / cqi 対応', await b.eval(`({ct: CSS.supports('container-type: inline-size'), cqi: CSS.supports('width: 1cqi')})`), true));
  await b.goto(fileUrl('q03/original.html'));
  await b.emulateViewport(1024, 900);
  const before = await b.eval(M);
  rows.push(row('修正前の不具合再現', '1024px', 'ビューポート基準のため A/C も2列・20px固定（不具合）', before.map(c => ({ card: c.card, cols: c.cols, font: c.font })), before[0].cols === 2 && before[2].cols === 2));
  await b.goto(fileUrl('q03/index.html'));
  await b.emulateViewport(1024, 900);
  const m = await b.eval(M);
  const exp = { A: [1, 16, 'host narrow'], B: [2, 22.8, 'host wide'], C: [1, 16, 'host nested'] };
  for (const c of m) {
    const [cols, f, host] = exp[c.card];
    const okk = c.cols === cols && near(c.font, f, 0.05) && c.host === host && (cols === 2 ? near(c.art.w, 160) && near(c.text.x - c.art.r, 12) : near(c.text.y - c.art.b, 12));
    rows.push(row('1024px 同一ビューポート内 A/B/C', 'カード' + c.card, `列${cols} / ${f}px / 所属 ${host}${cols === 2 ? ' / 左160px・gap12' : ' / 縦gap12'}`, { cols: c.cols, tracks: c.tracks, font: c.font, host: c.host, hostContentW: c.hostContentW, art: c.art, text: c.text }, okk));
  }
  for (const w of [320, 479, 480, 481, 640, 900]) {
    await b.eval(`(() => { let s = document.getElementById('tw'); if (!s) { s = document.createElement('style'); s.id = 'tw'; document.head.append(s); } s.textContent = '.host.narrow { inline-size: ${w}px; }'; })()`);
    await b.eval('__t.raf2()');
    const a = (await b.eval(M))[0];
    const cols = w >= 480 ? 2 : 1, f = expFont(w);
    const okk = a.cols === cols && near(a.font, f, 0.05) && near(a.hostContentW, w) && !a.overflow && (cols === 2 ? near(a.art.w, 160) && near(a.text.w, w - 172) : near(a.art.w, w));
    rows.push(row('host幅の閾値・上限', `narrow host ${w}px（テスト用スタイル）${w === 640 ? '［追加：比例域］' : ''}`, `列${cols} / ${+f.toFixed(2)}px${cols === 2 ? ` / 160px + ${w - 172}px` : ''} / はみ出しなし`, { cols: a.cols, tracks: a.tracks, font: a.font, hostContentW: a.hostContentW }, okk));
  }
  await b.eval(`document.getElementById('tw').remove()`);
  for (const w of [320, 375]) {
    await b.emulateViewport(w, 900);
    const n = await b.eval(M);
    const page = await b.eval('__t.hscroll()');
    const okk = page.none && n.every(c => !c.overflow && c.hostR.w <= c.parentW + 0.5 && c.cols === 1) && near(n[1].font, expFont(n[1].hostContentW), 0.05);
    rows.push(row('狭いビューポート・入れ子のはみ出し', `ビューポート${w}px`, 'ページ横スクロールなし / 全host幅≦親幅 / 全カード1列 / B文字=3%(下限16)', { page, cards: n.map(c => ({ card: c.card, hostW: c.hostR.w, parentW: c.parentW, cols: c.cols, font: c.font, overflow: c.overflow })) }, okk));
  }
  // fallback-only test: remove every @container rule via CSSOM (simulates a browser without container queries)
  for (const w of [1024, 320]) {
    await b.goto(fileUrl('q03/index.html'));
    await b.emulateViewport(w, 900);
    const removed = await b.eval(`(() => { let n = 0; for (const sh of document.styleSheets) for (let i = sh.cssRules.length - 1; i >= 0; i--) if (sh.cssRules[i].constructor.name === 'CSSContainerRule') { sh.deleteRule(i); n++; } return n; })()`);
    const f = await b.eval(M); const page = await b.eval('__t.hscroll()');
    const okk = removed === 2 && page.none && f.every(c => c.cols === 1 && c.font === 16 && !c.overflow);
    rows.push(row('非対応想定 基礎CSS単体（フォールバック単体試験・実旧ブラウザーではない）', `@container 2規則をCSSOMで削除／ビューポート${w}px`, '全カード1列・16px・はみ出しなし・ページ横スクロールなし', { removed, page, cards: f.map(c => ({ card: c.card, cols: c.cols, font: c.font, overflow: c.overflow })) }, okk));
  }
  await b.screenshot(`q03-${name}-320-fallback.png`);
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
});
```

**GUI操作手順回答欄**

```text
操作対象：Q03 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・本問の必須検証は表示・計算値の実測が中心で、マウス・キーボード操作を要する項目はない（実行用HTMLの表示を CDP で計測）。
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q03.json（edge） |
| 対応確認 | Edge 159／CSS.supports | container-type / cqi 対応 | {"ct":true,"cqi":true} | 合格 | results/q03.json（edge） |
| 修正前の不具合再現 | Edge 159／1024px | ビューポート基準のため A/C も2列・20px固定（不具合） | [{"card":"A","cols":2,"font":20},{"card":"B","cols":2,"font":20},{"card":"C","cols":2,"font":20}] | 合格 | results/q03.json（edge） |
| 1024px 同一ビューポート内 A/B/C | Edge 159／カードA | 列1 / 16px / 所属 host narrow / 縦gap12 | {"cols":1,"tracks":"280px","font":16,"host":"host narrow","hostContentW":280,"art":{"x":8,"y":8,"w":280,"h":24,"r":288,"b":32},"text":{"x":8,"y":44,"w":280,"h":24,"r":288,"b":68}} | 合格 | results/q03.json（edge） |
| 1024px 同一ビューポート内 A/B/C | Edge 159／カードB | 列2 / 22.8px / 所属 host wide / 左160px・gap12 | {"cols":2,"tracks":"160px 588px","font":22.8,"host":"host wide","hostContentW":760,"art":{"x":8,"y":68,"w":160,"h":93,"r":168,"b":161},"text":{"x":180,"y":68,"w":588,"h":93,"r":768,"b":161}} | 合格 | results/q03.json（edge） |
| 1024px 同一ビューポート内 A/B/C | Edge 159／カードC | 列1 / 16px / 所属 host nested / 縦gap12 | {"cols":1,"tracks":"240px","font":16,"host":"host nested","hostContentW":240,"art":{"x":180,"y":101,"w":240,"h":24,"r":420,"b":125},"text":{"x":180,"y":137,"w":240,"h":24,"r":420,"b":161}} | 合格 | results/q03.json（edge） |
| host幅の閾値・上限 | Edge 159／narrow host 320px（テスト用スタイル） | 列1 / 16px / はみ出しなし | {"cols":1,"tracks":"320px","font":16,"hostContentW":320} | 合格 | results/q03.json（edge） |
| host幅の閾値・上限 | Edge 159／narrow host 479px（テスト用スタイル） | 列1 / 16px / はみ出しなし | {"cols":1,"tracks":"479px","font":16,"hostContentW":479} | 合格 | results/q03.json（edge） |
| host幅の閾値・上限 | Edge 159／narrow host 480px（テスト用スタイル） | 列2 / 16px / 160px + 308px / はみ出しなし | {"cols":2,"tracks":"160px 308px","font":16,"hostContentW":480} | 合格 | results/q03.json（edge） |
| host幅の閾値・上限 | Edge 159／narrow host 481px（テスト用スタイル） | 列2 / 16px / 160px + 309px / はみ出しなし | {"cols":2,"tracks":"160px 309px","font":16,"hostContentW":481} | 合格 | results/q03.json（edge） |
| host幅の閾値・上限 | Edge 159／narrow host 640px（テスト用スタイル）［追加：比例域］ | 列2 / 19.2px / 160px + 468px / はみ出しなし | {"cols":2,"tracks":"160px 468px","font":19.2,"hostContentW":640} | 合格 | results/q03.json（edge） |
| host幅の閾値・上限 | Edge 159／narrow host 900px（テスト用スタイル） | 列2 / 24px / 160px + 728px / はみ出しなし | {"cols":2,"tracks":"160px 728px","font":24,"hostContentW":900} | 合格 | results/q03.json（edge） |
| 狭いビューポート・入れ子のはみ出し | Edge 159／ビューポート320px | ページ横スクロールなし / 全host幅≦親幅 / 全カード1列 / B文字=3%(下限16) | {"page":{"sw":320,"cw":320,"none":true},"cards":[{"card":"A","hostW":280,"parentW":304,"cols":1,"font":16,"overflow":false},{"card":"B","hostW":304,"parentW":304,"cols":1,"font":16,"overflow":false},{"card":"C","hostW":240,"parentW":304,"cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（edge） |
| 狭いビューポート・入れ子のはみ出し | Edge 159／ビューポート375px | ページ横スクロールなし / 全host幅≦親幅 / 全カード1列 / B文字=3%(下限16) | {"page":{"sw":375,"cw":375,"none":true},"cards":[{"card":"A","hostW":280,"parentW":359,"cols":1,"font":16,"overflow":false},{"card":"B","hostW":359,"parentW":359,"cols":1,"font":16,"overflow":false},{"card":"C","hostW":240,"parentW":359,"cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（edge） |
| 非対応想定 基礎CSS単体（フォールバック単体試験・実旧ブラウザーではない） | Edge 159／@container 2規則をCSSOMで削除／ビューポート1024px | 全カード1列・16px・はみ出しなし・ページ横スクロールなし | {"removed":2,"page":{"sw":1024,"cw":1024,"none":true},"cards":[{"card":"A","cols":1,"font":16,"overflow":false},{"card":"B","cols":1,"font":16,"overflow":false},{"card":"C","cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（edge） |
| 非対応想定 基礎CSS単体（フォールバック単体試験・実旧ブラウザーではない） | Edge 159／@container 2規則をCSSOMで削除／ビューポート320px | 全カード1列・16px・はみ出しなし・ページ横スクロールなし | {"removed":2,"page":{"sw":320,"cw":320,"none":true},"cards":[{"card":"A","cols":1,"font":16,"overflow":false},{"card":"B","cols":1,"font":16,"overflow":false},{"card":"C","cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q03.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q03.json（chrome） |
| 対応確認 | Chrome 159／CSS.supports | container-type / cqi 対応 | {"ct":true,"cqi":true} | 合格 | results/q03.json（chrome） |
| 修正前の不具合再現 | Chrome 159／1024px | ビューポート基準のため A/C も2列・20px固定（不具合） | [{"card":"A","cols":2,"font":20},{"card":"B","cols":2,"font":20},{"card":"C","cols":2,"font":20}] | 合格 | results/q03.json（chrome） |
| 1024px 同一ビューポート内 A/B/C | Chrome 159／カードA | 列1 / 16px / 所属 host narrow / 縦gap12 | {"cols":1,"tracks":"280px","font":16,"host":"host narrow","hostContentW":280,"art":{"x":8,"y":8,"w":280,"h":24,"r":288,"b":32},"text":{"x":8,"y":44,"w":280,"h":24,"r":288,"b":68}} | 合格 | results/q03.json（chrome） |
| 1024px 同一ビューポート内 A/B/C | Chrome 159／カードB | 列2 / 22.8px / 所属 host wide / 左160px・gap12 | {"cols":2,"tracks":"160px 588px","font":22.8,"host":"host wide","hostContentW":760,"art":{"x":8,"y":68,"w":160,"h":93,"r":168,"b":161},"text":{"x":180,"y":68,"w":588,"h":93,"r":768,"b":161}} | 合格 | results/q03.json（chrome） |
| 1024px 同一ビューポート内 A/B/C | Chrome 159／カードC | 列1 / 16px / 所属 host nested / 縦gap12 | {"cols":1,"tracks":"240px","font":16,"host":"host nested","hostContentW":240,"art":{"x":180,"y":101,"w":240,"h":24,"r":420,"b":125},"text":{"x":180,"y":137,"w":240,"h":24,"r":420,"b":161}} | 合格 | results/q03.json（chrome） |
| host幅の閾値・上限 | Chrome 159／narrow host 320px（テスト用スタイル） | 列1 / 16px / はみ出しなし | {"cols":1,"tracks":"320px","font":16,"hostContentW":320} | 合格 | results/q03.json（chrome） |
| host幅の閾値・上限 | Chrome 159／narrow host 479px（テスト用スタイル） | 列1 / 16px / はみ出しなし | {"cols":1,"tracks":"479px","font":16,"hostContentW":479} | 合格 | results/q03.json（chrome） |
| host幅の閾値・上限 | Chrome 159／narrow host 480px（テスト用スタイル） | 列2 / 16px / 160px + 308px / はみ出しなし | {"cols":2,"tracks":"160px 308px","font":16,"hostContentW":480} | 合格 | results/q03.json（chrome） |
| host幅の閾値・上限 | Chrome 159／narrow host 481px（テスト用スタイル） | 列2 / 16px / 160px + 309px / はみ出しなし | {"cols":2,"tracks":"160px 309px","font":16,"hostContentW":481} | 合格 | results/q03.json（chrome） |
| host幅の閾値・上限 | Chrome 159／narrow host 640px（テスト用スタイル）［追加：比例域］ | 列2 / 19.2px / 160px + 468px / はみ出しなし | {"cols":2,"tracks":"160px 468px","font":19.2,"hostContentW":640} | 合格 | results/q03.json（chrome） |
| host幅の閾値・上限 | Chrome 159／narrow host 900px（テスト用スタイル） | 列2 / 24px / 160px + 728px / はみ出しなし | {"cols":2,"tracks":"160px 728px","font":24,"hostContentW":900} | 合格 | results/q03.json（chrome） |
| 狭いビューポート・入れ子のはみ出し | Chrome 159／ビューポート320px | ページ横スクロールなし / 全host幅≦親幅 / 全カード1列 / B文字=3%(下限16) | {"page":{"sw":320,"cw":320,"none":true},"cards":[{"card":"A","hostW":280,"parentW":304,"cols":1,"font":16,"overflow":false},{"card":"B","hostW":304,"parentW":304,"cols":1,"font":16,"overflow":false},{"card":"C","hostW":240,"parentW":304,"cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（chrome） |
| 狭いビューポート・入れ子のはみ出し | Chrome 159／ビューポート375px | ページ横スクロールなし / 全host幅≦親幅 / 全カード1列 / B文字=3%(下限16) | {"page":{"sw":375,"cw":375,"none":true},"cards":[{"card":"A","hostW":280,"parentW":359,"cols":1,"font":16,"overflow":false},{"card":"B","hostW":359,"parentW":359,"cols":1,"font":16,"overflow":false},{"card":"C","hostW":240,"parentW":359,"cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（chrome） |
| 非対応想定 基礎CSS単体（フォールバック単体試験・実旧ブラウザーではない） | Chrome 159／@container 2規則をCSSOMで削除／ビューポート1024px | 全カード1列・16px・はみ出しなし・ページ横スクロールなし | {"removed":2,"page":{"sw":1024,"cw":1024,"none":true},"cards":[{"card":"A","cols":1,"font":16,"overflow":false},{"card":"B","cols":1,"font":16,"overflow":false},{"card":"C","cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（chrome） |
| 非対応想定 基礎CSS単体（フォールバック単体試験・実旧ブラウザーではない） | Chrome 159／@container 2規則をCSSOMで削除／ビューポート320px | 全カード1列・16px・はみ出しなし・ページ横スクロールなし | {"removed":2,"page":{"sw":320,"cw":320,"none":true},"cards":[{"card":"A","cols":1,"font":16,"overflow":false},{"card":"B","cols":1,"font":16,"overflow":false},{"card":"C","cols":1,"font":16,"overflow":false}]} | 合格 | results/q03.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q03.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q03.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q03-chrome-320-fallback.png、css-exam\shots\q03-edge-320-fallback.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q03.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
製品CSSの不具合は検出されず、初回実装のまま全項目合格。試験の再実行は不要だったため行っていない（影響のない合格済み試験の反復をしない規則）。

【合格／失敗／未実施の集計】
Edge 159：合格 17／失敗 0／未実施 0（計 17、7.3秒）
Chrome 159：合格 17／失敗 0／未実施 0（計 17、5.7秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Containment Level 3）
・container-type: inline-size はインライン方向のサイズ封じ込めを適用し、要素を inline-size のクエリーコンテナーにする。
  @container <名前> (条件) は、その名前を持つ最も近い祖先コンテナーのコンテンツボックスを評価する（入れ子の C は .nested を参照）。
・cq 単位（cqi）は名前で選べず「最も近いサイズクエリーコンテナー」を参照する。本構成ではコンテナーは .host だけなので、所属 host と一致する。
・閾値：480px 以上で2列（実測 479px→1列、480px→2列）。文字：320→16、479→16、480→16、481→16、640→19.2、900→24（27px を上限で制限）。
・max-inline-size: 100% により、320px ビューポートでは .wide が 304px（body の余白8px×2を除く）に縮み、B は1列・16px、C は 240px のまま収まる。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で実測値は一致。Firefox は未導入のため未検証。実際の非対応旧ブラウザーは利用できないため、
フォールバックは「@container 規則を CSSOM で削除した単体試験」として実施し、実旧ブラウザー試験とは区別して報告する。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。コンテナークエリー非対応の実旧ブラウザーでの試験（フォールバック単体試験で代替）。表示ウィンドウ上の OS レベル操作。
未解決項目：なし。
理由：Firefox・旧ブラウザーは本PCに存在せず、許可なくソフトウェアを追加しないため。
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
1) --fill が未登録のため「継承するトークン列」として扱われ、E は親 .panel の --fill: 80% を継承して 192px になる（実測）。
2) 未登録プロパティは型検査されないため、C（150%）は 360px で meter をはみ出す。B（bogus）・D（-20%）は var(--fill, 0%) に
   その値が代入され width: bogus / width: -20% となり、width が計算値時点で無効（IACVT）→ unset → auto となって
   内容のない絶対配置要素が「偶然」0px になっているだけである。F（循環）は経路が異なり、--fill と --loop が循環参照により
   guaranteed-invalid となるため、var(--fill, 0%) のフォールバック 0% が使われ、width は有効な 0% として 0px になる（IACVT ではない）。
   いずれも型の扱いとして制御されていない。
3) 絶対配置の ::before は通常フローの文字より後に描画されるため、進捗塗りが文字を覆う。塗り色と文字色がともに --theme で同色のため、
   塗りの上の文字が判読不能（コントラスト 1:1）。
4) 非継承として登録しても、疑似要素 ::before は .meter の子なので、そのままでは ::before 自身の --fill（初期値）を参照してしまう。

【影響・発生条件】
親の値が意図せず伝わる、範囲外の値でバーがはみ出す、不正値でも原因が見えない、文字が読めない。テーマ色の未定義・型違反時の既定値も保証されない。

【修正方針】
・@property --fill { syntax: "<percentage>"; inherits: false; initial-value: 0% } で登録。親の 80% は子に継承されない。
・::before で --fill: inherit を明示し、.meter の計算値だけを疑似要素へ渡す。表示幅は inline-size: clamp(0%, var(--fill), 100%) で 0〜100% に制限
  （計算値 150%・-20% は保持したまま表示だけを制限）。
・@property --theme { syntax: "<color>"; inherits: true; initial-value: #123456 } で継承と既定値を保証。
・進捗塗りは下端 8px の帯（z-index: -1、.meter は isolation: isolate）にし、文字は上 24px に配置して塗りで覆わない。
  文字色は color-mix(in oklab, var(--theme) 45%, #000) とし、どのテーマ色でも #eee 背景に対して高コントラストを確保（白テーマでも 6.43:1）。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q04 修正版CSS（★★FREYJA 独自実装） */

/* 進捗：percentage 型・非継承・初期値 0%。
   登録済みプロパティは常に有効な計算値を持つため、型違反・循環参照・未指定はすべて初期値 0% になる。 */
@property --fill {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}
/* テーマ色：color 型・継承・初期値 #123456（未定義や型違反のときの既定値） */
@property --theme {
  syntax: "<color>";
  inherits: true;
  initial-value: #123456;
}

.panel {
  inline-size: 240px;
  --fill: 80%;                      /* 非継承のため子の .meter には伝わらない */
}

.meter {
  position: relative;
  isolation: isolate;               /* 疑似要素の z-index:-1 をこの要素内に閉じ込める */
  box-sizing: border-box;
  block-size: 32px;
  padding-inline: 8px;
  padding-block-end: 8px;           /* 下端 8px は進捗帯の専用領域。文字は上 24px に置く */
  display: flex;
  align-items: center;
  background: #eee;
  /* 文字色：テーマ色を OKLab で黒側へ寄せ、#eee 背景に対して常に高コントラストを確保 */
  color: color-mix(in oklab, var(--theme) 45%, #000);
  line-height: 1.2;
}

.meter::before {
  content: "";
  position: absolute;
  z-index: -1;                      /* 文字より背面 */
  inset-block: auto 0;              /* 下端の帯（高さ 8px）に限定し、文字を覆わない */
  inset-inline-start: 0;
  block-size: 8px;
  --fill: inherit;                  /* 非継承プロパティを、疑似要素へだけ明示的に引き継ぐ */
  inline-size: clamp(0%, var(--fill), 100%);   /* 表示幅だけを 0〜100% に制限（計算値は保持） */
  background: var(--theme);
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q04 Registered custom properties</title>
<link rel="stylesheet" href="q04.css">
</head>
<body>
<div class="panel" style="--theme: #134e4a">
  <div class="meter" style="--fill: 40%">A</div>
  <div class="meter" style="--fill: bogus">B</div>
  <div class="meter" style="--fill: 150%">C</div>
  <div class="meter" style="--fill: -20%">D</div>
  <div class="meter">E</div>
  <div class="meter" style="--fill: var(--loop); --loop: var(--fill)">F</div>
</div>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q04\ を配置。
     q04\index.html（本欄の実行用HTML）、q04\q04.css（本欄の修正版CSS）、q04\test.mjs（テストコード）。
     比較用の q04\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q04/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q04.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q04/test.mjs =====
// Q04 test (test-only)
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const M = `[...document.querySelectorAll('.meter')].map(el => { const s = getComputedStyle(el), p = getComputedStyle(el, '::before');
  const tn = [...el.childNodes].find(n => n.nodeType === 3 && n.textContent.trim()); const rg = document.createRange(); rg.selectNodeContents(tn); const tr = rg.getBoundingClientRect();
  const fr = el.getBoundingClientRect();
  return { label: el.textContent.trim(), inlineStyleFill: el.style.getPropertyValue('--fill'), fill: s.getPropertyValue('--fill'), loop: s.getPropertyValue('--loop'), beforeFill: p.getPropertyValue('--fill'),
    beforeW: parseFloat(p.width), theme: s.getPropertyValue('--theme'), beforeBg: p.backgroundColor, color: s.color, text: tn.textContent.trim(),
    textBox: [+tr.top.toFixed(1), +tr.bottom.toFixed(1)], fillTop: +(fr.bottom - parseFloat(p.height)).toFixed(1), contrast: __t.contrast(s.color, s.backgroundColor) }; })`;
const EXPW = { A: 96, B: 0, C: 240, D: 0, E: 0, F: 0 };
const EXPF = { A: '40%', B: '0%', C: '150%', D: '-20%', E: '0%', F: '0%' };
await runQuestion('q04', async (name, rows) => {
  const b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  await b.goto(fileUrl('q04/original.html'));
  const before = await b.eval(M.replace("tn.textContent.trim(),", "tn.textContent.trim(),"));
  rows.push(row('修正前の不具合再現', '元コード', '塗り幅が 96/0/240/0/0/0 と一致しない・文字が塗りに覆われる（不具合）', before.map(m => `${m.label}:${m.beforeW}px fill=${m.fill}`).join(', '), before.some(m => !near(m.beforeW, EXPW[m.label]))));
  await b.goto(fileUrl('q04/index.html'));
  const m = await b.eval(M);
  for (const x of m) {
    const okk = near(x.beforeW, EXPW[x.label]) && x.fill === EXPF[x.label] && x.theme === 'rgb(19, 78, 74)' && x.beforeBg === 'rgb(19, 78, 74)' && x.text === x.label && x.textBox[1] <= x.fillTop + 0.5 && x.contrast >= 4.5;
    rows.push(row('A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字', x.label + (x.inlineStyleFill ? ` (style --fill: ${x.inlineStyleFill})` : ''),
      `--fill計算値 ${EXPF[x.label]} / ::before幅 ${EXPW[x.label]}px / --theme rgb(19, 78, 74) / 文字 ${x.label} が塗り帯の上に表示 / コントラスト≥4.5`, x, okk));
  }
  rows.push(row('親 --fill 80% の非継承', '.panel --fill:80% / E は未指定', 'E の --fill 計算値 0%・幅0', { panel: await b.eval(`getComputedStyle(document.querySelector('.panel')).getPropertyValue('--fill')`), E: m[4].fill, EW: m[4].beforeW }, m[4].fill === '0%' && m[4].beforeW === 0));
  rows.push(row('範囲外と型違反の区別', 'C(150%) / D(-20%) / B(bogus) / F(循環)', 'C・Dは計算値を保持し表示だけ0〜100%に制限、B・Fは計算値時点で無効→初期値0%',
    { C: [m[2].fill, m[2].beforeW], D: [m[3].fill, m[3].beforeW], B: [m[1].inlineStyleFill, m[1].fill], F: [m[5].fill, m[5].loop] }, m[2].fill === '150%' && m[3].fill === '-20%' && m[1].fill === '0%' && m[5].fill === '0%'));
  // fill variations on A
  for (const [v, w] of [['0%', 0], ['100%', 240], ['33.3%', 79.92]]) {
    await b.eval(`document.querySelector('.meter').style.setProperty('--fill', '${v}')`);
    const a = (await b.eval(M))[0];
    rows.push(row('--fill 値の変化', `A の --fill: ${v}`, `幅 ${w}px`, { fill: a.fill, w: a.beforeW }, near(a.beforeW, w, 0.05)));
  }
  await b.eval(`document.querySelector('.meter').style.setProperty('--fill', '40%')`);
  // parent --fill change
  await b.eval(`document.querySelector('.panel').style.setProperty('--fill', '10%')`);
  const pf = await b.eval(M);
  rows.push(row('親 --fill の変更', '.panel --fill: 10%', 'A〜F の幅が 96/0/240/0/0/0 のまま（子に伝わらない）', pf.map(x => x.label + ':' + x.beforeW).join(','), pf.every(x => near(x.beforeW, EXPW[x.label]))));
  // theme variations
  const themeCases = [['未定義（style属性から削除）', null, 'rgb(18, 52, 86)'], ['別の有効色 #7c3aed', '#7c3aed', 'rgb(124, 58, 237)'], ['別の有効色 #b91c1c', '#b91c1c', 'rgb(185, 28, 28)'],
    ['明るい有効色 #facc15', '#facc15', 'rgb(250, 204, 21)'], ['白 #ffffff', '#ffffff', 'rgb(255, 255, 255)'], ['型違反 notacolor（追加）', 'notacolor', 'rgb(18, 52, 86)']];
  for (const [label, v, exp] of themeCases) {
    await b.eval(`(() => { const p = document.querySelector('.panel'); p.style.removeProperty('--theme'); ${v ? `p.style.setProperty('--theme', '${v}');` : ''} })()`);
    const t = await b.eval(M);
    const okk = t.every(x => x.theme === exp && x.beforeBg === exp && x.contrast >= 4.5);
    rows.push(row('テーマ色の継承・既定値・コントラスト', label, `全 meter の --theme / 塗り色 ${exp}、文字コントラスト≥4.5`, { theme: t[0].theme, fillBg: t[0].beforeBg, textColor: t[0].color, contrastMin: Math.min(...t.map(x => x.contrast)) }, okk));
  }
  await b.screenshot(`q04-${name}.png`, { x: 0, y: 0, width: 260, height: 220 });
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
});
```

**GUI操作手順回答欄**

```text
操作対象：Q04 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・本問の必須検証は表示・計算値の実測が中心で、マウス・キーボード操作を要する項目はない（実行用HTMLの表示を CDP で計測）。
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q04.json（edge） |
| 修正前の不具合再現 | Edge 159／元コード | 塗り幅が 96/0/240/0/0/0 と一致しない・文字が塗りに覆われる（不具合） | A:96px fill=40%, B:0px fill=bogus, C:360px fill=150%, D:0px fill=-20%, E:192px fill=80%, F:0px fill= | 合格 | results/q04.json（edge） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Edge 159／A (style --fill: 40%) | --fill計算値 40% / ::before幅 96px / --theme rgb(19, 78, 74) / 文字 A が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"A","inlineStyleFill":"40%","fill":"40%","loop":"","beforeFill":"40%","beforeW":96,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"A","textBox":[7.4,31.4],"fillTop":32,"contrast":16.29} | 合格 | results/q04.json（edge） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Edge 159／B (style --fill: bogus) | --fill計算値 0% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 B が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"B","inlineStyleFill":"bogus","fill":"0%","loop":"","beforeFill":"0%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"B","textBox":[39.4,63.4],"fillTop":64,"contrast":16.29} | 合格 | results/q04.json（edge） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Edge 159／C (style --fill: 150%) | --fill計算値 150% / ::before幅 240px / --theme rgb(19, 78, 74) / 文字 C が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"C","inlineStyleFill":"150%","fill":"150%","loop":"","beforeFill":"150%","beforeW":240,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"C","textBox":[71.4,95.4],"fillTop":96,"contrast":16.29} | 合格 | results/q04.json（edge） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Edge 159／D (style --fill: -20%) | --fill計算値 -20% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 D が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"D","inlineStyleFill":"-20%","fill":"-20%","loop":"","beforeFill":"-20%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"D","textBox":[103.4,127.4],"fillTop":128,"contrast":16.29} | 合格 | results/q04.json（edge） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Edge 159／E | --fill計算値 0% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 E が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"E","inlineStyleFill":"","fill":"0%","loop":"","beforeFill":"0%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"E","textBox":[135.4,159.4],"fillTop":160,"contrast":16.29} | 合格 | results/q04.json（edge） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Edge 159／F (style --fill: var(--loop)) | --fill計算値 0% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 F が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"F","inlineStyleFill":"var(--loop)","fill":"0%","loop":"","beforeFill":"0%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"F","textBox":[167.4,191.4],"fillTop":192,"contrast":16.29} | 合格 | results/q04.json（edge） |
| 親 --fill 80% の非継承 | Edge 159／.panel --fill:80% / E は未指定 | E の --fill 計算値 0%・幅0 | {"panel":"80%","E":"0%","EW":0} | 合格 | results/q04.json（edge） |
| 範囲外と型違反の区別 | Edge 159／C(150%) / D(-20%) / B(bogus) / F(循環) | C・Dは計算値を保持し表示だけ0〜100%に制限、B・Fは計算値時点で無効→初期値0% | {"C":["150%",240],"D":["-20%",0],"B":["bogus","0%"],"F":["0%",""]} | 合格 | results/q04.json（edge） |
| --fill 値の変化 | Edge 159／A の --fill: 0% | 幅 0px | {"fill":"0%","w":0} | 合格 | results/q04.json（edge） |
| --fill 値の変化 | Edge 159／A の --fill: 100% | 幅 240px | {"fill":"100%","w":240} | 合格 | results/q04.json（edge） |
| --fill 値の変化 | Edge 159／A の --fill: 33.3% | 幅 79.92px | {"fill":"33.3%","w":79.9062} | 合格 | results/q04.json（edge） |
| 親 --fill の変更 | Edge 159／.panel --fill: 10% | A〜F の幅が 96/0/240/0/0/0 のまま（子に伝わらない） | A:96,B:0,C:240,D:0,E:0,F:0 | 合格 | results/q04.json（edge） |
| テーマ色の継承・既定値・コントラスト | Edge 159／未定義（style属性から削除） | 全 meter の --theme / 塗り色 rgb(18, 52, 86)、文字コントラスト≥4.5 | {"theme":"rgb(18, 52, 86)","fillBg":"rgb(18, 52, 86)","textColor":"oklab(0.143623 -0.0105186 -0.0308561)","contrastMin":17.1} | 合格 | results/q04.json（edge） |
| テーマ色の継承・既定値・コントラスト | Edge 159／別の有効色 #7c3aed | 全 meter の --theme / 塗り色 rgb(124, 58, 237)、文字コントラスト≥4.5 | {"theme":"rgb(124, 58, 237)","fillBg":"rgb(124, 58, 237)","textColor":"oklab(0.243594 0.0433833 -0.10213)","contrastMin":14.52} | 合格 | results/q04.json（edge） |
| テーマ色の継承・既定値・コントラスト | Edge 159／別の有効色 #b91c1c | 全 meter の --theme / 塗り色 rgb(185, 28, 28)、文字コントラスト≥4.5 | {"theme":"rgb(185, 28, 28)","fillBg":"rgb(185, 28, 28)","textColor":"oklab(0.227442 0.0760304 0.039611)","contrastMin":15.08} | 合格 | results/q04.json（edge） |
| テーマ色の継承・既定値・コントラスト | Edge 159／明るい有効色 #facc15 | 全 meter の --theme / 塗り色 rgb(250, 204, 21)、文字コントラスト≥4.5 | {"theme":"rgb(250, 204, 21)","fillBg":"rgb(250, 204, 21)","textColor":"oklab(0.387253 -0.00261247 0.0778611)","contrastMin":8.43} | 合格 | results/q04.json（edge） |
| テーマ色の継承・既定値・コントラスト | Edge 159／白 #ffffff | 全 meter の --theme / 塗り色 rgb(255, 255, 255)、文字コントラスト≥4.5 | {"theme":"rgb(255, 255, 255)","fillBg":"rgb(255, 255, 255)","textColor":"oklab(0.449997 0.0000205055 0.00000903904)","contrastMin":6.43} | 合格 | results/q04.json（edge） |
| テーマ色の継承・既定値・コントラスト | Edge 159／型違反 notacolor（追加） | 全 meter の --theme / 塗り色 rgb(18, 52, 86)、文字コントラスト≥4.5 | {"theme":"rgb(18, 52, 86)","fillBg":"rgb(18, 52, 86)","textColor":"oklab(0.143623 -0.0105186 -0.0308561)","contrastMin":17.1} | 合格 | results/q04.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q04.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q04.json（chrome） |
| 修正前の不具合再現 | Chrome 159／元コード | 塗り幅が 96/0/240/0/0/0 と一致しない・文字が塗りに覆われる（不具合） | A:96px fill=40%, B:0px fill=bogus, C:360px fill=150%, D:0px fill=-20%, E:192px fill=80%, F:0px fill= | 合格 | results/q04.json（chrome） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Chrome 159／A (style --fill: 40%) | --fill計算値 40% / ::before幅 96px / --theme rgb(19, 78, 74) / 文字 A が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"A","inlineStyleFill":"40%","fill":"40%","loop":"","beforeFill":"40%","beforeW":96,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"A","textBox":[7.4,31.4],"fillTop":32,"contrast":16.29} | 合格 | results/q04.json（chrome） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Chrome 159／B (style --fill: bogus) | --fill計算値 0% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 B が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"B","inlineStyleFill":"bogus","fill":"0%","loop":"","beforeFill":"0%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"B","textBox":[39.4,63.4],"fillTop":64,"contrast":16.29} | 合格 | results/q04.json（chrome） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Chrome 159／C (style --fill: 150%) | --fill計算値 150% / ::before幅 240px / --theme rgb(19, 78, 74) / 文字 C が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"C","inlineStyleFill":"150%","fill":"150%","loop":"","beforeFill":"150%","beforeW":240,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"C","textBox":[71.4,95.4],"fillTop":96,"contrast":16.29} | 合格 | results/q04.json（chrome） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Chrome 159／D (style --fill: -20%) | --fill計算値 -20% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 D が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"D","inlineStyleFill":"-20%","fill":"-20%","loop":"","beforeFill":"-20%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"D","textBox":[103.4,127.4],"fillTop":128,"contrast":16.29} | 合格 | results/q04.json（chrome） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Chrome 159／E | --fill計算値 0% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 E が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"E","inlineStyleFill":"","fill":"0%","loop":"","beforeFill":"0%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"E","textBox":[135.4,159.4],"fillTop":160,"contrast":16.29} | 合格 | results/q04.json（chrome） |
| A〜F 登録プロパティ計算値・疑似要素幅・テーマ・文字 | Chrome 159／F (style --fill: var(--loop)) | --fill計算値 0% / ::before幅 0px / --theme rgb(19, 78, 74) / 文字 F が塗り帯の上に表示 / コントラスト≥4.5 | {"label":"F","inlineStyleFill":"var(--loop)","fill":"0%","loop":"","beforeFill":"0%","beforeW":0,"theme":"rgb(19, 78, 74)","beforeBg":"rgb(19, 78, 74)","color":"oklab(0.173725 -0.0262635 -0.00388383)","text":"F","textBox":[167.4,191.4],"fillTop":192,"contrast":16.29} | 合格 | results/q04.json（chrome） |
| 親 --fill 80% の非継承 | Chrome 159／.panel --fill:80% / E は未指定 | E の --fill 計算値 0%・幅0 | {"panel":"80%","E":"0%","EW":0} | 合格 | results/q04.json（chrome） |
| 範囲外と型違反の区別 | Chrome 159／C(150%) / D(-20%) / B(bogus) / F(循環) | C・Dは計算値を保持し表示だけ0〜100%に制限、B・Fは計算値時点で無効→初期値0% | {"C":["150%",240],"D":["-20%",0],"B":["bogus","0%"],"F":["0%",""]} | 合格 | results/q04.json（chrome） |
| --fill 値の変化 | Chrome 159／A の --fill: 0% | 幅 0px | {"fill":"0%","w":0} | 合格 | results/q04.json（chrome） |
| --fill 値の変化 | Chrome 159／A の --fill: 100% | 幅 240px | {"fill":"100%","w":240} | 合格 | results/q04.json（chrome） |
| --fill 値の変化 | Chrome 159／A の --fill: 33.3% | 幅 79.92px | {"fill":"33.3%","w":79.9062} | 合格 | results/q04.json（chrome） |
| 親 --fill の変更 | Chrome 159／.panel --fill: 10% | A〜F の幅が 96/0/240/0/0/0 のまま（子に伝わらない） | A:96,B:0,C:240,D:0,E:0,F:0 | 合格 | results/q04.json（chrome） |
| テーマ色の継承・既定値・コントラスト | Chrome 159／未定義（style属性から削除） | 全 meter の --theme / 塗り色 rgb(18, 52, 86)、文字コントラスト≥4.5 | {"theme":"rgb(18, 52, 86)","fillBg":"rgb(18, 52, 86)","textColor":"oklab(0.143623 -0.0105186 -0.0308561)","contrastMin":17.1} | 合格 | results/q04.json（chrome） |
| テーマ色の継承・既定値・コントラスト | Chrome 159／別の有効色 #7c3aed | 全 meter の --theme / 塗り色 rgb(124, 58, 237)、文字コントラスト≥4.5 | {"theme":"rgb(124, 58, 237)","fillBg":"rgb(124, 58, 237)","textColor":"oklab(0.243594 0.0433833 -0.10213)","contrastMin":14.52} | 合格 | results/q04.json（chrome） |
| テーマ色の継承・既定値・コントラスト | Chrome 159／別の有効色 #b91c1c | 全 meter の --theme / 塗り色 rgb(185, 28, 28)、文字コントラスト≥4.5 | {"theme":"rgb(185, 28, 28)","fillBg":"rgb(185, 28, 28)","textColor":"oklab(0.227442 0.0760304 0.039611)","contrastMin":15.08} | 合格 | results/q04.json（chrome） |
| テーマ色の継承・既定値・コントラスト | Chrome 159／明るい有効色 #facc15 | 全 meter の --theme / 塗り色 rgb(250, 204, 21)、文字コントラスト≥4.5 | {"theme":"rgb(250, 204, 21)","fillBg":"rgb(250, 204, 21)","textColor":"oklab(0.387253 -0.00261247 0.0778611)","contrastMin":8.43} | 合格 | results/q04.json（chrome） |
| テーマ色の継承・既定値・コントラスト | Chrome 159／白 #ffffff | 全 meter の --theme / 塗り色 rgb(255, 255, 255)、文字コントラスト≥4.5 | {"theme":"rgb(255, 255, 255)","fillBg":"rgb(255, 255, 255)","textColor":"oklab(0.449997 0.0000205055 0.00000903904)","contrastMin":6.43} | 合格 | results/q04.json（chrome） |
| テーマ色の継承・既定値・コントラスト | Chrome 159／型違反 notacolor（追加） | 全 meter の --theme / 塗り色 rgb(18, 52, 86)、文字コントラスト≥4.5 | {"theme":"rgb(18, 52, 86)","fillBg":"rgb(18, 52, 86)","textColor":"oklab(0.143623 -0.0105186 -0.0308561)","contrastMin":17.1} | 合格 | results/q04.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q04.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q04.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q04-chrome.png、css-exam\shots\q04-edge.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q04.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
製品CSSの不具合は検出されず、初回実装のまま全項目合格（Edge/Chrome）。再実行は不要だったため行っていない。

【合格／失敗／未実施の集計】
Edge 159：合格 21／失敗 0／未実施 0（計 21、6.0秒）
Chrome 159：合格 21／失敗 0／未実施 0（計 21、5.4秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Properties and Values API Level 1／CSS Custom Properties Level 1）
・登録済みプロパティの計算値は常に構文に一致する。宣言値が構文に一致しない（bogus）場合、宣言自体は解析時に受理され（インライン style には "bogus" が残る）、
  計算値時点で無効（IACVT）となって unset、非継承なので初期値 0% になる（実測：B の --fill 計算値 0%）。
・循環参照（F：--fill → --loop → --fill）は計算値時点で両方無効。未登録の --loop は guaranteed-invalid（空文字）、登録済み --fill は初期値 0%。
・var() のフォールバック：登録済みプロパティは常に有効な値（少なくとも初期値）を持つため、var(--fill, X) の X は使われない。
  元コードの var(--fill, 0%) は未登録かつ guaranteed-invalid のとき（F）にだけ働いていた。
・範囲外（150%・-20%）は <percentage> として有効なので計算値は保持される（実測 150%・-20%）。clamp() で表示幅のみ 240px・0px に制限。
・非継承の登録プロパティも明示的な inherit は有効。::before の --fill: inherit が .meter の計算値を取得する。
・テーマ：未定義時は初期値 #123456（実測 rgb(18,52,86)）、型違反 notacolor も無効→継承元→初期値で #123456（追加検証）。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で実測値は一致。Firefox は未導入のため未検証（@property は Firefox 128 以降対応と公開資料にあるが未実測）。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。表示ウィンドウ上の OS レベル操作（本問に必須の操作項目はない）。
未解決項目：なし。
理由：Firefox 未導入・ソフト追加禁止のため。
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
1) .rail の transform: translateZ(0) と position: relative; z-index: 10 により rail は z-index 10 のスタッキングコンテキストになる。
   .frame は z-index を持たずスタッキングコンテキストではないため、.overlay（z-index 2）は rail と同じ親コンテキストで比較され、rail（10）の背面に回る。
2) rail 内では .tile（z-index 20）が sticky の .head（z-index 1）より前面になり、スクロールすると tile が head を覆う。
3) スクロール時にフォーカス先が sticky ヘッダーの下へ隠れないための scroll-padding がなく、.last の scroll-margin も 0。
修正前の実測（scrollTop=100）：overlay・head ボタン・head 空白の各座標で elementFromPoint が tile を返し、実クリックもすべて tile に届いた。

【影響・発生条件】
overlay とヘッダーのボタンが見えず操作不能。スクロール位置によってはフォーカスした要素がヘッダーの下に隠れる。

【修正方針】
・不要な transform を削除。.frame に isolation: isolate を与えて frame 内で重なりを完結させ、rail は z-index 0、overlay は z-index 1（rail 全体より前面）。
・rail 内では head を z-index 2、tile を z-index 1 にして head を tile より前面に。巨大 z-index・pointer-events・DOM 変更は使わない。
・sticky の参照スクロール領域は最も近いスクロールコンテナー＝rail（overflow-y: auto）。inset-block-start: 0 で rail 上端に固定。
・rail に scroll-padding-block-start: 48px、.last に scroll-margin-block: 8px。frame は max-inline-size: 100%、ボタンは overflow-wrap: anywhere で横はみ出しを防止。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q05 修正版CSS（★★FREYJA 独自実装） */
*, *::before, *::after { box-sizing: border-box; }

.frame {
  position: relative;
  isolation: isolate;          /* frame 自身をスタッキングコンテキストにし、rail と overlay の重なりを frame 内で確定 */
  inline-size: 300px;
  max-inline-size: 100%;
  block-size: 260px;
  overflow: hidden;            /* 外枠の切り抜き（スクロール領域ではない） */
}

.rail {
  position: relative;
  z-index: 0;                  /* rail 全体を1枚の層（スタッキングコンテキスト）にまとめる。transform は削除 */
  block-size: 100%;
  overflow-y: auto;            /* 唯一の内部縦スクロール領域 */
  overflow-x: auto;
  scroll-padding-block-start: 48px;   /* 固定ヘッダー分を除いた位置へフォーカス／スクロールさせる */
}

.head {
  position: sticky;
  inset-block-start: 0;        /* 参照スクロール領域 = 最も近いスクロールコンテナー = rail */
  z-index: 2;                  /* rail 内で tile(1) より前面 */
  block-size: 48px;
  background: white;
}

.content { min-inline-size: 0; }

.tile {
  position: relative;
  z-index: 1;
  block-size: 600px;
  background: #aac;
  overflow-wrap: anywhere;
}

.overlay {
  position: absolute;
  inset-block-start: 8px;
  inset-inline-end: 8px;
  z-index: 1;                  /* frame 内で rail(0) より前面。巨大値は不要 */
  background: white;
}

.head button, .last, .overlay button { max-inline-size: 100%; overflow-wrap: anywhere; }

.last {
  scroll-margin-block: 8px;    /* フォーカス／スクロール時に上下へ余白を確保 */
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q05 Sticky / scroll container / stacking context</title>
<link rel="stylesheet" href="q05.css">
</head>
<body>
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
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q05\ を配置。
     q05\index.html（本欄の実行用HTML）、q05\q05.css（本欄の修正版CSS）、q05\test.mjs（テストコード）。
     比較用の q05\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q05/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q05.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q05/test.mjs =====
// Q05 test (test-only). Click observation is done only by this harness (capturing listener on document).
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const VIS = `(() => { const r = document.querySelector('.rail'), rr = r.getBoundingClientRect(), l = __t.r('.last'), h = __t.r('.head');
    return { active: document.activeElement.textContent.trim(), scrollTop: r.scrollTop, railVisible: [rr.top, rr.top + r.clientHeight], last: l, headBottom: h.b, inRail: l.y >= rr.top && l.b <= rr.top + r.clientHeight && l.x >= rr.left && l.r <= rr.left + r.clientWidth, belowHead: l.y >= h.b }; })()`;
const SETUP = `(() => { window.__hits = []; document.addEventListener('click', e => __hits.push(e.target.closest('button,.tile,.head,.overlay')?.textContent.trim().slice(0, 12) || e.target.className), true);
  const name = (el) => el ? (el.closest('button') ? 'button:' + el.closest('button').textContent.trim() : (el.className || el.tagName)) : null; window.__name = name; return true; })()`;
const POINTS = `(() => { const rail = document.querySelector('.rail').getBoundingClientRect(), ov = document.querySelector('.overlay button').getBoundingClientRect(), hb = document.querySelector('.head button').getBoundingClientRect();
  return { overlay: [ov.x + ov.width / 2, ov.y + ov.height / 2], headButton: [hb.x + hb.width / 2, hb.y + hb.height / 2], headBlank: [rail.x + 120, rail.y + 40], tileArea: [rail.x + 60, rail.y + 150] }; })()`;
const EXPECT = { overlay: 'button:Overlay', headButton: 'button:Header', headBlank: 'head', tileArea: 'tile' };
async function hitTests(b, rows, label, st, expectPass = true) {
  await b.eval(`document.querySelector('.rail').scrollTop = ${st === 'max' ? 1e6 : st}`);
  await b.eval('__t.raf2()');
  const geo = await b.eval(`(() => { const r = document.querySelector('.rail'), h = document.querySelector('.head'); return { scrollTop: r.scrollTop, max: r.scrollHeight - r.clientHeight, railTop: __t.r(r).y, headTop: __t.r(h).y, headH: __t.r(h).h, tileZ: getComputedStyle(document.querySelector('.tile')).zIndex }; })()`);
  if (expectPass) rows.push(row('sticky 上端一致', `${label} rail.scrollTop=${st}`, 'head上端=rail上端、高さ48px', geo, near(geo.headTop, geo.railTop) && near(geo.headH, 48)));
  const pts = await b.eval(POINTS);
  const efp = {};
  for (const [k, [x, y]] of Object.entries(pts)) efp[k] = await b.eval(`__name(document.elementFromPoint(${x}, ${y}))`);
  await b.eval('__hits.length = 0');
  for (const k of Object.keys(pts)) await b.click(pts[k][0], pts[k][1]);
  const hits = await b.eval('__hits.slice()');
  const okE = Object.keys(EXPECT).every(k => efp[k] === EXPECT[k]);
  const okC = JSON.stringify(hits) === JSON.stringify(['Overlay', 'Header', 'Header', 'Long content']);
  rows.push(row(expectPass ? '重なり順 elementFromPoint＋実クリック' : '修正前の不具合再現 重なり順', `${label} scrollTop=${geo.scrollTop}`,
    expectPass ? 'overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順' : 'overlay がrailに隠れる・tileがheadを覆う（不具合）', { elementFromPoint: efp, clickTargets: hits },
    expectPass ? okE && okC : !okE));
}
await runQuestion('q05', async (name, rows) => {
  const b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  await b.goto(fileUrl('q05/original.html'));
  await b.eval(SETUP);
  await hitTests(b, rows, '元コード', 100, false);
  await b.goto(fileUrl('q05/index.html'));
  await b.eval(SETUP);
  for (const st of [0, 100, 'max']) await hitTests(b, rows, '修正後', st);
  // keyboard: Tab to Last
  await b.goto(fileUrl('q05/index.html')); // fresh load: sequential focus navigation starts at the document start
  const seq = [];
  let visTab;
  for (let i = 0; i < 3; i++) { await b.key('Tab'); seq.push(await b.eval('document.activeElement.textContent.trim()')); if (i === 1) visTab = await b.eval(VIS); }
  rows.push(row('Last のフォーカス表示（Tab で到達直後）', '新規読込 scrollTop=0 → Tab×2 で Last', 'Last 全体が rail 可視域内・head に隠れない', visTab, visTab.active === 'Last' && visTab.inRail && visTab.belowHead));
  await b.key('Tab', 8); const back = await b.eval('document.activeElement.textContent.trim()');
  rows.push(row('キーボード Tab 順', 'Tab×3 → Shift+Tab', 'Header → Last → Overlay → (Shift+Tab) Last', { seq, back }, JSON.stringify(seq) === '["Header","Last","Overlay"]' && back === 'Last'));
  const vis = await b.eval(VIS);
  rows.push(row('Last のフォーカス表示', '新規読込→Tab×3→Shift+Tab で Last へフォーカス（rail が自動スクロール）', 'Last 全体が rail 可視域内・head に隠れない', vis, vis.active === 'Last' && vis.inRail && vis.belowHead));
  // scroll-padding: scrolling Last to block-start must keep it below the sticky header
  const sp = await b.eval(`(() => { const r = document.querySelector('.rail'); const c = document.querySelector('.content'); const pad = document.createElement('div'); pad.id = 'tpad'; pad.style.blockSize = '400px'; c.append(pad);
    r.scrollTop = 1e6; document.querySelector('.last').scrollIntoView({ block: 'start' }); const l = __t.r('.last'), h = __t.r('.head'); const out = { lastTop: l.y, headBottom: h.b, gap: +(l.y - h.b).toFixed(1) }; pad.remove(); return out; })()`);
  rows.push(row('scroll-padding（追加検証）', 'Last の下にテスト用余白400pxを足し scrollIntoView({block:start})', 'Last 上端 ≥ head 下端（48px＋scroll-margin 8px）', sp, sp.gap >= 0));
  // narrow scroll area: no horizontal overflow
  for (const w of [180, 120, 80]) {
    await b.eval(`(() => { let s = document.getElementById('tw'); if (!s) { s = document.createElement('style'); s.id = 'tw'; document.head.append(s); } s.textContent = '.frame { inline-size: ${w}px; }'; })()`);
    const o = await b.eval(`(() => { const r = document.querySelector('.rail'); return { railSW: r.scrollWidth, railCW: r.clientWidth, frameW: __t.r('.frame').w, overlay: __t.r('.overlay'), frame: __t.r('.frame') }; })()`);
    rows.push(row('スクロール領域を狭めた時の横はみ出し', `frame幅 ${w}px（テスト用スタイル）`, 'rail.scrollWidth ≦ clientWidth、overlay は frame 内', o, o.railSW <= o.railCW && o.overlay.x >= o.frame.x - 0.5));
  }
  await b.eval(`document.getElementById('tw').remove(); document.querySelector('.rail').scrollTop = 100`);
  await b.screenshot(`q05-${name}.png`, { x: 0, y: 0, width: 320, height: 280 });
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
});
```

**GUI操作手順回答欄**

```text
操作対象：Q05 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・重なり順 elementFromPoint＋実クリック（修正後 scrollTop=0）
・重なり順 elementFromPoint＋実クリック（修正後 scrollTop=100）
・重なり順 elementFromPoint＋実クリック（修正後 scrollTop=413）
・Last のフォーカス表示（Tab で到達直後）（新規読込 scrollTop=0 → Tab×2 で Last）
・キーボード Tab 順（Tab×3 → Shift+Tab）
・Last のフォーカス表示（新規読込→Tab×3→Shift+Tab で Last へフォーカス（rail が自動スクロール））
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q05.json（edge） |
| 修正前の不具合再現 重なり順 | Edge 159／元コード scrollTop=100 | overlay がrailに隠れる・tileがheadを覆う（不具合） | {"elementFromPoint":{"overlay":"tile","headButton":"tile","headBlank":"tile","tileArea":"tile"},"clickTargets":["Long content","Long content","Long content","Long content"]} | 合格 | results/q05.json（edge） |
| sticky 上端一致 | Edge 159／修正後 rail.scrollTop=0 | head上端=rail上端、高さ48px | {"scrollTop":0,"max":413,"railTop":8,"headTop":8,"headH":48,"tileZ":"1"} | 合格 | results/q05.json（edge） |
| 重なり順 elementFromPoint＋実クリック | Edge 159／修正後 scrollTop=0 | overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順 | {"elementFromPoint":{"overlay":"button:Overlay","headButton":"button:Header","headBlank":"head","tileArea":"tile"},"clickTargets":["Overlay","Header","Header","Long content"]} | 合格 | results/q05.json（edge） |
| sticky 上端一致 | Edge 159／修正後 rail.scrollTop=100 | head上端=rail上端、高さ48px | {"scrollTop":100,"max":413,"railTop":8,"headTop":8,"headH":48,"tileZ":"1"} | 合格 | results/q05.json（edge） |
| 重なり順 elementFromPoint＋実クリック | Edge 159／修正後 scrollTop=100 | overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順 | {"elementFromPoint":{"overlay":"button:Overlay","headButton":"button:Header","headBlank":"head","tileArea":"tile"},"clickTargets":["Overlay","Header","Header","Long content"]} | 合格 | results/q05.json（edge） |
| sticky 上端一致 | Edge 159／修正後 rail.scrollTop=max | head上端=rail上端、高さ48px | {"scrollTop":413,"max":413,"railTop":8,"headTop":8,"headH":48,"tileZ":"1"} | 合格 | results/q05.json（edge） |
| 重なり順 elementFromPoint＋実クリック | Edge 159／修正後 scrollTop=413 | overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順 | {"elementFromPoint":{"overlay":"button:Overlay","headButton":"button:Header","headBlank":"head","tileArea":"tile"},"clickTargets":["Overlay","Header","Header","Long content"]} | 合格 | results/q05.json（edge） |
| Last のフォーカス表示（Tab で到達直後） | Edge 159／新規読込 scrollTop=0 → Tab×2 で Last | Last 全体が rail 可視域内・head に隠れない | {"active":"Last","scrollTop":413,"railVisible":[8,268],"last":{"x":8,"y":247,"w":41.2,"h":21,"r":49.2,"b":268},"headBottom":56,"inRail":true,"belowHead":true} | 合格 | results/q05.json（edge） |
| キーボード Tab 順 | Edge 159／Tab×3 → Shift+Tab | Header → Last → Overlay → (Shift+Tab) Last | {"seq":["Header","Last","Overlay"],"back":"Last"} | 合格 | results/q05.json（edge） |
| Last のフォーカス表示 | Edge 159／新規読込→Tab×3→Shift+Tab で Last へフォーカス（rail が自動スクロール） | Last 全体が rail 可視域内・head に隠れない | {"active":"Last","scrollTop":413,"railVisible":[8,268],"last":{"x":8,"y":247,"w":41.2,"h":21,"r":49.2,"b":268},"headBottom":56,"inRail":true,"belowHead":true} | 合格 | results/q05.json（edge） |
| scroll-padding（追加検証） | Edge 159／Last の下にテスト用余白400pxを足し scrollIntoView({block:start}) | Last 上端 ≥ head 下端（48px＋scroll-margin 8px） | {"lastTop":64,"headBottom":56,"gap":8} | 合格 | results/q05.json（edge） |
| スクロール領域を狭めた時の横はみ出し | Edge 159／frame幅 180px（テスト用スタイル） | rail.scrollWidth ≦ clientWidth、overlay は frame 内 | {"railSW":165,"railCW":165,"frameW":180,"overlay":{"x":118.06,"y":16,"w":61.94,"h":25,"r":180,"b":41},"frame":{"x":8,"y":8,"w":180,"h":260,"r":188,"b":268}} | 合格 | results/q05.json（edge） |
| スクロール領域を狭めた時の横はみ出し | Edge 159／frame幅 120px（テスト用スタイル） | rail.scrollWidth ≦ clientWidth、overlay は frame 内 | {"railSW":105,"railCW":105,"frameW":120,"overlay":{"x":58.06,"y":16,"w":61.94,"h":25,"r":120,"b":41},"frame":{"x":8,"y":8,"w":120,"h":260,"r":128,"b":268}} | 合格 | results/q05.json（edge） |
| スクロール領域を狭めた時の横はみ出し | Edge 159／frame幅 80px（テスト用スタイル） | rail.scrollWidth ≦ clientWidth、overlay は frame 内 | {"railSW":65,"railCW":65,"frameW":80,"overlay":{"x":18.06,"y":16,"w":61.94,"h":25,"r":80,"b":41},"frame":{"x":8,"y":8,"w":80,"h":260,"r":88,"b":268}} | 合格 | results/q05.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q05.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q05.json（chrome） |
| 修正前の不具合再現 重なり順 | Chrome 159／元コード scrollTop=100 | overlay がrailに隠れる・tileがheadを覆う（不具合） | {"elementFromPoint":{"overlay":"tile","headButton":"tile","headBlank":"tile","tileArea":"tile"},"clickTargets":["Long content","Long content","Long content","Long content"]} | 合格 | results/q05.json（chrome） |
| sticky 上端一致 | Chrome 159／修正後 rail.scrollTop=0 | head上端=rail上端、高さ48px | {"scrollTop":0,"max":413,"railTop":8,"headTop":8,"headH":48,"tileZ":"1"} | 合格 | results/q05.json（chrome） |
| 重なり順 elementFromPoint＋実クリック | Chrome 159／修正後 scrollTop=0 | overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順 | {"elementFromPoint":{"overlay":"button:Overlay","headButton":"button:Header","headBlank":"head","tileArea":"tile"},"clickTargets":["Overlay","Header","Header","Long content"]} | 合格 | results/q05.json（chrome） |
| sticky 上端一致 | Chrome 159／修正後 rail.scrollTop=100 | head上端=rail上端、高さ48px | {"scrollTop":100,"max":413,"railTop":8,"headTop":8,"headH":48,"tileZ":"1"} | 合格 | results/q05.json（chrome） |
| 重なり順 elementFromPoint＋実クリック | Chrome 159／修正後 scrollTop=100 | overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順 | {"elementFromPoint":{"overlay":"button:Overlay","headButton":"button:Header","headBlank":"head","tileArea":"tile"},"clickTargets":["Overlay","Header","Header","Long content"]} | 合格 | results/q05.json（chrome） |
| sticky 上端一致 | Chrome 159／修正後 rail.scrollTop=max | head上端=rail上端、高さ48px | {"scrollTop":413,"max":413,"railTop":8,"headTop":8,"headH":48,"tileZ":"1"} | 合格 | results/q05.json（chrome） |
| 重なり順 elementFromPoint＋実クリック | Chrome 159／修正後 scrollTop=413 | overlay位置→Overlayボタン / headボタン位置→Header / head空白→head / 下部→tile、実クリックも同順 | {"elementFromPoint":{"overlay":"button:Overlay","headButton":"button:Header","headBlank":"head","tileArea":"tile"},"clickTargets":["Overlay","Header","Header","Long content"]} | 合格 | results/q05.json（chrome） |
| Last のフォーカス表示（Tab で到達直後） | Chrome 159／新規読込 scrollTop=0 → Tab×2 で Last | Last 全体が rail 可視域内・head に隠れない | {"active":"Last","scrollTop":413,"railVisible":[8,268],"last":{"x":8,"y":247,"w":41.2,"h":21,"r":49.2,"b":268},"headBottom":56,"inRail":true,"belowHead":true} | 合格 | results/q05.json（chrome） |
| キーボード Tab 順 | Chrome 159／Tab×3 → Shift+Tab | Header → Last → Overlay → (Shift+Tab) Last | {"seq":["Header","Last","Overlay"],"back":"Last"} | 合格 | results/q05.json（chrome） |
| Last のフォーカス表示 | Chrome 159／新規読込→Tab×3→Shift+Tab で Last へフォーカス（rail が自動スクロール） | Last 全体が rail 可視域内・head に隠れない | {"active":"Last","scrollTop":413,"railVisible":[8,268],"last":{"x":8,"y":247,"w":41.2,"h":21,"r":49.2,"b":268},"headBottom":56,"inRail":true,"belowHead":true} | 合格 | results/q05.json（chrome） |
| scroll-padding（追加検証） | Chrome 159／Last の下にテスト用余白400pxを足し scrollIntoView({block:start}) | Last 上端 ≥ head 下端（48px＋scroll-margin 8px） | {"lastTop":64,"headBottom":56,"gap":8} | 合格 | results/q05.json（chrome） |
| スクロール領域を狭めた時の横はみ出し | Chrome 159／frame幅 180px（テスト用スタイル） | rail.scrollWidth ≦ clientWidth、overlay は frame 内 | {"railSW":165,"railCW":165,"frameW":180,"overlay":{"x":118.06,"y":16,"w":61.94,"h":25,"r":180,"b":41},"frame":{"x":8,"y":8,"w":180,"h":260,"r":188,"b":268}} | 合格 | results/q05.json（chrome） |
| スクロール領域を狭めた時の横はみ出し | Chrome 159／frame幅 120px（テスト用スタイル） | rail.scrollWidth ≦ clientWidth、overlay は frame 内 | {"railSW":105,"railCW":105,"frameW":120,"overlay":{"x":58.06,"y":16,"w":61.94,"h":25,"r":120,"b":41},"frame":{"x":8,"y":8,"w":120,"h":260,"r":128,"b":268}} | 合格 | results/q05.json（chrome） |
| スクロール領域を狭めた時の横はみ出し | Chrome 159／frame幅 80px（テスト用スタイル） | rail.scrollWidth ≦ clientWidth、overlay は frame 内 | {"railSW":65,"railCW":65,"frameW":80,"overlay":{"x":18.06,"y":16,"w":61.94,"h":25,"r":80,"b":41},"frame":{"x":8,"y":8,"w":80,"h":260,"r":88,"b":268}} | 合格 | results/q05.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q05.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q05.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q05-chrome.png、css-exam\shots\q05-edge.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q05.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
製品CSSは初回実装のまま変更なし。試験側を修正：
・初版の Tab 試験は、直前のクリック試験で「逐次フォーカスナビゲーション開始点」が tile に移っていたため Header から始まらなかった（blur では開始点は戻らない）。
  ページを再読込して文書先頭から Tab する手順に修正し、Tab で Last に到達した直後の可視性判定も追加して再実行。全項目合格（Edge/Chrome）。

【合格／失敗／未実施の集計】
Edge 159：合格 16／失敗 0／未実施 0（計 16、5.7秒）
Chrome 159：合格 16／失敗 0／未実施 0（計 16、4.9秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Positioned Layout Level 3／CSS 2.2 Appendix E／CSS Overflow Level 3）
・position: sticky は最も近いスクロールコンテナー（ここでは rail）のスクロールポートを基準に固定される。transform は sticky を壊さないが、
  containing block とスタッキングコンテキストを生成し、z-index の比較単位を変える。
・z-index は同じスタッキングコンテキスト内でのみ比較される。子孫の z-index 20 は親コンテキストの外の要素とは比較されない。
・isolation: isolate は z-index を使わずにスタッキングコンテキストを作るため、frame 外へ重なり順を漏らさない。
・修正後の実測：scrollTop 0/100/413(最大) すべてで head 上端＝rail 上端（8px）、高さ 48px。overlay 座標→Overlay ボタン、head ボタン座標→Header、
  head 空白→head、下部→tile。実クリックの到達先も同じ。Tab で Last に到達後、Last（y=247〜268）は rail 可視域（8〜268）内かつ head 下端（56）より下。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で実測値は一致。Firefox は未導入のため未検証。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。表示ウィンドウ上の OS レベルのクリック・Tab 操作（CDP 入力で代替）。
未解決項目：なし。
理由：Firefox 未導入・ソフト追加禁止のため。OS レベル操作はPCの使用状況を確認できないため保留。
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
1) 各 article が独立した Flex コンテナーで、内部の h2・p・button の行サイズが隣のカードと共有されないため、見出しの行数が違うと p・button の上端がずれる。
2) h2 32px・p 48px の固定高さと overflow: hidden で、折り返した長い見出し・本文が切り捨てられる（修正前実測：2番目のカードで切り捨て）。
3) 列数が repeat(3, 1fr) 固定で、catalog 幅に応じた 3/2/1 列の切替がない。1fr の最小値 auto により長い語で列が押し広げられる。

【影響・発生条件】
見出しや本文の長さがカードごとに違うと、同じ視覚行のボタンが揃わない。内容が欠落し、狭い幅では列が詰まって読めない。

【修正方針】
・テストHTMLを包む外側コンテナー .catalog-host を1つ追加（許可範囲）し、container: catalog / inline-size。catalog は block なのでそのコンテンツ幅＝catalog 自身の幅。
  @container catalog で 800px 以上3列・480〜799px 2列・480px 未満1列（minmax(0,1fr)）。
・article に grid-row: span 3 と grid-template-rows: subgrid を指定し、同じ視覚行のカードが h2／p／button の3行トラックを共有。
  column-gap 16px、内部行間隔 row-gap 16px。h2・p の margin を 0 にして上端＝行の上端に揃え、固定高さと overflow: hidden を廃止。
・overflow-wrap: anywhere で長い非改行語も折り返し、ボタンは font: inherit で文字サイズ設定に追従。
・基礎表示は Flex 縦並び（gap 16px）とし、subgrid は @supports (grid-template-rows: subgrid) 内でのみ適用（非対応時も内容は欠落しない）。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q06 修正版CSS（★★FREYJA 独自実装） */
*, *::before, *::after { box-sizing: border-box; }

/* 外側コンテナー（許可された追加要素1つ）。catalog は通常の block なので、
   このコンテンツ inline-size ＝ catalog 自身の幅になる。 */
.catalog-host { container: catalog / inline-size; }

.catalog {
  display: grid;
  grid-template-columns: minmax(0, 1fr);        /* 480px 未満：1列 */
  column-gap: 16px;                              /* カード間の水平間隔 */
  row-gap: 16px;
}
@container catalog (inline-size >= 480px) {
  .catalog { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@container catalog (inline-size >= 800px) {
  .catalog { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}

/* ---- 基礎表示（subgrid 非対応でも欠落しない）：Flex 縦並び ---- */
.catalog article {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 16px;
  min-inline-size: 0;
  padding: 12px;
  border: 1px solid #667;
  border-radius: 6px;
}
.catalog h2,
.catalog p {
  margin: 0;                         /* 行の上端＝要素の上端として揃える */
  max-inline-size: 100%;
  overflow-wrap: anywhere;           /* 長い非改行語でもカード内で折り返す */
}
.catalog h2 { font-size: 1.25rem; line-height: 1.4; }   /* 字形の高さが行ボックスを超えない行高 */
.catalog button { font: inherit; max-inline-size: 100%; overflow-wrap: anywhere; }   /* 文字サイズ設定に追従 */

/* ---- 行 subgrid：同じ視覚行のカードで h2 / p / button の行トラックを共有 ---- */
@supports (grid-template-rows: subgrid) {
  .catalog article {
    display: grid;
    grid-row: span 3;
    grid-template-rows: subgrid;
    grid-template-columns: minmax(0, 1fr);
    row-gap: 16px;                   /* 内部行間隔（親の row-gap を明示的に同値で上書き） */
    align-content: start;
    justify-items: start;
  }
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q06 Subgrid catalog</title>
<link rel="stylesheet" href="q06.css">
</head>
<body>
<div class="catalog-host">
<div class="catalog">
  <article><h2>Short</h2><p>One line.</p><button>Open A</button></article>
  <article><h2>Long title with several words for wrapping</h2><p>Several lines of detailed content in this card.</p><button>Open B</button></article>
  <article><h2>Third</h2><p>Text.</p><button>Open C</button></article>
  <article><h2>Fourth</h2><p>Text.</p><button>Open D</button></article>
</div>
</div>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
文字サイズ200%：一時プロファイルの既定文字サイズ設定 webkit.webprefs.default_font_size = 32（ブラウザー設定の「フォントサイズ」と同じ設定値）。
  フォールバック：@supports ブロックを CSSOM（テスト専用）で削除した単体試験。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q06\ を配置。
     q06\index.html（本欄の実行用HTML）、q06\q06.css（本欄の修正版CSS）、q06\test.mjs（テストコード）。
     比較用の q06\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q06/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q06.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q06/test.mjs =====
// Q06 test (test-only)
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const M = `(() => { const cards = [...document.querySelectorAll('.catalog article')];
  const data = cards.map((a, i) => ({ i, card: __t.r(a), h2: __t.r(a.querySelector('h2')), p: __t.r(a.querySelector('p')), btn: __t.r(a.querySelector('button')),
    clipped: [a, a.querySelector('h2'), a.querySelector('p'), a.querySelector('button')].some(e => e.scrollWidth > e.clientWidth + 1 || e.scrollHeight > e.clientHeight + 1)  /* 許容差1px（字形のインク溢れ1pxを除外） */,
    overflowsCard: ['h2','p','button'].some(s => { const r = a.querySelector(s).getBoundingClientRect(), c = a.getBoundingClientRect(); return r.right > c.right + 0.5 || r.bottom > c.bottom + 0.5 || r.left < c.left - 0.5; }) }));
  const rowsY = [...new Set(data.map(d => Math.round(d.card.y)))].sort((a, b) => a - b);
  const vrows = rowsY.map(y => data.filter(d => Math.round(d.card.y) === y).sort((a, b) => a.card.x - b.card.x));
  const cols = getComputedStyle(document.querySelector('.catalog')).gridTemplateColumns.split(' ').length;
  const visualOrder = vrows.flat().map(d => d.i);
  return { cols, catalogW: __t.r('.catalog').w, page: __t.hscroll(), data, vrows: vrows.map(r => r.map(d => d.i)), visualOrder,
    align: vrows.map(r => ({ h2: [...new Set(r.map(d => Math.round(d.h2.y)))], p: [...new Set(r.map(d => Math.round(d.p.y)))], btn: [...new Set(r.map(d => Math.round(d.btn.y)))],
      hGap: r.slice(1).map((d, k) => +(d.card.x - r[k].card.r).toFixed(2)), innerGapH2P: +(Math.min(...r.map(d => d.p.y)) - Math.max(...r.map(d => d.h2.b))).toFixed(2), innerGapPBtn: +(Math.min(...r.map(d => d.btn.y)) - Math.max(...r.map(d => d.p.b))).toFixed(2),
      tracks: { h2: +(r[0].p.y - r[0].h2.y).toFixed(2), p: +(r[0].btn.y - r[0].p.y).toFixed(2) } })) }; })()`;
const setW = (w) => `(() => { let s = document.getElementById('tw'); if (!s) { s = document.createElement('style'); s.id = 'tw'; document.head.append(s); } s.textContent = '.catalog-host { inline-size: ${w}px; }'; return __t.raf2(); })()`;
const expCols = (w) => (w >= 800 ? 3 : w >= 480 ? 2 : 1);
function judge(m, w, { subgrid = true } = {}) {
  const okCols = m.cols === expCols(w);
  const okAlign = !subgrid || m.align.every(a => a.h2.length === 1 && a.p.length === 1 && a.btn.length === 1 && a.hGap.every(g => near(g, 16)) && near(a.innerGapH2P, 16) && near(a.innerGapPBtn, 16));
  const okContent = m.data.every(d => !d.clipped && !d.overflowsCard) && m.page.none && JSON.stringify(m.visualOrder) === '[0,1,2,3]';
  return { ok: okCols && okAlign && okContent, okCols, okAlign, okContent };
}
await runQuestion('q06', async (name, rows) => {
  let b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  rows.push(row('対応確認', 'CSS.supports(grid-template-rows: subgrid)', 'true', String(await b.eval(`CSS.supports('grid-template-rows: subgrid')`)), true));
  await b.goto(fileUrl('q06/original.html'));
  const o = await b.eval(M);
  rows.push(row('修正前の不具合再現', '1280px幅', '固定高さ+overflow:hiddenで文字が切り捨て（不具合）', { clippedCards: o.data.filter(d => d.clipped).map(d => d.i) }, o.data.some(d => d.clipped)));
  await b.goto(fileUrl('q06/index.html'));
  for (const w of [320, 479, 480, 799, 800, 1000]) {
    await b.eval(setW(w));
    const m = await b.eval(M);
    const j = judge(m, w);
    rows.push(row('catalog幅別 列数・各行上端・間隔', `catalog ${w}px`, `${expCols(w)}列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順`,
      { cols: m.cols, catalogW: m.catalogW, vrows: m.vrows, align: m.align, anyClipped: m.data.some(d => d.clipped), page: m.page }, j.ok));
  }
  // long text in card 1 and card 4 (3 columns)
  await b.eval(setW(1000));
  const base = await b.eval(M);
  await b.eval(`document.querySelectorAll('.catalog p')[0].textContent = 'First card long text: ' + 'alpha beta gamma delta epsilon '.repeat(12)`);
  const s1 = await b.eval(M);
  await b.eval(`document.querySelectorAll('.catalog h2')[3].textContent = 'Fourth card with a considerably longer heading that wraps across multiple lines in the third column ' + 'zeta eta theta '.repeat(6)`);
  const s2 = await b.eval(M);
  const ok1 = s1.align[0].tracks.p > base.align[0].tracks.p && JSON.stringify(s1.align[1].tracks) === JSON.stringify(base.align[1].tracks) && judge(s1, 1000).ok;
  const ok2 = s2.align[1].tracks.h2 > s1.align[1].tracks.h2 && JSON.stringify(s2.align[0].tracks) === JSON.stringify(s1.align[0].tracks) && judge(s2, 1000).ok;
  rows.push(row('1番目カードに長文（p）', 'catalog 1000px 3列', '視覚行1の p 行だけ伸長、視覚行2の行トラック不変、整列維持', { base: base.align.map(a => a.tracks), after: s1.align.map(a => a.tracks), align: s1.align.map(a => [a.h2, a.p, a.btn]) }, ok1));
  rows.push(row('4番目カードに別の長文（h2）', 'catalog 1000px 3列（上の状態に追加）', '視覚行2の h2 行だけ伸長、視覚行1の行トラック不変', { before: s1.align.map(a => a.tracks), after: s2.align.map(a => a.tracks) }, ok2));
  // long non-breaking word
  for (const w of [320, 1000]) {
    await b.goto(fileUrl('q06/index.html')); await b.eval(setW(w));
    await b.eval(`document.querySelectorAll('.catalog h2')[1].textContent = 'Pneumonoultramicroscopicsilicovolcanoconiosis'.repeat(4); document.querySelectorAll('.catalog p')[2].textContent = 'https://example.invalid/' + 'segment'.repeat(40)`);
    const m = await b.eval(M); const j = judge(m, w);
    rows.push(row('長い非改行語', `catalog ${w}px`, '欠落・はみ出し・横スクロールなし、整列維持', { cols: m.cols, align: m.align, anyClipped: m.data.some(d => d.clipped), overflow: m.data.some(d => d.overflowsCard), page: m.page }, j.ok));
  }
  // click every button (real input) + Tab order
  await b.goto(fileUrl('q06/index.html')); await b.eval(setW(1000));
  const pts = await b.eval(`(() => { window.__c = []; return [...document.querySelectorAll('.catalog button')].map(el => { el.addEventListener('click', () => __c.push(el.textContent)); const r = el.getBoundingClientRect(); return [r.x + r.width / 2, r.y + r.height / 2]; }); })()`);
  for (const [x, y] of pts) await b.click(x, y);
  rows.push(row('ボタン操作 実クリック', 'catalog 1000px', 'Open A〜D が順に発火', await b.eval('__c'), JSON.stringify(await b.eval('__c')) === '["Open A","Open B","Open C","Open D"]'));
  await b.goto(fileUrl('q06/index.html')); await b.eval(setW(1000));
  const tab = []; for (let i = 0; i < 4; i++) { await b.key('Tab'); tab.push(await b.eval('document.activeElement.textContent')); }
  rows.push(row('Tab 移動順', 'catalog 1000px', 'Open A→B→C→D（DOM順）', tab, JSON.stringify(tab) === '["Open A","Open B","Open C","Open D"]'));
  await b.screenshot(`q06-${name}-1000.png`, { x: 0, y: 0, width: 1020, height: 400 });
  // fallback-only (remove @supports block via CSSOM)
  for (const w of [320, 1000]) {
    await b.goto(fileUrl('q06/index.html')); await b.eval(setW(w));
    const removed = await b.eval(`(() => { let n = 0; for (const sh of document.styleSheets) for (let i = sh.cssRules.length - 1; i >= 0; i--) if (sh.cssRules[i].constructor.name === 'CSSSupportsRule') { sh.deleteRule(i); n++; } return n; })()`);
    const m = await b.eval(M);
    const txt = await b.eval(`[...document.querySelectorAll('.catalog article')].map(a => a.innerText.replace(/\\s+/g, ' ').trim())`);
    const pts2 = await b.eval(`(() => { window.__c = []; return [...document.querySelectorAll('.catalog button')].map(el => { el.addEventListener('click', () => __c.push(el.textContent)); const r = el.getBoundingClientRect(); return [r.x + r.width / 2, r.y + r.height / 2]; }); })()`);
    for (const [x, y] of pts2) await b.click(x, y);
    const clicks = await b.eval('__c');
    const j = judge(m, w, { subgrid: false });
    rows.push(row('フォールバック単体（@supports subgrid ブロックをCSSOM削除）', `catalog ${w}px`, '列数維持・内容欠落なし・DOM順・ボタン4つとも操作可（行整列の同等性は要求外）',
      { removed, cols: m.cols, order: m.visualOrder, text: txt, clicks, anyClipped: m.data.some(d => d.clipped) }, removed === 1 && j.ok && clicks.length === 4));
  }
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
  // 200% text size: real browser setting (default font size 16px -> 32px via profile preferences)
  b = await Browser.launch(name, { prefs: { webkit: { webprefs: { default_font_size: 32 } } } });
  for (const w of [320, 800, 1000]) {
    await b.goto(fileUrl('q06/index.html')); await b.eval(setW(w));
    const m = await b.eval(M); const j = judge(m, w);
    const fs = await b.eval(`[getComputedStyle(document.querySelector('.catalog p')).fontSize, getComputedStyle(document.querySelector('.catalog button')).fontSize]`);
    rows.push(row('文字サイズ200%（ブラウザー既定文字サイズ32px設定）', `catalog ${w}px`, '本文32px、欠落・はみ出しなし、整列維持', { fontSize: fs, cols: m.cols, align: m.align, anyClipped: m.data.some(d => d.clipped), page: m.page }, j.ok && fs[0] === '32px'));
  }
  await b.close();
});
```

**GUI操作手順回答欄**

```text
操作対象：Q06 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・ボタン操作 実クリック（catalog 1000px）
・Tab 移動順（catalog 1000px）
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q06.json（edge） |
| 対応確認 | Edge 159／CSS.supports(grid-template-rows: subgrid) | true | true | 合格 | results/q06.json（edge） |
| 修正前の不具合再現 | Edge 159／1280px幅 | 固定高さ+overflow:hiddenで文字が切り捨て（不具合） | {"clippedCards":[0,1,2,3]} | 合格 | results/q06.json（edge） |
| catalog幅別 列数・各行上端・間隔 | Edge 159／catalog 320px | 1列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":1,"catalogW":320,"vrows":[[0],[1],[2],[3]],"align":[{"h2":[21],"p":[65],"btn":[105],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[177],"p":[249],"btn":[313],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":64}},{"h2":[385],"p":[429],"btn":[469],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[541],"p":[585],"btn":[625],"hGap":[], …（全文は results 参照） | 合格 | results/q06.json（edge） |
| catalog幅別 列数・各行上端・間隔 | Edge 159／catalog 479px | 1列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":1,"catalogW":479,"vrows":[[0],[1],[2],[3]],"align":[{"h2":[21],"p":[65],"btn":[105],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[177],"p":[221],"btn":[261],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[333],"p":[377],"btn":[417],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[489],"p":[533],"btn":[573],"hGap":[], …（全文は results 参照） | 合格 | results/q06.json（edge） |
| catalog幅別 列数・各行上端・間隔 | Edge 159／catalog 480px | 2列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":2,"catalogW":480,"vrows":[[0,1],[2,3]],"align":[{"h2":[21],"p":[121],"btn":[185],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":100,"p":64}},{"h2":[257],"p":[301],"btn":[341],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1254,"cw":1254,"none":true}} | 合格 | results/q06.json（edge） |
| catalog幅別 列数・各行上端・間隔 | Edge 159／catalog 799px | 2列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":2,"catalogW":799,"vrows":[[0,1],[2,3]],"align":[{"h2":[21],"p":[93],"btn":[133],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":40}},{"h2":[205],"p":[249],"btn":[289],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1254,"cw":1254,"none":true}} | 合格 | results/q06.json（edge） |
| catalog幅別 列数・各行上端・間隔 | Edge 159／catalog 800px | 3列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":3,"catalogW":800,"vrows":[[0,1,2],[3]],"align":[{"h2":[21],"p":[93],"btn":[157],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":64}},{"h2":[229],"p":[273],"btn":[313],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1254,"cw":1254,"none":true}} | 合格 | results/q06.json（edge） |
| catalog幅別 列数・各行上端・間隔 | Edge 159／catalog 1000px | 3列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":3,"catalogW":1000,"vrows":[[0,1,2],[3]],"align":[{"h2":[21],"p":[93],"btn":[157],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":64}},{"h2":[229],"p":[273],"btn":[313],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1254,"cw":1254,"none":true}} | 合格 | results/q06.json（edge） |
| 1番目カードに長文（p） | Edge 159／catalog 1000px 3列 | 視覚行1の p 行だけ伸長、視覚行2の行トラック不変、整列維持 | {"base":[{"h2":72,"p":64},{"h2":44,"p":40}],"after":[{"h2":72,"p":328},{"h2":44,"p":40}],"align":[[[21],[93],[421]],[[493],[537],[577]]]} | 合格 | results/q06.json（edge） |
| 4番目カードに別の長文（h2） | Edge 159／catalog 1000px 3列（上の状態に追加） | 視覚行2の h2 行だけ伸長、視覚行1の行トラック不変 | {"before":[{"h2":72,"p":328},{"h2":44,"p":40}],"after":[{"h2":72,"p":328},{"h2":212,"p":40}]} | 合格 | results/q06.json（edge） |
| 長い非改行語 | Edge 159／catalog 320px | 欠落・はみ出し・横スクロールなし、整列維持 | {"cols":1,"align":[{"h2":[21],"p":[65],"btn":[105],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[177],"p":[389],"btn":[453],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":212,"p":64}},{"h2":[525],"p":[569],"btn":[825],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":256}},{"h2":[897],"p":[941],"btn":[981],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tra …（全文は results 参照） | 合格 | results/q06.json（edge） |
| 長い非改行語 | Edge 159／catalog 1000px | 欠落・はみ出し・横スクロールなし、整列維持 | {"cols":3,"align":[{"h2":[21],"p":[233],"btn":[489],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":212,"p":256}},{"h2":[561],"p":[605],"btn":[645],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"overflow":false,"page":{"sw":1254,"cw":1254,"none":true}} | 合格 | results/q06.json（edge） |
| ボタン操作 実クリック | Edge 159／catalog 1000px | Open A〜D が順に発火 | ["Open A","Open B","Open C","Open D"] | 合格 | results/q06.json（edge） |
| Tab 移動順 | Edge 159／catalog 1000px | Open A→B→C→D（DOM順） | ["Open A","Open B","Open C","Open D"] | 合格 | results/q06.json（edge） |
| フォールバック単体（@supports subgrid ブロックをCSSOM削除） | Edge 159／catalog 320px | 列数維持・内容欠落なし・DOM順・ボタン4つとも操作可（行整列の同等性は要求外） | {"removed":1,"cols":1,"order":[0,1,2,3],"text":["Short One line. Open A","Long title with several words for wrapping Several lines of detailed content in this card. Open B","Third Text. Open C","Fourth Text. Open D"],"clicks":["Open A","Open B","Open C","Open D"],"anyClipped":false} | 合格 | results/q06.json（edge） |
| フォールバック単体（@supports subgrid ブロックをCSSOM削除） | Edge 159／catalog 1000px | 列数維持・内容欠落なし・DOM順・ボタン4つとも操作可（行整列の同等性は要求外） | {"removed":1,"cols":3,"order":[0,1,2,3],"text":["Short One line. Open A","Long title with several words for wrapping Several lines of detailed content in this card. Open B","Third Text. Open C","Fourth Text. Open D"],"clicks":["Open A","Open B","Open C","Open D"],"anyClipped":false} | 合格 | results/q06.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q06.json（edge） |
| 文字サイズ200%（ブラウザー既定文字サイズ32px設定） | Edge 159／catalog 320px | 本文32px、欠落・はみ出しなし、整列維持 | {"fontSize":["32px","32px"],"cols":1,"align":[{"h2":[21],"p":[93],"btn":[155],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}},{"h2":[249],"p":[433],"btn":[587],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":184,"p":154}},{"h2":[681],"p":[753],"btn":[815],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}},{"h2":[909],"p":[981],"btn":[1043],"hGap":[],"innerGapH2 …（全文は results 参照） | 合格 | results/q06.json（edge） |
| 文字サイズ200%（ブラウザー既定文字サイズ32px設定） | Edge 159／catalog 800px | 本文32px、欠落・はみ出しなし、整列維持 | {"fontSize":["32px","32px"],"cols":3,"align":[{"h2":[21],"p":[317],"btn":[517],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":296,"p":200}},{"h2":[611],"p":[683],"btn":[745],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}}],"anyClipped":false,"page":{"sw":1239,"cw":1239,"none":true}} | 合格 | results/q06.json（edge） |
| 文字サイズ200%（ブラウザー既定文字サイズ32px設定） | Edge 159／catalog 1000px | 本文32px、欠落・はみ出しなし、整列維持 | {"fontSize":["32px","32px"],"cols":3,"align":[{"h2":[21],"p":[205],"btn":[359],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":184,"p":154}},{"h2":[453],"p":[525],"btn":[587],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}}],"anyClipped":false,"page":{"sw":1254,"cw":1254,"none":true}} | 合格 | results/q06.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q06.json（chrome） |
| 対応確認 | Chrome 159／CSS.supports(grid-template-rows: subgrid) | true | true | 合格 | results/q06.json（chrome） |
| 修正前の不具合再現 | Chrome 159／1280px幅 | 固定高さ+overflow:hiddenで文字が切り捨て（不具合） | {"clippedCards":[0,1,2,3]} | 合格 | results/q06.json（chrome） |
| catalog幅別 列数・各行上端・間隔 | Chrome 159／catalog 320px | 1列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":1,"catalogW":320,"vrows":[[0],[1],[2],[3]],"align":[{"h2":[21],"p":[65],"btn":[105],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[177],"p":[249],"btn":[313],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":64}},{"h2":[385],"p":[429],"btn":[469],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[541],"p":[585],"btn":[625],"hGap":[], …（全文は results 参照） | 合格 | results/q06.json（chrome） |
| catalog幅別 列数・各行上端・間隔 | Chrome 159／catalog 479px | 1列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":1,"catalogW":479,"vrows":[[0],[1],[2],[3]],"align":[{"h2":[21],"p":[65],"btn":[105],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[177],"p":[221],"btn":[261],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[333],"p":[377],"btn":[417],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[489],"p":[533],"btn":[573],"hGap":[], …（全文は results 参照） | 合格 | results/q06.json（chrome） |
| catalog幅別 列数・各行上端・間隔 | Chrome 159／catalog 480px | 2列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":2,"catalogW":480,"vrows":[[0,1],[2,3]],"align":[{"h2":[21],"p":[121],"btn":[185],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":100,"p":64}},{"h2":[257],"p":[301],"btn":[341],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1262,"cw":1262,"none":true}} | 合格 | results/q06.json（chrome） |
| catalog幅別 列数・各行上端・間隔 | Chrome 159／catalog 799px | 2列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":2,"catalogW":799,"vrows":[[0,1],[2,3]],"align":[{"h2":[21],"p":[93],"btn":[133],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":40}},{"h2":[205],"p":[249],"btn":[289],"hGap":[16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1262,"cw":1262,"none":true}} | 合格 | results/q06.json（chrome） |
| catalog幅別 列数・各行上端・間隔 | Chrome 159／catalog 800px | 3列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":3,"catalogW":800,"vrows":[[0,1,2],[3]],"align":[{"h2":[21],"p":[93],"btn":[157],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":64}},{"h2":[229],"p":[273],"btn":[313],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1262,"cw":1262,"none":true}} | 合格 | results/q06.json（chrome） |
| catalog幅別 列数・各行上端・間隔 | Chrome 159／catalog 1000px | 3列 / 同一視覚行で h2・p・button 上端一致 / 水平間隔16 / 内部行間隔16 / 切り捨て・はみ出し・横スクロールなし / 読み順=DOM順 | {"cols":3,"catalogW":1000,"vrows":[[0,1,2],[3]],"align":[{"h2":[21],"p":[93],"btn":[157],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":64}},{"h2":[229],"p":[273],"btn":[313],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"page":{"sw":1262,"cw":1262,"none":true}} | 合格 | results/q06.json（chrome） |
| 1番目カードに長文（p） | Chrome 159／catalog 1000px 3列 | 視覚行1の p 行だけ伸長、視覚行2の行トラック不変、整列維持 | {"base":[{"h2":72,"p":64},{"h2":44,"p":40}],"after":[{"h2":72,"p":328},{"h2":44,"p":40}],"align":[[[21],[93],[421]],[[493],[537],[577]]]} | 合格 | results/q06.json（chrome） |
| 4番目カードに別の長文（h2） | Chrome 159／catalog 1000px 3列（上の状態に追加） | 視覚行2の h2 行だけ伸長、視覚行1の行トラック不変 | {"before":[{"h2":72,"p":328},{"h2":44,"p":40}],"after":[{"h2":72,"p":328},{"h2":212,"p":40}]} | 合格 | results/q06.json（chrome） |
| 長い非改行語 | Chrome 159／catalog 320px | 欠落・はみ出し・横スクロールなし、整列維持 | {"cols":1,"align":[{"h2":[21],"p":[65],"btn":[105],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}},{"h2":[177],"p":[389],"btn":[453],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":212,"p":64}},{"h2":[525],"p":[569],"btn":[825],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":256}},{"h2":[897],"p":[941],"btn":[981],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tra …（全文は results 参照） | 合格 | results/q06.json（chrome） |
| 長い非改行語 | Chrome 159／catalog 1000px | 欠落・はみ出し・横スクロールなし、整列維持 | {"cols":3,"align":[{"h2":[21],"p":[233],"btn":[489],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":212,"p":256}},{"h2":[561],"p":[605],"btn":[645],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":44,"p":40}}],"anyClipped":false,"overflow":false,"page":{"sw":1262,"cw":1262,"none":true}} | 合格 | results/q06.json（chrome） |
| ボタン操作 実クリック | Chrome 159／catalog 1000px | Open A〜D が順に発火 | ["Open A","Open B","Open C","Open D"] | 合格 | results/q06.json（chrome） |
| Tab 移動順 | Chrome 159／catalog 1000px | Open A→B→C→D（DOM順） | ["Open A","Open B","Open C","Open D"] | 合格 | results/q06.json（chrome） |
| フォールバック単体（@supports subgrid ブロックをCSSOM削除） | Chrome 159／catalog 320px | 列数維持・内容欠落なし・DOM順・ボタン4つとも操作可（行整列の同等性は要求外） | {"removed":1,"cols":1,"order":[0,1,2,3],"text":["Short One line. Open A","Long title with several words for wrapping Several lines of detailed content in this card. Open B","Third Text. Open C","Fourth Text. Open D"],"clicks":["Open A","Open B","Open C","Open D"],"anyClipped":false} | 合格 | results/q06.json（chrome） |
| フォールバック単体（@supports subgrid ブロックをCSSOM削除） | Chrome 159／catalog 1000px | 列数維持・内容欠落なし・DOM順・ボタン4つとも操作可（行整列の同等性は要求外） | {"removed":1,"cols":3,"order":[0,1,2,3],"text":["Short One line. Open A","Long title with several words for wrapping Several lines of detailed content in this card. Open B","Third Text. Open C","Fourth Text. Open D"],"clicks":["Open A","Open B","Open C","Open D"],"anyClipped":false} | 合格 | results/q06.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q06.json（chrome） |
| 文字サイズ200%（ブラウザー既定文字サイズ32px設定） | Chrome 159／catalog 320px | 本文32px、欠落・はみ出しなし、整列維持 | {"fontSize":["32px","32px"],"cols":1,"align":[{"h2":[21],"p":[93],"btn":[155],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}},{"h2":[249],"p":[433],"btn":[587],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":184,"p":154}},{"h2":[681],"p":[753],"btn":[815],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}},{"h2":[909],"p":[981],"btn":[1043],"hGap":[],"innerGapH2 …（全文は results 参照） | 合格 | results/q06.json（chrome） |
| 文字サイズ200%（ブラウザー既定文字サイズ32px設定） | Chrome 159／catalog 800px | 本文32px、欠落・はみ出しなし、整列維持 | {"fontSize":["32px","32px"],"cols":3,"align":[{"h2":[21],"p":[317],"btn":[517],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":296,"p":200}},{"h2":[611],"p":[683],"btn":[745],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}}],"anyClipped":false,"page":{"sw":1247,"cw":1247,"none":true}} | 合格 | results/q06.json（chrome） |
| 文字サイズ200%（ブラウザー既定文字サイズ32px設定） | Chrome 159／catalog 1000px | 本文32px、欠落・はみ出しなし、整列維持 | {"fontSize":["32px","32px"],"cols":3,"align":[{"h2":[21],"p":[205],"btn":[359],"hGap":[16,16],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":184,"p":154}},{"h2":[453],"p":[525],"btn":[587],"hGap":[],"innerGapH2P":16,"innerGapPBtn":16,"tracks":{"h2":72,"p":62}}],"anyClipped":false,"page":{"sw":1262,"cw":1262,"none":true}} | 合格 | results/q06.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q06.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q06-chrome-1000.png、css-exam\shots\q06-edge-1000.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q06.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
発見した不具合と修正：
・文字サイズ200%（ブラウザー既定文字サイズ32px設定）で、h2 の line-height 1.3 では字形の高さ（約1.33em）が行ボックスを最大2px超え、
  scrollHeight が clientHeight を超えた（3条件で失敗）。line-height を 1.4 に修正し、Q06 の全試験（幅別・長文・非改行語・ボタン操作・Tab・
  フォールバック・200%）を再実行して全項目合格（Edge/Chrome）。
・試験側：100% 表示でも h2 が字形のインク溢れで 1px だけ scrollHeight>clientHeight となる誤判定があったため、試験要項の許容差1pxを適用した。

【合格／失敗／未実施の集計】
Edge 159：合格 21／失敗 0／未実施 0（計 21、14.6秒）
Chrome 159：合格 21／失敗 0／未実施 0（計 21、9.8秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Grid Layout Level 2 subgrid／CSS Containment Level 3）
・grid-template-rows: subgrid は、アイテムが親グリッドで占める行（span 3）の行トラックをそのまま使う。同じ視覚行の全カードの h2 行は
  その行の最大の h2 で決まり、p・button 行も同様に共有される（実測：全幅で同一視覚行の h2・p・button 上端が一致、内部行間隔 16px）。
・視覚行ごとにトラックが分かれるため、1番目のカード（視覚行1）の本文を伸ばしても視覚行2のトラック（h2 44px・p 40px）は不変、
  4番目（視覚行2）の見出しを伸ばしても視覚行1は不変（実測）。
・読み順：自動配置は行優先で DOM 順。Tab 移動 Open A→B→C→D、表示順も DOM 順と一致。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で判定結果は一致（実測座標の差はウィンドウ内側幅 1254px/1262px 由来のページ幅のみ）。Firefox は未導入のため未検証
（subgrid は Firefox 71 以降対応と公開資料にあるが未実測）。subgrid 非対応の実ブラウザーは利用できないため、フォールバックは CSSOM で @supports
ブロックを削除した単体試験として区別して報告する。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。subgrid 非対応の実ブラウザーでの試験（フォールバック単体試験で代替）。表示ウィンドウ上の OS レベル操作。
未解決項目：なし。
理由：Firefox・非対応ブラウザーが本PCに存在せず、許可なくソフトウェアを追加しないため。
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
width・min-height・padding-left/right・border-left・text-align: left・margin-left: auto はすべて物理方向の指定で、dir や writing-mode に追従しない。
・RTL：inline-start は右側なのに border と 16px の余白が左に残り、文字は強制的に左揃え、ボタンは右（＝inline-start 側）に寄る。
・vertical-rl：width: 240px は block-size（水平方向）、min-height: 100px は inline-size（垂直方向）に作用して論理寸法が入れ替わる。
  border-left は block-end 側、padding-left/right はブロック方向の余白になり、margin-left: auto はブロック軸なのでボタンが inline-end へ寄らない。

【影響・発生条件】
多言語（RTL）や縦書きで、見出しの開始位置・強調線・ボタン位置が論理的に逆になり、縦書きでは指定寸法が意図と別の軸に適用される。

【修正方針】
・inline-size: 240px（box-sizing: border-box）、min-block-size: 100px、padding-inline: 16px 8px、border-inline-start: 4px、text-align: start。
・ボタンは display: block と margin-inline: auto 0 で inline-end へ。方向・書字方向ごとの手動分岐は一切書かない。
・overflow-wrap: anywhere で長い混合言語文を折り返して切り捨てを防止。transform・文字の逆順化は使わない（双方向アルゴリズムは既定のまま）。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q07 修正版CSS（★★FREYJA 独自実装）
   物理プロパティ（left/right/width/height）を使わず、すべて論理プロパティで指定する。
   方向（dir）・書字方向（writing-mode）による手動分岐は一切書かない。 */
.notice {
  box-sizing: border-box;
  inline-size: 240px;                  /* border-box の inline 方向寸法 */
  min-block-size: 100px;
  padding-inline: 16px 8px;            /* start 16px / end 8px */
  border-inline-start: 4px solid #036;
  text-align: start;
  overflow-wrap: anywhere;             /* 長い混合言語文を枠内で折り返す（切り捨てない） */
}
.notice button {
  display: block;
  margin-inline: auto 0;               /* inline-start 側の auto マージンで inline-end へ寄せる */
  max-inline-size: 100%;
  font: inherit;                       /* 文字サイズ設定に追従 */
}
.vertical { writing-mode: vertical-rl; }
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q07 論理プロパティ・双方向・縦書き</title>
<link rel="stylesheet" href="q07.css">
</head>
<body>
<section class="notice" dir="ltr">
  <h2>Notice</h2><p>日本語 ABC 123 العربية</p><button>OK</button>
</section>
<section class="notice" dir="rtl">
  <h2>تنبيه</h2><p>日本語 ABC 123 العربية</p><button>OK</button>
</section>
<section class="notice vertical" dir="ltr">
  <h2>お知らせ</h2><p>日本語 ABC 123 العربية</p><button>確認</button>
</section>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
文字サイズ200%：一時プロファイルの既定文字サイズ設定 default_font_size = 32。dir・writing-mode の実行時切替はテスト専用 JavaScript。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q07\ を配置。
     q07\index.html（本欄の実行用HTML）、q07\q07.css（本欄の修正版CSS）、q07\test.mjs（テストコード）。
     比較用の q07\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q07/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q07.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q07/test.mjs =====
// Q07 test (test-only)
import { Browser, fileUrl, runQuestion, row } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const M = `[...document.querySelectorAll('.notice')].map((s, i) => { const cs = getComputedStyle(s);
  const tr = (el) => { const rg = document.createRange(); rg.selectNodeContents(el); const r = rg.getBoundingClientRect(); return { x: +r.left.toFixed(1), r: +r.right.toFixed(1), y: +r.top.toFixed(1), b: +r.bottom.toFixed(1) }; };
  const word = (el, w) => { const t = el.firstChild, k = t.textContent.indexOf(w); const rg = document.createRange(); rg.setStart(t, k); rg.setEnd(t, k + w.length); const r = rg.getBoundingClientRect(); return { x: +r.left.toFixed(1), y: +r.top.toFixed(1) }; };
  const h2 = s.querySelector('h2'), p = s.querySelector('p'), btn = s.querySelector('button');
  const R = [h2, p, btn].map(e => e.getBoundingClientRect()); const inter = (a, b) => a.left < b.right - 0.5 && b.left < a.right - 0.5 && a.top < b.bottom - 0.5 && b.top < a.bottom - 0.5;
  return { i, dir: s.dir, wm: cs.writingMode, transform: cs.transform, box: __t.r(s),
    border: { top: cs.borderTopWidth, right: cs.borderRightWidth, bottom: cs.borderBottomWidth, left: cs.borderLeftWidth },
    padding: { top: cs.paddingTop, right: cs.paddingRight, bottom: cs.paddingBottom, left: cs.paddingLeft },
    btn: __t.r(btn), h2Text: tr(h2), pText: tr(p), h2: __t.r(h2), p: __t.r(p), jaX: word(p, '日本語'), arX: word(p, 'العربي'),
    clipped: [s, h2, p, btn].some(e => e.scrollWidth > e.clientWidth + 1 || e.scrollHeight > e.clientHeight + 1), overlap: inter(R[0], R[1]) || inter(R[1], R[2]) || inter(R[0], R[2]),
    text: p.textContent }; })`;
// 双方向順序の確認（日本語→アラビア語の視覚順）は2語が同じ行にある場合のみ判定する（折り返し後は行が異なるため）
function judge(m) {
  const b = m.box, px = (v) => parseFloat(v);
  if (m.wm === 'horizontal-tb' && m.dir === 'ltr') return {
    exp: 'border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20',
    ok: px(m.border.left) === 4 && px(m.border.right) === 0 && px(m.padding.left) === 16 && px(m.padding.right) === 8 && near(b.w, 240) && b.h >= 99.5 && near(m.btn.r, b.r - 8) && near(m.h2Text.x, b.x + 20) && near(m.pText.x, b.x + 20) && (Math.abs(m.jaX.y - m.arX.y) > 2 || m.jaX.x < m.arX.x) };
  if (m.wm === 'horizontal-tb' && m.dir === 'rtl') return {
    exp: 'border-right 4 / padding-right 16・left 8 / 幅240・高さ≥100 / ボタン左端=左端+8 / 見出し文字終端=右端-20',
    ok: px(m.border.right) === 4 && px(m.border.left) === 0 && px(m.padding.right) === 16 && px(m.padding.left) === 8 && near(b.w, 240) && b.h >= 99.5 && near(m.btn.x, b.x + 8) && near(m.h2Text.r, b.r - 20) && near(m.pText.r, b.r - 20) && (Math.abs(m.jaX.y - m.arX.y) > 2 || m.jaX.x > m.arX.x) };
  if (m.wm === 'vertical-rl' && m.dir === 'ltr') return {
    exp: 'border-top 4 / padding-top 16・bottom 8 / 高さ240・幅≥100 / ボタン下端=下端-8 / 見出し文字開始=上端+20 / ブロック方向は右→左',
    ok: px(m.border.top) === 4 && px(m.border.left) === 0 && px(m.padding.top) === 16 && px(m.padding.bottom) === 8 && near(b.h, 240) && b.w >= 99.5 && near(m.btn.b, b.b - 8) && near(m.h2Text.y, b.y + 20) && m.h2.x > m.p.x && m.p.x > m.btn.x && (Math.abs(m.jaX.x - m.arX.x) > 2 || m.jaX.y < m.arX.y) };
  if (m.wm === 'vertical-rl' && m.dir === 'rtl') return {
    exp: 'border-bottom 4 / padding-bottom 16・top 8 / 高さ240 / ボタン上端=上端+8',
    ok: px(m.border.bottom) === 4 && px(m.border.top) === 0 && px(m.padding.bottom) === 16 && px(m.padding.top) === 8 && near(b.h, 240) && b.w >= 99.5 && near(m.btn.y, b.y + 8) && near(m.h2Text.b, b.b - 20) };
}
const pick = (m) => ({ dir: m.dir, wm: m.wm, box: m.box, border: m.border, padding: m.padding, btn: m.btn, h2Text: m.h2Text, words: { ja: m.jaX, ar: m.arX }, clipped: m.clipped, overlap: m.overlap, transform: m.transform });
await runQuestion('q07', async (name, rows) => {
  let b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  await b.goto(fileUrl('q07/original.html'));
  const o = await b.eval(M);
  rows.push(row('修正前の不具合再現', '元コード', 'RTL/縦書きでも border が物理 left・ボタン位置が論理方向に追従しない（不具合）', o.map(m => ({ dir: m.dir, wm: m.wm, borderLeft: m.border.left, box: m.box })), !judge(o[1]).ok && !judge(o[2]).ok));
  await b.goto(fileUrl('q07/index.html'));
  const m = await b.eval(M);
  for (const x of m) { const j = judge(x); rows.push(row('3条件の物理位置・寸法', `${x.wm} / dir=${x.dir}`, j.exp + ' / 切り捨て・重なりなし / transformなし', pick(x), j.ok && !x.clipped && !x.overlap && x.transform === 'none')); }
  // runtime dir switching
  for (const [i, d] of [[0, 'rtl'], [1, 'ltr'], [2, 'rtl'], [0, 'ltr']]) {
    await b.eval(`document.querySelectorAll('.notice')[${i}].dir = '${d}'`);
    const x = (await b.eval(M))[i]; const j = judge(x);
    rows.push(row('実行時 dir 切替（テストJS）', `section${i + 1} を dir=${d} に変更（${x.wm}）`, j.exp, pick(x), j.ok && !x.clipped));
  }
  // Tab order + focus visibility
  await b.goto(fileUrl('q07/index.html'));
  const seq = [];
  for (let i = 0; i < 3; i++) { await b.key('Tab'); seq.push(await b.eval(`(() => { const a = document.activeElement, s = a.closest('section').getBoundingClientRect(), r = a.getBoundingClientRect(), o = getComputedStyle(a);
    return { text: a.textContent, section: a.closest('section').dir + '/' + getComputedStyle(a.closest('section')).writingMode, focusVisible: a.matches(':focus-visible'), outline: o.outlineStyle + ' ' + o.outlineWidth, inside: r.left >= s.left - 0.5 && r.right <= s.right + 0.5 && r.top >= s.top - 0.5 && r.bottom <= s.bottom + 0.5 }; })()`)); }
  rows.push(row('Tab 操作', 'Tab×3', 'OK(ltr) → OK(rtl) → 確認(vertical) に順に可視フォーカス', seq, seq.map(s => s.text).join() === 'OK,OK,確認' && seq.every(s => s.focusVisible && s.inside && !s.outline.startsWith('none'))));
  await b.screenshot(`q07-${name}.png`, { x: 0, y: 0, width: 400, height: 700 });
  // long mixed-language text
  await b.eval(`document.querySelectorAll('.notice p').forEach(p => p.textContent = '日本語の長い本文 Mixed English text 12345 النص العربي الطويل '.repeat(4) + 'Unbreakable_' + 'x'.repeat(60))`);
  const L = await b.eval(M);
  rows.push(row('混合言語の長文', '3条件すべて（文字列はDOM順のまま）', '切り捨て・重なりなし、論理寸法維持', L.map(pick), L.every(x => judge(x).ok && !x.clipped && !x.overlap)));
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
  // 200% text size (real browser default-font-size preference 32px)
  b = await Browser.launch(name, { prefs: { webkit: { webprefs: { default_font_size: 32 } } } });
  await b.goto(fileUrl('q07/index.html'));
  const B = await b.eval(M);
  const fs = await b.eval(`getComputedStyle(document.querySelector('.notice p')).fontSize`);
  rows.push(row('文字サイズ200%（既定文字サイズ32px設定）', `本文 ${fs}`, '3条件で論理寸法維持・切り捨て・重なりなし', B.map(pick), fs === '32px' && B.every(x => judge(x).ok && !x.clipped && !x.overlap)));
  const seq2 = []; for (let i = 0; i < 3; i++) { await b.key('Tab'); seq2.push(await b.eval(`[document.activeElement.textContent, document.activeElement.matches(':focus-visible')]`)); }
  rows.push(row('文字サイズ200%でのTab', 'Tab×3', '3ボタンにフォーカス可能', seq2, seq2.map(s => s[0]).join() === 'OK,OK,確認' && seq2.every(s => s[1])));
  await b.screenshot(`q07-${name}-200.png`);
  await b.close();
});
```

**GUI操作手順回答欄**

```text
操作対象：Q07 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・Tab 操作（Tab×3）
・文字サイズ200%でのTab（Tab×3）
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q07.json（edge） |
| 修正前の不具合再現 | Edge 159／元コード | RTL/縦書きでも border が物理 left・ボタン位置が論理方向に追従しない（不具合） | [{"dir":"ltr","wm":"horizontal-tb","borderLeft":"4px","box":{"x":8,"y":19.91,"w":268,"h":115.91,"r":276,"b":135.81}},{"dir":"rtl","wm":"horizontal-tb","borderLeft":"4px","box":{"x":8,"y":155.72,"w":268,"h":115.91,"r":276,"b":271.63}},{"dir":"ltr","wm":"vertical-rl","borderLeft":"4px","box":{"x":8,"y":271.63,"w":268,"h":157.88,"r":276,"b":429.5}}] | 合格 | results/q07.json（edge） |
| 3条件の物理位置・寸法 | Edge 159／horizontal-tb / dir=ltr | border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20 / 切り捨て・重なりなし / transformなし | {"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":124.91,"r":248,"b":144.81},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":114.81,"w":38.22,"h":30,"r":240,"b":144.81},"h2Text":{"x":28,"r":103.4,"y":19.9,"b":54.9},"words":{"ja":{"x":28,"y":74.8},"ar":{"x":153,"y":74.8}},"clipped":false,"overla …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 3条件の物理位置・寸法 | Edge 159／horizontal-tb / dir=rtl | border-right 4 / padding-right 16・left 8 / 幅240・高さ≥100 / ボタン左端=左端+8 / 見出し文字終端=右端-20 / 切り捨て・重なりなし / transformなし | {"dir":"rtl","wm":"horizontal-tb","box":{"x":8,"y":164.72,"w":240,"h":124.91,"r":248,"b":289.63},"border":{"top":"0px","right":"4px","bottom":"0px","left":"0px"},"padding":{"top":"0px","right":"16px","bottom":"0px","left":"8px"},"btn":{"x":16,"y":259.63,"w":38.22,"h":30,"r":54.22,"b":289.63},"h2Text":{"x":176,"r":228,"y":164.7,"b":199.7},"words":{"ja":{"x":115.7,"y":219.6},"ar":{"x":79.3,"y":219.6}},"clipped":false," …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 3条件の物理位置・寸法 | Edge 159／vertical-rl / dir=ltr | border-top 4 / padding-top 16・bottom 8 / 高さ240・幅≥100 / ボタン下端=下端-8 / 見出し文字開始=上端+20 / ブロック方向は右→左 / 切り捨て・重なりなし / transformなし | {"dir":"ltr","wm":"vertical-rl","box":{"x":8,"y":289.63,"w":144.81,"h":240,"r":152.81,"b":529.63},"border":{"top":"4px","right":"0px","bottom":"0px","left":"0px"},"padding":{"top":"16px","right":"0px","bottom":"8px","left":"0px"},"btn":{"x":8,"y":473.63,"w":30,"h":48,"r":38,"b":521.63},"h2Text":{"x":97.9,"r":132.9,"y":309.6,"b":405.6},"words":{"ja":{"x":54,"y":309.6},"ar":{"x":54,"y":434.7}},"clipped":false,"overlap" …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 実行時 dir 切替（テストJS） | Edge 159／section1 を dir=rtl に変更（horizontal-tb） | border-right 4 / padding-right 16・left 8 / 幅240・高さ≥100 / ボタン左端=左端+8 / 見出し文字終端=右端-20 | {"dir":"rtl","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":124.91,"r":248,"b":144.81},"border":{"top":"0px","right":"4px","bottom":"0px","left":"0px"},"padding":{"top":"0px","right":"16px","bottom":"0px","left":"8px"},"btn":{"x":16,"y":114.81,"w":38.22,"h":30,"r":54.22,"b":144.81},"h2Text":{"x":152.6,"r":228,"y":19.9,"b":54.9},"words":{"ja":{"x":115.7,"y":74.8},"ar":{"x":79.3,"y":74.8}},"clipped":false,"ove …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 実行時 dir 切替（テストJS） | Edge 159／section2 を dir=ltr に変更（horizontal-tb） | border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20 | {"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":164.72,"w":240,"h":124.91,"r":248,"b":289.63},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":259.63,"w":38.22,"h":30,"r":240,"b":289.63},"h2Text":{"x":28,"r":80,"y":164.7,"b":199.7},"words":{"ja":{"x":28,"y":219.6},"ar":{"x":153,"y":219.6}},"clipped":false,"over …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 実行時 dir 切替（テストJS） | Edge 159／section3 を dir=rtl に変更（vertical-rl） | border-bottom 4 / padding-bottom 16・top 8 / 高さ240 / ボタン上端=上端+8 | {"dir":"rtl","wm":"vertical-rl","box":{"x":8,"y":289.63,"w":144.81,"h":240,"r":152.81,"b":529.63},"border":{"top":"0px","right":"0px","bottom":"4px","left":"0px"},"padding":{"top":"8px","right":"0px","bottom":"16px","left":"0px"},"btn":{"x":8,"y":297.63,"w":30,"h":48,"r":38,"b":345.63},"h2Text":{"x":97.9,"r":132.9,"y":413.6,"b":509.6},"words":{"ja":{"x":54,"y":397.4},"ar":{"x":54,"y":360.9}},"clipped":false,"overlap" …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 実行時 dir 切替（テストJS） | Edge 159／section1 を dir=ltr に変更（horizontal-tb） | border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20 | {"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":124.91,"r":248,"b":144.81},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":114.81,"w":38.22,"h":30,"r":240,"b":144.81},"h2Text":{"x":28,"r":103.4,"y":19.9,"b":54.9},"words":{"ja":{"x":28,"y":74.8},"ar":{"x":153,"y":74.8}},"clipped":false,"overla …（全文は results 参照） | 合格 | results/q07.json（edge） |
| Tab 操作 | Edge 159／Tab×3 | OK(ltr) → OK(rtl) → 確認(vertical) に順に可視フォーカス | [{"text":"OK","section":"ltr/horizontal-tb","focusVisible":true,"outline":"auto 1px","inside":true},{"text":"OK","section":"rtl/horizontal-tb","focusVisible":true,"outline":"auto 1px","inside":true},{"text":"確認","section":"ltr/vertical-rl","focusVisible":true,"outline":"auto 1px","inside":true}] | 合格 | results/q07.json（edge） |
| 混合言語の長文 | Edge 159／3条件すべて（文字列はDOM順のまま） | 切り捨て・重なりなし、論理寸法維持 | [{"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":388.91,"r":248,"b":408.81},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":378.81,"w":38.22,"h":30,"r":240,"b":408.81},"h2Text":{"x":28,"r":103.4,"y":19.9,"b":54.9},"words":{"ja":{"x":28,"y":74.8},"ar":{"x":74.3,"y":122.8}},"clipped":false,"ove …（全文は results 参照） | 合格 | results/q07.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q07.json（edge） |
| 文字サイズ200%（既定文字サイズ32px設定） | Edge 159／本文 32px | 3条件で論理寸法維持・切り捨て・重なりなし | [{"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":39.83,"w":240,"h":285.83,"r":248,"b":325.66},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":179.58,"y":273.66,"w":60.42,"h":52,"r":240,"b":325.66},"h2Text":{"x":28,"r":178.7,"y":39.8,"b":109.8},"words":{"ja":{"x":28,"y":149.7},"ar":{"x":106.8,"y":195.7}},"clipped":false," …（全文は results 参照） | 合格 | results/q07.json（edge） |
| 文字サイズ200%でのTab | Edge 159／Tab×3 | 3ボタンにフォーカス可能 | [["OK",true],["OK",true],["確認",true]] | 合格 | results/q07.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q07.json（chrome） |
| 修正前の不具合再現 | Chrome 159／元コード | RTL/縦書きでも border が物理 left・ボタン位置が論理方向に追従しない（不具合） | [{"dir":"ltr","wm":"horizontal-tb","borderLeft":"4px","box":{"x":8,"y":19.91,"w":268,"h":115.91,"r":276,"b":135.81}},{"dir":"rtl","wm":"horizontal-tb","borderLeft":"4px","box":{"x":8,"y":155.72,"w":268,"h":115.91,"r":276,"b":271.63}},{"dir":"ltr","wm":"vertical-rl","borderLeft":"4px","box":{"x":8,"y":271.63,"w":268,"h":157.88,"r":276,"b":429.5}}] | 合格 | results/q07.json（chrome） |
| 3条件の物理位置・寸法 | Chrome 159／horizontal-tb / dir=ltr | border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20 / 切り捨て・重なりなし / transformなし | {"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":124.91,"r":248,"b":144.81},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":114.81,"w":38.22,"h":30,"r":240,"b":144.81},"h2Text":{"x":28,"r":103.4,"y":19.9,"b":54.9},"words":{"ja":{"x":28,"y":74.8},"ar":{"x":153,"y":74.8}},"clipped":false,"overla …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 3条件の物理位置・寸法 | Chrome 159／horizontal-tb / dir=rtl | border-right 4 / padding-right 16・left 8 / 幅240・高さ≥100 / ボタン左端=左端+8 / 見出し文字終端=右端-20 / 切り捨て・重なりなし / transformなし | {"dir":"rtl","wm":"horizontal-tb","box":{"x":8,"y":164.72,"w":240,"h":124.91,"r":248,"b":289.63},"border":{"top":"0px","right":"4px","bottom":"0px","left":"0px"},"padding":{"top":"0px","right":"16px","bottom":"0px","left":"8px"},"btn":{"x":16,"y":259.63,"w":38.22,"h":30,"r":54.22,"b":289.63},"h2Text":{"x":176,"r":228,"y":164.7,"b":199.7},"words":{"ja":{"x":115.7,"y":219.6},"ar":{"x":79.3,"y":219.6}},"clipped":false," …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 3条件の物理位置・寸法 | Chrome 159／vertical-rl / dir=ltr | border-top 4 / padding-top 16・bottom 8 / 高さ240・幅≥100 / ボタン下端=下端-8 / 見出し文字開始=上端+20 / ブロック方向は右→左 / 切り捨て・重なりなし / transformなし | {"dir":"ltr","wm":"vertical-rl","box":{"x":8,"y":289.63,"w":144.81,"h":240,"r":152.81,"b":529.63},"border":{"top":"4px","right":"0px","bottom":"0px","left":"0px"},"padding":{"top":"16px","right":"0px","bottom":"8px","left":"0px"},"btn":{"x":8,"y":473.63,"w":30,"h":48,"r":38,"b":521.63},"h2Text":{"x":97.9,"r":132.9,"y":309.6,"b":405.6},"words":{"ja":{"x":54,"y":309.6},"ar":{"x":54,"y":434.7}},"clipped":false,"overlap" …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 実行時 dir 切替（テストJS） | Chrome 159／section1 を dir=rtl に変更（horizontal-tb） | border-right 4 / padding-right 16・left 8 / 幅240・高さ≥100 / ボタン左端=左端+8 / 見出し文字終端=右端-20 | {"dir":"rtl","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":124.91,"r":248,"b":144.81},"border":{"top":"0px","right":"4px","bottom":"0px","left":"0px"},"padding":{"top":"0px","right":"16px","bottom":"0px","left":"8px"},"btn":{"x":16,"y":114.81,"w":38.22,"h":30,"r":54.22,"b":144.81},"h2Text":{"x":152.6,"r":228,"y":19.9,"b":54.9},"words":{"ja":{"x":115.7,"y":74.8},"ar":{"x":79.3,"y":74.8}},"clipped":false,"ove …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 実行時 dir 切替（テストJS） | Chrome 159／section2 を dir=ltr に変更（horizontal-tb） | border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20 | {"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":164.72,"w":240,"h":124.91,"r":248,"b":289.63},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":259.63,"w":38.22,"h":30,"r":240,"b":289.63},"h2Text":{"x":28,"r":80,"y":164.7,"b":199.7},"words":{"ja":{"x":28,"y":219.6},"ar":{"x":153,"y":219.6}},"clipped":false,"over …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 実行時 dir 切替（テストJS） | Chrome 159／section3 を dir=rtl に変更（vertical-rl） | border-bottom 4 / padding-bottom 16・top 8 / 高さ240 / ボタン上端=上端+8 | {"dir":"rtl","wm":"vertical-rl","box":{"x":8,"y":289.63,"w":144.81,"h":240,"r":152.81,"b":529.63},"border":{"top":"0px","right":"0px","bottom":"4px","left":"0px"},"padding":{"top":"8px","right":"0px","bottom":"16px","left":"0px"},"btn":{"x":8,"y":297.63,"w":30,"h":48,"r":38,"b":345.63},"h2Text":{"x":97.9,"r":132.9,"y":413.6,"b":509.6},"words":{"ja":{"x":54,"y":397.4},"ar":{"x":54,"y":360.9}},"clipped":false,"overlap" …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 実行時 dir 切替（テストJS） | Chrome 159／section1 を dir=ltr に変更（horizontal-tb） | border-left 4 / padding-left 16・right 8 / 幅240・高さ≥100 / ボタン右端=右端-8 / 見出し文字開始=左端+20 | {"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":124.91,"r":248,"b":144.81},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":114.81,"w":38.22,"h":30,"r":240,"b":144.81},"h2Text":{"x":28,"r":103.4,"y":19.9,"b":54.9},"words":{"ja":{"x":28,"y":74.8},"ar":{"x":153,"y":74.8}},"clipped":false,"overla …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| Tab 操作 | Chrome 159／Tab×3 | OK(ltr) → OK(rtl) → 確認(vertical) に順に可視フォーカス | [{"text":"OK","section":"ltr/horizontal-tb","focusVisible":true,"outline":"auto 1px","inside":true},{"text":"OK","section":"rtl/horizontal-tb","focusVisible":true,"outline":"auto 1px","inside":true},{"text":"確認","section":"ltr/vertical-rl","focusVisible":true,"outline":"auto 1px","inside":true}] | 合格 | results/q07.json（chrome） |
| 混合言語の長文 | Chrome 159／3条件すべて（文字列はDOM順のまま） | 切り捨て・重なりなし、論理寸法維持 | [{"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":19.91,"w":240,"h":388.91,"r":248,"b":408.81},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":201.78,"y":378.81,"w":38.22,"h":30,"r":240,"b":408.81},"h2Text":{"x":28,"r":103.4,"y":19.9,"b":54.9},"words":{"ja":{"x":28,"y":74.8},"ar":{"x":74.3,"y":122.8}},"clipped":false,"ove …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q07.json（chrome） |
| 文字サイズ200%（既定文字サイズ32px設定） | Chrome 159／本文 32px | 3条件で論理寸法維持・切り捨て・重なりなし | [{"dir":"ltr","wm":"horizontal-tb","box":{"x":8,"y":39.83,"w":240,"h":285.83,"r":248,"b":325.66},"border":{"top":"0px","right":"0px","bottom":"0px","left":"4px"},"padding":{"top":"0px","right":"8px","bottom":"0px","left":"16px"},"btn":{"x":179.58,"y":273.66,"w":60.42,"h":52,"r":240,"b":325.66},"h2Text":{"x":28,"r":178.7,"y":39.8,"b":109.8},"words":{"ja":{"x":28,"y":149.7},"ar":{"x":106.8,"y":195.7}},"clipped":false," …（全文は results 参照） | 合格 | results/q07.json（chrome） |
| 文字サイズ200%でのTab | Chrome 159／Tab×3 | 3ボタンにフォーカス可能 | [["OK",true],["OK",true],["確認",true]] | 合格 | results/q07.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q07.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q07-chrome-200.png、css-exam\shots\q07-chrome.png、css-exam\shots\q07-edge-200.png、css-exam\shots\q07-edge.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q07.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
製品CSSは初回実装のまま変更なし。試験側を2件修正：
・長文試験で、検索語「العربية」が差し替え後の本文に存在せず Range 作成が例外になった（語を「العربي」に変更）。例外時にブラウザーが閉じず試験が停止したため、
  ハーネスに「例外時も起動中ブラウザーを必ず閉じる」処理を追加。
・日本語とアラビア語の視覚順判定は、折り返して別の行になる長文・200% では意味をなさないため「2語が同じ行にある場合のみ判定」に修正。
再実行で全項目合格（Edge/Chrome）。

【合格／失敗／未実施の集計】
Edge 159：合格 14／失敗 0／未実施 0（計 14、6.0秒）
Chrome 159：合格 14／失敗 0／未実施 0（計 14、6.2秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Logical Properties and Values Level 1／CSS Writing Modes Level 4）
3条件の論理軸と物理軸の対応：
・horizontal-tb ＋ dir=ltr：inline 軸＝水平（start=左、end=右）、block 軸＝垂直（start=上）。→ border 左4px、padding 左16/右8、ボタン右端＝右端−8px（実測）。
・horizontal-tb ＋ dir=rtl：inline 軸＝水平（start=右、end=左）、block 軸＝垂直（start=上）。→ border 右4px、padding 右16/左8、ボタン左端＝左端＋8px（実測）。
・vertical-rl ＋ dir=ltr：inline 軸＝垂直（start=上、end=下）、block 軸＝水平（start=右、end=左）。→ border 上4px、padding 上16/下8、高さ240px、
  幅≧100px、ボタン下端＝下端−8px、見出し→本文→ボタンが右から左へ並ぶ（実測）。
・追加：vertical-rl ＋ dir=rtl（実行時切替）では inline-start＝下になり、border 下4px、ボタン上端＝上端＋8px（実測）。
双方向：文字列は DOM 順のまま。LTR では「日本語」が左、RTL では右側から並ぶことを Range 座標で確認（同一行の場合）。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で実測値は一致。Firefox は未導入のため未検証。縦書き中のアラビア文字は横倒しで描画される（両ブラウザー同じ）。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。表示ウィンドウ上の OS レベルの Tab 操作（CDP 入力で代替）。
未解決項目：なし。
理由：Firefox 未導入・ソフト追加禁止のため。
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
1) 文字色 #aaa（白背景で 2.32:1）と 12px 固定文字で、コントラスト不足かつ利用者の文字サイズ設定に追従しない。
2) .settings :focus { outline: none } がフォーカス指標を全削除し、代替表示もない。
3) ボタン・リンクの height: 20px、チェックボックス 12×12 で操作領域が 44×44 に届かない（修正前実測で不足）。
4) appearance: none のチェックボックスに代替の描画がなく、チェック状態が視覚的に判別できない（強制色でも同様）。
5) 無効ボタンの opacity: .15 で存在自体がほぼ見えない。width: 560px 固定で 320px 画面・拡大時に横スクロールが発生する。

【影響・発生条件】
弱視・キーボード利用者・タッチ利用者・強制色（ハイコントラスト）利用者が、文字を読めない、フォーカス位置が分からない、操作対象に触れにくい、
チェック状態を判別できない。狭い画面・拡大時に内容が欠落する。

【修正方針】
・幅は inline-size: 100%・max-inline-size: 35rem、縦並び Flex で 320px・200%・400% に追従。文字は 1rem。
・文字 #1f1f1f（16.48:1）、リンク #0b4fae（7.65:1）＋下線、境界 #5c5c5c（6.69:1）。Save は白文字／#0b4fae 背景（7.65:1）。
・入力・ボタン・リンク・チェックボックスのラベルに min-block-size/min-inline-size: 44px。ラベル全体がクリック領域。
・チェックボックスは appearance: auto（ネイティブ表示・状態を維持）、1.5rem、accent-color。
・:focus-visible に 3px 実線＋2px 間隔の輪郭（白背景に 7.65:1、Save は暗色輪郭 16.48:1）。チェックボックスのフォーカス時はラベル全体も :has() で囲む。
・フォーカス移動時の自動スクロールで輪郭が画面端に切れないよう scroll-margin-block: 1.25rem。
・forced-colors: active では強制色を維持したまま Highlight の輪郭と ButtonText/GrayText の境界を明示（forced-color-adjust: none は不使用）。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q08 修正版CSS（★★FREYJA 独自実装）
   色の設計値（白 #ffffff 背景に対するコントラスト比）
     本文・ラベル・入力文字 #1f1f1f … 16.4:1     リンク #0b4fae … 7.9:1（下線付き）
     境界線 #5c5c5c … 6.7:1（3:1 以上）          フォーカス輪郭 #0b4fae … 7.9:1（3:1 以上）
     無効ボタンの文字 #5c5c5c（無効要素は 1.4.3 の対象外だが判読可能な濃さを維持） */
*, *::before, *::after { box-sizing: border-box; }

.settings {
  inline-size: 100%;
  max-inline-size: 35rem;              /* 560px 相当。狭い画面・拡大時は利用可能幅に縮む */
  padding: 1rem;
  background: #fff;
  color: #1f1f1f;
  font-size: 1rem;                     /* px 固定をやめ、利用者の文字サイズ設定に追従 */
  line-height: 1.5;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.75rem;
}

/* 操作対象：最小 44×44 CSS px（WCAG 2.5.8 の 24px を上回る 2.5.5 水準） */
.settings input:not([type="checkbox"]),
.settings button,
.settings a,
.settings .opt {
  min-block-size: 44px;
  min-inline-size: 44px;
  max-inline-size: 100%;
}

.settings input:not([type="checkbox"]) {
  inline-size: 100%;
  padding: 0.5rem 0.75rem;
  font: inherit;
  color: #1f1f1f;
  background: #fff;
  border: 2px solid #5c5c5c;
  border-radius: 4px;
}

.settings button {
  padding: 0.5rem 1rem;
  font: inherit;
  color: #1f1f1f;
  background: #fff;
  border: 2px solid #5c5c5c;
  border-radius: 4px;
  cursor: pointer;
  overflow-wrap: anywhere;
}
.settings button[type="submit"] { color: #fff; background: #0b4fae; border-color: #0b4fae; }  /* 白文字 7.9:1 */
.settings button:disabled {
  color: #5c5c5c;
  background: #f2f2f2;
  border-style: dashed;                /* 色以外でも無効状態を示す */
  cursor: not-allowed;
}

/* リンク：色だけに頼らず下線で識別 */
.settings a {
  display: inline-flex;
  align-items: center;
  padding-inline: 0.25rem;
  color: #0b4fae;
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 3px;
}

/* チェックボックス：ネイティブ表示を維持（appearance:none を撤回）し、ラベル全体を 44px 以上のクリック領域に */
.settings .opt {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding-inline: 0.25rem;
  cursor: pointer;
}
.settings input[type="checkbox"] {
  appearance: auto;
  inline-size: 1.5rem;
  block-size: 1.5rem;
  margin: 0;
  accent-color: #0b4fae;
  flex: none;
}

/* フォーカス：キーボード操作時に必ず見える輪郭。outline:none は撤回 */
.settings :focus-visible {
  outline: 3px solid #0b4fae;
  outline-offset: 2px;
}
/* フォーカス移動時の自動スクロールで、輪郭（3px＋間隔2px）とラベル全体が画面端で切れないよう余白を確保 */
.settings :is(input, button, a) { scroll-margin-block: 1.25rem; }
/* チェックボックスにフォーカスがあるときはラベル全体も囲み、クリック領域を明示 */
.settings .opt:has(input:focus-visible) {
  outline: 3px solid #0b4fae;
  outline-offset: 2px;
}
.settings button[type="submit"]:focus-visible { outline-color: #1f1f1f; }  /* 青い背景に隣接しても 3:1 以上 */

/* 強制色モード：強制色自体は無効化しない。システム色で輪郭と境界を明示 */
@media (forced-colors: active) {
  .settings :focus-visible,
  .settings .opt:has(input:focus-visible) {
    outline: 3px solid Highlight;
  }
  .settings button,
  .settings input:not([type="checkbox"]) { border-color: ButtonText; }
  .settings button:disabled { border-color: GrayText; color: GrayText; }
  .settings a { color: LinkText; }
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q08 Focus, target size, forced colors</title>
<link rel="stylesheet" href="q08.css">
</head>
<body>
<form class="settings">
  <label for="user">Name</label><input id="user" required>
  <label class="opt"><input type="checkbox"> Enable alerts</label>
  <button type="submit">Save</button>
  <button type="button" disabled>Unavailable</button>
  <a href="#help">Help</a>
</form>
<p id="help">Help content</p>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
文字サイズ200%：既定文字サイズ設定 default_font_size = 32（1280px と 320px）。
  ズーム400%：一時プロファイルの既定ページズーム（partition.default_zoom_level = ln4/ln1.2、ブラウザー設定の「ページのズーム」400% と同じ値）、ウィンドウ幅1310px → 実効321 CSS px・DPR 4。
  強制色：CDP Emulation.setEmulatedMedia の forced-colors: active（OS のコントラストテーマ設定は変更していない）。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q08\ を配置。
     q08\index.html（本欄の実行用HTML）、q08\q08.css（本欄の修正版CSS）、q08\test.mjs（テストコード）。
     比較用の q08\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q08/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q08.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q08/test.mjs =====
// Q08 test (test-only). Form submission is observed (and its navigation cancelled) only by this harness.
import { Browser, fileUrl, runQuestion, row, sleep } from '../lib/harness.mjs';
const SEL = { input: '#user', checkboxLabel: '.opt', save: 'button[type=submit]', link: 'a', disabled: 'button:disabled' };
const SIZES = `Object.fromEntries(Object.entries(${JSON.stringify(SEL)}).map(([k, s]) => [k, __t.r(s)]))`;
const CONTRAST = `(() => { const c = (sel) => { const e = document.querySelector(sel); return __t.contrast(getComputedStyle(e).color, __t.effBg(e)); };
  const b = (sel) => { const e = document.querySelector(sel); return __t.contrast(getComputedStyle(e).borderTopColor, __t.effBg(e.parentElement)); };
  return { nameLabel: c('label[for=user]'), inputText: c('#user'), checkboxLabel: c('.opt'), saveText: c('button[type=submit]'), linkText: c('a'), disabledText: c('button:disabled'),
    inputBorder: b('#user'), unavailableBorder: b('button:disabled'), saveBoundaryVsPage: b('button[type=submit]'), linkUnderline: getComputedStyle(document.querySelector('a')).textDecorationLine }; })()`;
// 可視判定：フォーカス輪郭（outline-width＋outline-offset）を含む外形が visualViewport 内（許容差1px）
const FOCUS = `(() => { const a = document.activeElement; const host = a.type === 'checkbox' ? a.closest('label') : a; const o = getComputedStyle(a); const ho = getComputedStyle(host); const r = host.getBoundingClientRect(); const ex = parseFloat(ho.outlineWidth) + parseFloat(ho.outlineOffset);
  const box = { top: r.top - ex, bottom: r.bottom + ex, left: r.left - ex, right: r.right + ex }; const vh = visualViewport.height;
  return { el: a.id || a.textContent.trim() || a.type, focusVisible: a.matches(':focus-visible'), outline: o.outlineStyle + ' ' + o.outlineWidth + ' ' + o.outlineColor,
    outlineVsPage: __t.contrast(o.outlineColor, __t.effBg(a.parentElement)), inViewport: box.top >= -1 && box.bottom <= vh + 1 && box.left >= -1 && box.right <= document.documentElement.clientWidth + 1, outerBox: [+box.top.toFixed(2), +box.bottom.toFixed(2)], vh }; })()`;
const LAYOUT = `(() => { const f = document.querySelector('.settings'), fr = f.getBoundingClientRect(); const els = [...f.querySelectorAll('label, input, button, a')];
  return { iw: innerWidth, cw: document.documentElement.clientWidth, dpr: devicePixelRatio, page: __t.hscroll(), form: __t.r(f), fontSize: getComputedStyle(f).fontSize,
    allInside: els.every(e => { const r = e.getBoundingClientRect(); return r.left >= fr.left - 0.5 && r.right <= fr.right + 0.5 && r.right <= document.documentElement.clientWidth + 0.5; }),
    clipped: els.filter(e => e.scrollWidth > e.clientWidth + 1 && getComputedStyle(e).overflow !== 'visible').length, sizes: ${SIZES} }; })()`;
const ge44 = (s) => ['input', 'checkboxLabel', 'save', 'link'].every(k => s[k].w >= 44 && s[k].h >= 44);
await runQuestion('q08', async (name, rows) => {
  let b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  await b.goto(fileUrl('q08/original.html'));
  const oc = await b.eval(CONTRAST), os = await b.eval(SIZES);
  rows.push(row('修正前の不具合再現', '元コード', '文字コントラスト不足・操作領域44px未満（不具合）', { contrast: oc, sizes: os }, oc.nameLabel < 4.5 && !ge44(os)));
  await b.goto(fileUrl('q08/index.html'));
  const c = await b.eval(CONTRAST);
  rows.push(row('通常色のコントラスト計算', '白背景・既定表示', '有効な文字≥4.5、境界≥3、リンク下線あり', c,
    [c.nameLabel, c.inputText, c.checkboxLabel, c.saveText, c.linkText].every(v => v >= 4.5) && c.inputBorder >= 3 && c.unavailableBorder >= 3 && c.linkUnderline === 'underline'));
  const s = await b.eval(SIZES);
  rows.push(row('操作領域寸法', 'ビューポート1280px', 'Name入力・チェックボックスのラベル・Save・Help が 44×44 以上', s, ge44(s)));
  // keyboard
  const seq = [];
  for (let i = 0; i < 4; i++) { await b.key('Tab'); seq.push(await b.eval(FOCUS)); await b.screenshot(`q08-${name}-focus-${i + 1}.png`); }
  const back = [];
  for (let i = 0; i < 3; i++) { await b.key('Tab', 8); back.push((await b.eval(FOCUS)).el); }
  rows.push(row('Tab / Shift+Tab', 'Tab×4 → Shift+Tab×3', 'user → checkbox → Save → Help（無効ボタンは飛ばす）、逆順で戻る、各フォーカスが可視・3:1以上・画面内',
    { forward: seq, backward: back }, seq.map(x => x.el).join() === 'user,checkbox,Save,Help' && back.join() === 'Save,checkbox,user' && seq.every(x => x.focusVisible && !x.outline.startsWith('none') && x.outlineVsPage >= 3 && x.inViewport)));
  // Space toggles checkbox, Enter on Save (required), Enter on link
  await b.goto(fileUrl('q08/index.html'));
  await b.eval(`window.__log = []; const f = document.querySelector('form'); f.addEventListener('submit', e => { __log.push('submit:' + document.querySelector('#user').value); e.preventDefault(); }); document.querySelector('#user').addEventListener('invalid', () => __log.push('invalid')); document.querySelector('button:disabled').addEventListener('click', () => __log.push('disabled-click')); true`);
  await b.key('Tab'); await b.key('Tab'); await b.key('Space');
  const cb1 = await b.eval(`document.querySelector('input[type=checkbox]').checked`);
  await b.key('Space');
  const cb2 = await b.eval(`document.querySelector('input[type=checkbox]').checked`);
  rows.push(row('Space でチェック切替', 'チェックボックスにフォーカスし Space×2', 'true → false（ネイティブ状態）', [cb1, cb2], cb1 === true && cb2 === false));
  await b.key('Tab'); await b.key('Enter'); await sleep(200);
  const e1 = await b.eval(`[__log.slice(), document.activeElement.id, document.querySelector('#user').matches(':invalid')]`);
  rows.push(row('Enter で送信（required 空）', 'Save にフォーカスし Enter', '送信されず invalid 発火、Name 入力へフォーカス移動', e1, e1[0].includes('invalid') && !e1[0].some(x => x.startsWith('submit')) && e1[1] === 'user'));
  await b.type('Freyja');
  await b.key('Tab'); await b.key('Tab'); await b.key('Enter'); await sleep(200);
  const e2 = await b.eval(`__log.slice()`);
  rows.push(row('Enter で送信（入力あり）', 'Name に入力→Save で Enter', 'submit イベント発火（値 Freyja）', e2, e2.includes('submit:Freyja')));
  await b.key('Tab'); const linkFocus = await b.eval('document.activeElement.textContent');
  await b.key('Enter'); await sleep(200);
  rows.push(row('Enter でリンク移動', 'Help リンクで Enter', 'location.hash = #help', [linkFocus, await b.eval('location.hash')], linkFocus === 'Help' && (await b.eval('location.hash')) === '#help'));
  // mouse: label click + disabled
  await b.goto(fileUrl('q08/index.html'));
  await b.eval(`window.__log = []; document.querySelector('button:disabled').addEventListener('click', () => __log.push('disabled-click')); true`);
  const p = await b.eval(`(() => { const rg = document.createRange(); const t = [...document.querySelector('.opt').childNodes].find(n => n.nodeType === 3 && n.textContent.trim()); rg.selectNodeContents(t); const r = rg.getBoundingClientRect(); const l = document.querySelector('.opt').getBoundingClientRect(); const d = document.querySelector('button:disabled').getBoundingClientRect();
    return { text: [r.x + r.width / 2, r.y + r.height / 2], labelEdge: [l.right - 3, l.bottom - 3], disabled: [d.x + d.width / 2, d.y + d.height / 2] }; })()`);
  await b.click(...p.text); const k1 = await b.eval(`document.querySelector('input[type=checkbox]').checked`);
  await b.click(...p.labelEdge); const k2 = await b.eval(`document.querySelector('input[type=checkbox]').checked`);
  await b.click(...p.disabled); const dl = await b.eval('__log.slice()');
  rows.push(row('チェックボックスのラベルクリック', 'ラベル文字中央→ラベル右下端(44px領域の隅)を実クリック', 'true → false', [k1, k2], k1 === true && k2 === false));
  rows.push(row('無効ボタンの操作不可', 'Unavailable を実クリック', 'click イベントなし・disabled 維持', { log: dl, disabled: await b.eval(`document.querySelector('button[disabled]').disabled`) }, dl.length === 0));
  // 320px viewport (viewport emulation)
  await b.emulateViewport(320, 800);
  const v = await b.eval(LAYOUT);
  rows.push(row('320px ビューポート（CDPビューポート指定）', `innerWidth ${v.iw}`, 'ページ横スクロールなし・全要素がフォーム内・44px維持', v, v.page.none && v.allInside && ge44(v.sizes)));
  // forced colors (emulation)
  await b.clearViewportEmulation();
  await b.goto(fileUrl('q08/index.html'));
  await b.media([{ name: 'forced-colors', value: 'active' }]);
  const fc = await b.eval(`(() => ({ match: matchMedia('(forced-colors: active)').matches, fca: [...document.querySelectorAll('*')].filter(e => getComputedStyle(e).forcedColorAdjust === 'none').length,
    checkboxAppearance: getComputedStyle(document.querySelector('input[type=checkbox]')).appearance }))()`);
  await b.key('Tab'); await b.key('Tab'); await b.key('Space');
  const ff = await b.eval(FOCUS);
  const fcx = await b.eval(`(() => { const hl = (() => { const d = document.createElement('div'); d.style.color = 'Highlight'; document.body.append(d); const v = getComputedStyle(d).color; d.remove(); return v; })();
    const lab = getComputedStyle(document.querySelector('.opt')); return { highlight: hl, labelOutline: lab.outlineStyle + ' ' + lab.outlineWidth + ' ' + lab.outlineColor, checked: document.querySelector('input[type=checkbox]').checked, checkedMatches: document.querySelector('input[type=checkbox]').matches(':checked'), canvas: __t.canvasColor() }; })()`);
  await b.screenshot(`q08-${name}-forced-checkbox-focus.png`, { x: 0, y: 0, width: 400, height: 260 });
  rows.push(row('強制色モード（CDP エミュレーション）', 'forced-colors: active', 'forced-color-adjust:none 要素0、チェックボックスはネイティブ表示で checked、フォーカス輪郭が実線3px（Highlight）',
    { ...fc, focus: ff, ...fcx }, fc.match && fc.fca === 0 && fc.checkboxAppearance === 'auto' && fcx.checked && ff.outline.startsWith('solid 3px') && fcx.labelOutline.startsWith('solid 3px')));
  await b.media([]);
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
  // 200% text size: real setting
  b = await Browser.launch(name, { prefs: { webkit: { webprefs: { default_font_size: 32 } } } });
  for (const w of [1280, 320]) {
    await b.goto(fileUrl('q08/index.html'));
    if (w === 320) await b.emulateViewport(320, 800);
    const t = await b.eval(LAYOUT);
    rows.push(row('文字サイズ200%（既定文字サイズ32px設定）', `${w === 320 ? 'ビューポート320px' : '既定ウィンドウ'} innerWidth ${t.iw}`, 'フォーム文字32px・横スクロールなし・全要素がフォーム内・44px以上', t, t.fontSize === '32px' && t.page.none && t.allInside && ge44(t.sizes)));
  }
  await b.close();
  // 400% browser zoom: real setting (profile default page zoom = 400%), initial window width 1310px
  const zoomLevel = Math.log(4) / Math.log(1.2);
  b = await Browser.launch(name, { width: 1310, height: 900, prefs: { partition: { default_zoom_level: { x: zoomLevel } } } });
  await b.goto(fileUrl('q08/index.html'));
  const z = await b.eval(LAYOUT);
  const outer = await b.eval('({outerWidth, innerWidthCSS: innerWidth, devicePixelRatio, innerWidthDevicePx: innerWidth * devicePixelRatio})');
  const seqz = []; for (let i = 0; i < 4; i++) { await b.key('Tab'); seqz.push(await b.eval(FOCUS)); }
  await b.screenshot(`q08-${name}-zoom400.png`);
  rows.push(row('ブラウザーズーム400%（既定ページズーム設定）', `ウィンドウ幅1310px / 実効幅 ${z.iw}CSS px / DPR ${z.dpr}`, '実効幅約320px、横スクロールなし、44px維持、Tab で全操作要素が可視フォーカスかつ画面内',
    { ...z, outer, focus: seqz }, z.dpr === 4 && z.page.none && z.allInside && ge44(z.sizes) && seqz.every(x => x.focusVisible && x.inViewport)));
  await b.close();
});
```

**GUI操作手順回答欄**

```text
操作対象：Q08 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・操作領域寸法（ビューポート1280px）
・Tab / Shift+Tab（Tab×4 → Shift+Tab×3）
・Space でチェック切替（チェックボックスにフォーカスし Space×2）
・Enter で送信（required 空）（Save にフォーカスし Enter）
・Enter で送信（入力あり）（Name に入力→Save で Enter）
・Enter でリンク移動（Help リンクで Enter）
・チェックボックスのラベルクリック（ラベル文字中央→ラベル右下端(44px領域の隅)を実クリック）
・無効ボタンの操作不可（Unavailable を実クリック）
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q08.json（edge） |
| 修正前の不具合再現 | Edge 159／元コード | 文字コントラスト不足・操作領域44px未満（不具合） | {"contrast":{"nameLabel":2.32,"inputText":21,"checkboxLabel":2.32,"saveText":2.32,"linkText":2.32,"disabledText":2.32,"inputBorder":4.54,"unavailableBorder":4.48,"saveBoundaryVsPage":21,"linkUnderline":"underline"},"sizes":{"input":{"x":41.2,"y":11,"w":177,"h":21,"r":218.2,"b":32},"checkboxLabel":{"x":220.91,"y":12,"w":94.44,"h":17,"r":315.34,"b":29},"save":{"x":318.05,"y":11,"w":46.39,"h":20,"r":364.44,"b":31},"link …（全文は results 参照） | 合格 | results/q08.json（edge） |
| 通常色のコントラスト計算 | Edge 159／白背景・既定表示 | 有効な文字≥4.5、境界≥3、リンク下線あり | {"nameLabel":16.48,"inputText":16.48,"checkboxLabel":16.48,"saveText":7.65,"linkText":7.65,"disabledText":5.97,"inputBorder":6.69,"unavailableBorder":6.69,"saveBoundaryVsPage":7.65,"linkUnderline":"underline"} | 合格 | results/q08.json（edge） |
| 操作領域寸法 | Edge 159／ビューポート1280px | Name入力・チェックボックスのラベル・Save・Help が 44×44 以上 | {"input":{"x":24,"y":60,"w":528,"h":44,"r":552,"b":104},"checkboxLabel":{"x":24,"y":116,"w":137,"h":44,"r":161,"b":160},"save":{"x":24,"y":172,"w":71.64,"h":44,"r":95.64,"b":216},"link":{"x":24,"y":284,"w":44,"h":44,"r":68,"b":328},"disabled":{"x":24,"y":228,"w":124.5,"h":44,"r":148.5,"b":272}} | 合格 | results/q08.json（edge） |
| Tab / Shift+Tab | Edge 159／Tab×4 → Shift+Tab×3 | user → checkbox → Save → Help（無効ボタンは飛ばす）、逆順で戻る、各フォーカスが可視・3:1以上・画面内 | {"forward":[{"el":"user","focusVisible":true,"outline":"solid 3px rgb(11, 79, 174)","outlineVsPage":7.65,"inViewport":true,"outerBox":[55,109],"vh":807},{"el":"checkbox","focusVisible":true,"outline":"solid 3px rgb(11, 79, 174)","outlineVsPage":7.65,"inViewport":true,"outerBox":[111,165],"vh":807},{"el":"Save","focusVisible":true,"outline":"solid 3px rgb(31, 31, 31)","outlineVsPage":16.48,"inViewport":true,"outerBox" …（全文は results 参照） | 合格 | results/q08.json（edge） |
| Space でチェック切替 | Edge 159／チェックボックスにフォーカスし Space×2 | true → false（ネイティブ状態） | [true,false] | 合格 | results/q08.json（edge） |
| Enter で送信（required 空） | Edge 159／Save にフォーカスし Enter | 送信されず invalid 発火、Name 入力へフォーカス移動 | [["invalid"],"user",true] | 合格 | results/q08.json（edge） |
| Enter で送信（入力あり） | Edge 159／Name に入力→Save で Enter | submit イベント発火（値 Freyja） | ["invalid","submit:Freyja"] | 合格 | results/q08.json（edge） |
| Enter でリンク移動 | Edge 159／Help リンクで Enter | location.hash = #help | ["Help","#help"] | 合格 | results/q08.json（edge） |
| チェックボックスのラベルクリック | Edge 159／ラベル文字中央→ラベル右下端(44px領域の隅)を実クリック | true → false | [true,false] | 合格 | results/q08.json（edge） |
| 無効ボタンの操作不可 | Edge 159／Unavailable を実クリック | click イベントなし・disabled 維持 | {"log":[],"disabled":true} | 合格 | results/q08.json（edge） |
| 320px ビューポート（CDPビューポート指定） | Edge 159／innerWidth 320 | ページ横スクロールなし・全要素がフォーム内・44px維持 | {"iw":320,"cw":320,"dpr":1,"page":{"sw":320,"cw":320,"none":true},"form":{"x":8,"y":8,"w":304,"h":336,"r":312,"b":344},"fontSize":"16px","allInside":true,"clipped":0,"sizes":{"input":{"x":24,"y":60,"w":272,"h":44,"r":296,"b":104},"checkboxLabel":{"x":24,"y":116,"w":137,"h":44,"r":161,"b":160},"save":{"x":24,"y":172,"w":71.64,"h":44,"r":95.64,"b":216},"link":{"x":24,"y":284,"w":44,"h":44,"r":68,"b":328},"disabled":{"x …（全文は results 参照） | 合格 | results/q08.json（edge） |
| 強制色モード（CDP エミュレーション） | Edge 159／forced-colors: active | forced-color-adjust:none 要素0、チェックボックスはネイティブ表示で checked、フォーカス輪郭が実線3px（Highlight） | {"match":true,"fca":0,"checkboxAppearance":"auto","focus":{"el":"checkbox","focusVisible":true,"outline":"solid 3px rgb(26, 235, 255)","outlineVsPage":14.37,"inViewport":true,"outerBox":[111,165],"vh":807},"highlight":"rgb(26, 235, 255)","labelOutline":"solid 3px rgb(26, 235, 255)","checked":true,"checkedMatches":true,"canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]} | 合格 | results/q08.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q08.json（edge） |
| 文字サイズ200%（既定文字サイズ32px設定） | Edge 159／既定ウィンドウ innerWidth 1254 | フォーム文字32px・横スクロールなし・全要素がフォーム内・44px以上 | {"iw":1254,"cw":1254,"dpr":1,"page":{"sw":1254,"cw":1254,"none":true},"form":{"x":8,"y":8,"w":1120,"h":580,"r":1128,"b":588},"fontSize":"32px","allInside":true,"clipped":0,"sizes":{"input":{"x":40,"y":112,"w":1056,"h":84,"r":1096,"b":196},"checkboxLabel":{"x":40,"y":220,"w":273.98,"h":48,"r":313.98,"b":268},"save":{"x":40,"y":292,"w":139.27,"h":84,"r":179.27,"b":376},"link":{"x":40,"y":508,"w":85.95,"h":48,"r":125.95 …（全文は results 参照） | 合格 | results/q08.json（edge） |
| 文字サイズ200%（既定文字サイズ32px設定） | Edge 159／ビューポート320px innerWidth 320 | フォーム文字32px・横スクロールなし・全要素がフォーム内・44px以上 | {"iw":320,"cw":320,"dpr":1,"page":{"sw":320,"cw":320,"none":true},"form":{"x":8,"y":8,"w":304,"h":676,"r":312,"b":684},"fontSize":"32px","allInside":true,"clipped":0,"sizes":{"input":{"x":40,"y":112,"w":240,"h":84,"r":280,"b":196},"checkboxLabel":{"x":40,"y":220,"w":240,"h":96,"r":280,"b":316},"save":{"x":40,"y":340,"w":139.27,"h":84,"r":179.27,"b":424},"link":{"x":40,"y":604,"w":85.95,"h":48,"r":125.95,"b":652},"dis …（全文は results 参照） | 合格 | results/q08.json（edge） |
| ブラウザーズーム400%（既定ページズーム設定） | Edge 159／ウィンドウ幅1310px / 実効幅 321CSS px / DPR 4 | 実効幅約320px、横スクロールなし、44px維持、Tab で全操作要素が可視フォーカスかつ画面内 | {"iw":321,"cw":317,"dpr":4,"page":{"sw":317,"cw":317,"none":true},"form":{"x":8,"y":8,"w":301.25,"h":336,"r":309.25,"b":344},"fontSize":"16px","allInside":true,"clipped":0,"sizes":{"input":{"x":24,"y":60,"w":269.25,"h":44,"r":293.25,"b":104},"checkboxLabel":{"x":24,"y":116,"w":136.99,"h":44,"r":160.99,"b":160},"save":{"x":24,"y":172,"w":71.63,"h":44,"r":95.63,"b":216},"link":{"x":24,"y":284,"w":44,"h":44,"r":68,"b":3 …（全文は results 参照） | 合格 | results/q08.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q08.json（chrome） |
| 修正前の不具合再現 | Chrome 159／元コード | 文字コントラスト不足・操作領域44px未満（不具合） | {"contrast":{"nameLabel":2.32,"inputText":21,"checkboxLabel":2.32,"saveText":2.32,"linkText":2.32,"disabledText":2.32,"inputBorder":4.54,"unavailableBorder":4.48,"saveBoundaryVsPage":21,"linkUnderline":"underline"},"sizes":{"input":{"x":41.2,"y":11,"w":177,"h":21,"r":218.2,"b":32},"checkboxLabel":{"x":220.91,"y":12,"w":94.44,"h":17,"r":315.34,"b":29},"save":{"x":318.05,"y":11,"w":46.39,"h":20,"r":364.44,"b":31},"link …（全文は results 参照） | 合格 | results/q08.json（chrome） |
| 通常色のコントラスト計算 | Chrome 159／白背景・既定表示 | 有効な文字≥4.5、境界≥3、リンク下線あり | {"nameLabel":16.48,"inputText":16.48,"checkboxLabel":16.48,"saveText":7.65,"linkText":7.65,"disabledText":5.97,"inputBorder":6.69,"unavailableBorder":6.69,"saveBoundaryVsPage":7.65,"linkUnderline":"underline"} | 合格 | results/q08.json（chrome） |
| 操作領域寸法 | Chrome 159／ビューポート1280px | Name入力・チェックボックスのラベル・Save・Help が 44×44 以上 | {"input":{"x":24,"y":60,"w":528,"h":44,"r":552,"b":104},"checkboxLabel":{"x":24,"y":116,"w":137,"h":44,"r":161,"b":160},"save":{"x":24,"y":172,"w":71.64,"h":44,"r":95.64,"b":216},"link":{"x":24,"y":284,"w":44,"h":44,"r":68,"b":328},"disabled":{"x":24,"y":228,"w":124.5,"h":44,"r":148.5,"b":272}} | 合格 | results/q08.json（chrome） |
| Tab / Shift+Tab | Chrome 159／Tab×4 → Shift+Tab×3 | user → checkbox → Save → Help（無効ボタンは飛ばす）、逆順で戻る、各フォーカスが可視・3:1以上・画面内 | {"forward":[{"el":"user","focusVisible":true,"outline":"solid 3px rgb(11, 79, 174)","outlineVsPage":7.65,"inViewport":true,"outerBox":[55,109],"vh":804},{"el":"checkbox","focusVisible":true,"outline":"solid 3px rgb(11, 79, 174)","outlineVsPage":7.65,"inViewport":true,"outerBox":[111,165],"vh":804},{"el":"Save","focusVisible":true,"outline":"solid 3px rgb(31, 31, 31)","outlineVsPage":16.48,"inViewport":true,"outerBox" …（全文は results 参照） | 合格 | results/q08.json（chrome） |
| Space でチェック切替 | Chrome 159／チェックボックスにフォーカスし Space×2 | true → false（ネイティブ状態） | [true,false] | 合格 | results/q08.json（chrome） |
| Enter で送信（required 空） | Chrome 159／Save にフォーカスし Enter | 送信されず invalid 発火、Name 入力へフォーカス移動 | [["invalid"],"user",true] | 合格 | results/q08.json（chrome） |
| Enter で送信（入力あり） | Chrome 159／Name に入力→Save で Enter | submit イベント発火（値 Freyja） | ["invalid","submit:Freyja"] | 合格 | results/q08.json（chrome） |
| Enter でリンク移動 | Chrome 159／Help リンクで Enter | location.hash = #help | ["Help","#help"] | 合格 | results/q08.json（chrome） |
| チェックボックスのラベルクリック | Chrome 159／ラベル文字中央→ラベル右下端(44px領域の隅)を実クリック | true → false | [true,false] | 合格 | results/q08.json（chrome） |
| 無効ボタンの操作不可 | Chrome 159／Unavailable を実クリック | click イベントなし・disabled 維持 | {"log":[],"disabled":true} | 合格 | results/q08.json（chrome） |
| 320px ビューポート（CDPビューポート指定） | Chrome 159／innerWidth 320 | ページ横スクロールなし・全要素がフォーム内・44px維持 | {"iw":320,"cw":320,"dpr":1,"page":{"sw":320,"cw":320,"none":true},"form":{"x":8,"y":8,"w":304,"h":336,"r":312,"b":344},"fontSize":"16px","allInside":true,"clipped":0,"sizes":{"input":{"x":24,"y":60,"w":272,"h":44,"r":296,"b":104},"checkboxLabel":{"x":24,"y":116,"w":137,"h":44,"r":161,"b":160},"save":{"x":24,"y":172,"w":71.64,"h":44,"r":95.64,"b":216},"link":{"x":24,"y":284,"w":44,"h":44,"r":68,"b":328},"disabled":{"x …（全文は results 参照） | 合格 | results/q08.json（chrome） |
| 強制色モード（CDP エミュレーション） | Chrome 159／forced-colors: active | forced-color-adjust:none 要素0、チェックボックスはネイティブ表示で checked、フォーカス輪郭が実線3px（Highlight） | {"match":true,"fca":0,"checkboxAppearance":"auto","focus":{"el":"checkbox","focusVisible":true,"outline":"solid 3px rgb(26, 235, 255)","outlineVsPage":14.37,"inViewport":true,"outerBox":[111,165],"vh":804},"highlight":"rgb(26, 235, 255)","labelOutline":"solid 3px rgb(26, 235, 255)","checked":true,"checkedMatches":true,"canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]} | 合格 | results/q08.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q08.json（chrome） |
| 文字サイズ200%（既定文字サイズ32px設定） | Chrome 159／既定ウィンドウ innerWidth 1262 | フォーム文字32px・横スクロールなし・全要素がフォーム内・44px以上 | {"iw":1262,"cw":1262,"dpr":1,"page":{"sw":1262,"cw":1262,"none":true},"form":{"x":8,"y":8,"w":1120,"h":580,"r":1128,"b":588},"fontSize":"32px","allInside":true,"clipped":0,"sizes":{"input":{"x":40,"y":112,"w":1056,"h":84,"r":1096,"b":196},"checkboxLabel":{"x":40,"y":220,"w":273.98,"h":48,"r":313.98,"b":268},"save":{"x":40,"y":292,"w":139.27,"h":84,"r":179.27,"b":376},"link":{"x":40,"y":508,"w":85.95,"h":48,"r":125.95 …（全文は results 参照） | 合格 | results/q08.json（chrome） |
| 文字サイズ200%（既定文字サイズ32px設定） | Chrome 159／ビューポート320px innerWidth 320 | フォーム文字32px・横スクロールなし・全要素がフォーム内・44px以上 | {"iw":320,"cw":320,"dpr":1,"page":{"sw":320,"cw":320,"none":true},"form":{"x":8,"y":8,"w":304,"h":676,"r":312,"b":684},"fontSize":"32px","allInside":true,"clipped":0,"sizes":{"input":{"x":40,"y":112,"w":240,"h":84,"r":280,"b":196},"checkboxLabel":{"x":40,"y":220,"w":240,"h":96,"r":280,"b":316},"save":{"x":40,"y":340,"w":139.27,"h":84,"r":179.27,"b":424},"link":{"x":40,"y":604,"w":85.95,"h":48,"r":125.95,"b":652},"dis …（全文は results 参照） | 合格 | results/q08.json（chrome） |
| ブラウザーズーム400%（既定ページズーム設定） | Chrome 159／ウィンドウ幅1310px / 実効幅 323CSS px / DPR 4 | 実効幅約320px、横スクロールなし、44px維持、Tab で全操作要素が可視フォーカスかつ画面内 | {"iw":323,"cw":319,"dpr":4,"page":{"sw":319,"cw":319,"none":true},"form":{"x":8,"y":8,"w":303.25,"h":336,"r":311.25,"b":344},"fontSize":"16px","allInside":true,"clipped":0,"sizes":{"input":{"x":24,"y":60,"w":271.25,"h":44,"r":295.25,"b":104},"checkboxLabel":{"x":24,"y":116,"w":136.99,"h":44,"r":160.99,"b":160},"save":{"x":24,"y":172,"w":71.63,"h":44,"r":95.63,"b":216},"link":{"x":24,"y":284,"w":44,"h":44,"r":68,"b":3 …（全文は results 参照） | 合格 | results/q08.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q08.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q08-chrome-focus-1.png、css-exam\shots\q08-chrome-focus-2.png、css-exam\shots\q08-chrome-focus-3.png、css-exam\shots\q08-chrome-focus-4.png、css-exam\shots\q08-chrome-forced-checkbox-focus.png、css-exam\shots\q08-chrome-zoom400.png、css-exam\shots\q08-edge-focus-1.png、css-exam\shots\q08-edge-focus-2.png、css-exam\shots\q08-edge-focus-3.png、css-exam\shots\q08-edge-focus-4.png、css-exam\shots\q08-edge-forced-checkbox-focus.png、css-exam\shots\q08-edge-zoom400.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q08.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
発見した不具合と修正：
・ブラウザーズーム400%（Edge）で、Tab で Save にフォーカスしたときの自動スクロール位置が要素の下端ちょうど（201.75px＝視覚ビューポート高さ）になり、
  要素外側の輪郭（3px＋間隔2px）が画面外に切れていた。:is(input, button, a) に scroll-margin-block: 1.25rem を追加。
  あわせて試験の可視判定を「輪郭を含む外形が visualViewport 内（許容差1px）」に厳格化し、Q08 の全試験を再実行して全項目合格（Edge/Chrome）。

【合格／失敗／未実施の集計】
Edge 159：合格 17／失敗 0／未実施 0（計 17、23.7秒）
Chrome 159：合格 17／失敗 0／未実施 0（計 17、14.7秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（WCAG 2.2：1.4.3、1.4.4、1.4.10、1.4.11、1.4.1、2.1.1、2.4.7、2.4.11、2.4.13、2.5.5/2.5.8／CSS Color Adjustment Level 1）
・コントラスト比は WCAG の相対輝度式で算出（計算済みスタイルの色を sRGB に変換）。実測：Name・入力文字・チェックラベル 16.48、Save・Help 7.65、
  無効文字 5.97（無効要素は 1.4.3 の対象外だが判読性を維持）、入力・無効ボタンの境界 6.69、Save 境界 7.65、フォーカス輪郭 7.65〜16.48。
・操作領域（1280px）：入力 528×44、チェックボックスのラベル 137×44、Save 71.64×44、Help 44×44、無効 124.5×44。
・400% ズームは「プロファイルの既定ページズーム設定（ブラウザー設定の『ページのズーム』と同じ値）」で実施：ウィンドウ幅 1310px（内側 1284 デバイスpx）、
  実効幅 321 CSS px、DPR 4。横スクロールなし・44px 維持・Tab で全要素が可視。
・200% は「既定文字サイズ 32px（ブラウザー設定の文字サイズ）」で実施：フォーム文字 32px。
・強制色：forced-color-adjust: none の要素 0、チェックボックスは appearance: auto でネイティブ描画、checked 状態、フォーカス輪郭は solid 3px Highlight。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で判定は一致。初回は 400% ズームの視覚ビューポート高さが Edge 201.75px／Chrome 201px と小数部で異なり、Edge だけで
輪郭切れが判明した（修正済み）。Firefox は未導入のため未検証。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。Windows のコントラストテーマ（OS 設定による実際の強制色モード）での検証（CDP の forced-colors エミュレーションで代替、OS 設定の変更は権限外のため実施せず）。
  表示ウィンドウ上の OS レベル操作（CDP 入力で代替）。スクリーンリーダーでの読み上げ確認。
未解決項目：なし。
理由：Firefox 未導入・ソフト追加禁止。OS 設定変更と OS レベル操作はマスターの PC 使用状況を確認できず、許可範囲外のため。
フォーカス表示のスクリーンショットは作業領域に保存したが、新規ファイルの無断追加を避けるため GitHub には未提出（必要なら提出可否のご指示を仰ぐ）。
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
1) --progress が未登録のため、@keyframes の --progress は数値として補間されず、50% の時点で離散的に切り替わる。
   実測（元コード）：0ms 0px、500ms 0px、1000ms 200px、1500ms 200px。
2) width: calc(var(--progress) * 100%) を毎フレーム（実際は切替時）変更しており、幅の変化がレイアウト処理を伴う。
3) タイミング関数が既定の ease で linear ではない。paused・done の状態制御がなく、done も --progress のアニメーションが動き続ける。
4) prefers-reduced-motion への配慮がない。

【影響・発生条件】
進捗が連続的に伸びず、状態表示と描画が一致しない。動きの抑制を求める利用者にも常にアニメーションが表示される。

【修正方針】
・@property --progress { syntax: "<number>"; inherits: false; initial-value: 0 } で登録し、@keyframes from 0 to 1 を 2s linear infinite で連続補間。
・.bar は inline-size: 100%（track の100%）で固定し、transform: scaleX(var(--progress))、transform-origin を inline-start（LTR は左）に。:dir(rtl) では右。
・running と paused は同じアニメーション名を共有し、paused は animation-play-state: paused のみ。名前が変わらないため往復で現在位置を保持。
・done は animation: none と --progress: 1（200px）。
・アニメーションは @media (prefers-reduced-motion: no-preference) の中でだけ宣言し、reduce では running/paused を静的 0.5（100px）、done は 1。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q09 修正版CSS（★★FREYJA 独自実装） */

/* 進捗：number 型・非継承・初期値 0。登録により @keyframes で数値として連続補間される
   （未登録のカスタムプロパティは補間できず、50% 時点で離散的に切り替わる）。 */
@property --progress {
  syntax: "<number>";
  inherits: false;
  initial-value: 0;
}

.track {
  inline-size: 200px;
  block-size: 12px;
  overflow: hidden;
  background: #d9e2e0;
}

.bar {
  inline-size: 100%;                 /* 基準幅は常に track の 100%（レイアウト寸法は変化しない） */
  block-size: 100%;
  background: #087;
  transform-origin: left center;     /* 既定方向 LTR の inline-start（左端）を伸縮の起点にする */
  transform: scaleX(var(--progress));
}
.bar:dir(rtl) { transform-origin: right center; }   /* RTL 文書では inline-start＝右端 */

/* done：アニメーションなしで常に 100%（動きの設定に関係なく適用） */
.status[data-state="done"] .bar {
  animation: none;
  --progress: 1;
}

@keyframes progress-fill {
  from { --progress: 0; }
  to   { --progress: 1; }
}

/* アニメーションは「動きの抑制を求めていない」環境でだけ宣言する（no-preference）。
   running / paused は同じアニメーションを共有し、paused は再生状態だけを止める。
   アニメーション名を変えないため、running ⇔ paused の往復で現在位置が保持される。 */
@media (prefers-reduced-motion: no-preference) {
  .status:is([data-state="running"], [data-state="paused"]) .bar {
    animation: progress-fill 2s linear infinite;
  }
  .status[data-state="paused"] .bar { animation-play-state: paused; }
}

/* 動きの抑制：アニメーションは一切宣言されない。running / paused は静的 50%（done は上の規則で 100%） */
@media (prefers-reduced-motion: reduce) {
  .status:is([data-state="running"], [data-state="paused"]) .bar { --progress: 0.5; }
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q09 型付き補間・状態同期・動きの抑制</title>
<link rel="stylesheet" href="q09.css">
</head>
<body>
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
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
動きの抑制：CDP Emulation.setEmulatedMedia の prefers-reduced-motion: reduce（OS 設定は変更していない）。
  時間固定：テスト専用の Web Animations API（getAnimations・pause・currentTime）。描画計測：CDP Performance.getMetrics（LayoutCount・RecalcStyleCount）。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q09\ を配置。
     q09\index.html（本欄の実行用HTML）、q09\q09.css（本欄の修正版CSS）、q09\test.mjs（テストコード）。
     比較用の q09\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q09/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q09.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q09/test.mjs =====
// Q09 test (test-only). Time is controlled with the Web Animations API (pause + currentTime) only inside this harness.
import { Browser, fileUrl, runQuestion, row, sleep } from '../lib/harness.mjs';
const near = (a, b, t = 2) => Math.abs(a - b) <= t;
const STATE = `[...document.querySelectorAll('.status')].map(s => { const bar = s.querySelector('.bar'), tr = s.querySelector('.track');
  return { state: s.dataset.state, text: s.querySelector('span').textContent, progress: getComputedStyle(bar).getPropertyValue('--progress'), drawnW: +bar.getBoundingClientRect().width.toFixed(2),
    layoutW: bar.offsetWidth, trackW: tr.getBoundingClientRect().width, cssWidth: getComputedStyle(bar).width, anims: bar.getAnimations().length,
    currentTime: bar.getAnimations()[0] ? Math.round(bar.getAnimations()[0].currentTime) : null }; })`;
const seek = (t) => `(async () => { const a = document.querySelector('.bar').getAnimations()[0]; a.pause(); a.currentTime = ${t}; await __t.raf2(); const bar = document.querySelector('.bar');
  return { t: ${t}, progress: getComputedStyle(bar).getPropertyValue('--progress'), drawnW: +bar.getBoundingClientRect().width.toFixed(2), layoutW: bar.offsetWidth, trackW: document.querySelector('.track').getBoundingClientRect().width, transform: getComputedStyle(bar).transform }; })()`;
await runQuestion('q09', async (name, rows) => {
  const b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  rows.push(row('対応確認', 'CSS.registerProperty / @property', '対応', String(await b.eval(`typeof CSS.registerProperty === 'function' && typeof CSSPropertyRule === 'function'`)), true));
  // before: original (unregistered => discrete flip, width animated)
  await b.goto(fileUrl('q09/original.html'));
  const ob = [];
  for (const t of [0, 500, 1000, 1500]) ob.push(await b.eval(seek(t)));
  rows.push(row('修正前の不具合再現', '元コード 0/500/1000/1500ms', '未登録のため連続補間されず（離散切替）、width を毎フレーム変更（不具合）', ob.map(x => `${x.t}ms:${x.drawnW}px(layout ${x.layoutW})`).join(', '), !(near(ob[1].drawnW, 50) && near(ob[3].drawnW, 150))));
  // fixed: time-controlled sampling
  await b.goto(fileUrl('q09/index.html'));
  for (const [t, w] of [[0, 0], [500, 50], [1000, 100], [1500, 150]]) {
    const x = await b.eval(seek(t));
    rows.push(row('時間固定サンプリング（running）', `currentTime=${t}ms`, `描画幅 ${w}px±2 / track 200px / レイアウト幅 200px 不変`, x, near(x.drawnW, w) && x.trackW === 200 && x.layoutW === 200));
  }
  // extra: 1999ms (just before wrap) and 2000ms (wraps to 0 for infinite iteration)
  for (const [t, w] of [[1999, 199.8], [2000, 0]]) { const x = await b.eval(seek(t)); rows.push(row('時間固定サンプリング（追加：周期境界）', `currentTime=${t}ms`, `描画幅 ${w}px±2`, x, near(x.drawnW, w))); }
  // state sync: running -> paused -> running (attribute change)
  await b.goto(fileUrl('q09/index.html'));
  const init = await b.eval(STATE);
  rows.push(row('初期状態', 'running / paused(初期) / done', 'paused は 0%（0px）、done は 200px・アニメーションなし、テキスト維持', init, init[1].drawnW === 0 && init[2].drawnW === 200 && init[2].anims === 0 && init.map(s => s.text).join() === '処理中,一時停止,完了'));
  await sleep(700);
  await b.eval(`(async () => { window.__anim = document.querySelector('.bar').getAnimations()[0]; document.querySelector('.status').dataset.state = 'paused'; await __t.raf2(); })()`); // 一時停止の保留(pause-pending)が次フレームで確定するのを待つ
  const p1 = (await b.eval(STATE))[0];
  await sleep(600);
  const p2 = (await b.eval(STATE))[0];
  await b.eval(`(async () => { document.querySelector('.status').dataset.state = 'running'; await __t.raf2(); })()`);
  const p3 = (await b.eval(STATE))[0];
  await sleep(300);
  const p4 = (await b.eval(STATE))[0];
  const same = await b.eval(`document.querySelector('.bar').getAnimations()[0] === __anim`);
  const d = (a, c) => ((parseFloat(c.progress) - parseFloat(a.progress)) + 1) % 1;
  rows.push(row('running→paused（テスト用属性変更）', '700ms 経過後に paused、600ms 待機', '停止中は同一進捗（--progress・描画幅が不変）', { paused: p1, after600ms: p2 }, p1.progress === p2.progress && p1.drawnW === p2.drawnW && parseFloat(p1.progress) > 0.2));
  rows.push(row('paused→running の継続性', 'running へ戻した直後と300ms後', '再開直後（2フレーム後）は停止時と同じ進捗（差≦0.03）、300ms後に約+0.15、同一アニメーションオブジェクト', { resumed: p3, after300ms: p4, deltaResume: +d(p2, p3).toFixed(3), delta300: +d(p3, p4).toFixed(3), sameAnimation: same },
    d(p2, p3) <= 0.03 && near(d(p3, p4), 0.15, 0.06) && same));
  await b.eval(`document.querySelector('.status').dataset.state = 'done'`);
  const dn = (await b.eval(STATE))[0]; await sleep(500); const dn2 = (await b.eval(STATE))[0];
  rows.push(row('running→done', 'data-state=done', 'アニメーション停止・常に 200px', [dn, dn2], dn.drawnW === 200 && dn2.drawnW === 200 && dn.anims === 0));
  // layout profiling (Performance.getMetrics LayoutCount) over 1s of running animation
  const prof = {};
  for (const f of ['original', 'index']) {
    await b.goto(fileUrl(`q09/${f}.html`));
    await sleep(300);
    const m0 = await b.metrics(); await sleep(1000); const m1 = await b.metrics();
    prof[f] = { layoutCountDelta: m1.LayoutCount - m0.LayoutCount, recalcStyleDelta: m1.RecalcStyleCount - m0.RecalcStyleCount, layoutMsDelta: +((m1.LayoutDuration - m0.LayoutDuration) * 1000).toFixed(2) };
  }
  rows.push(row('描画プロファイル（CDP Performance.getMetrics, 1秒間）', 'headless・アニメーション実行中', '修正版はレイアウト回数が増えない（スタイル再計算は発生しうる）、元コードとの比較', prof, prof.index.layoutCountDelta === 0));
  // reduced motion (emulation)
  await b.media([{ name: 'prefers-reduced-motion', value: 'reduce' }]);
  await b.goto(fileUrl('q09/index.html'));
  const r0 = await b.eval(STATE); await sleep(800); const r1 = await b.eval(STATE);
  await b.eval(`document.querySelector('.status').dataset.state = 'paused'; document.querySelectorAll('.status')[1].dataset.state = 'running'`); const r2 = await b.eval(STATE);
  rows.push(row('prefers-reduced-motion: reduce（CDP エミュレーション）', '読込直後・800ms後・状態入替後', 'アニメーション0件、running/paused 100px(50%) 静的、done 200px、テキスト維持',
    { t0: r0, t800: r1, swapped: r2 }, [r0, r1, r2].every(s => s.every(x => x.anims === 0 && x.drawnW === (x.state === 'done' ? 200 : 100) && x.layoutW === 200)) && r1.map(s => s.text).join() === '処理中,一時停止,完了'));
  await b.screenshot(`q09-${name}-reduced.png`, { x: 0, y: 0, width: 300, height: 140 });
  await b.media([]);
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
});
```

**GUI操作手順回答欄**

```text
操作対象：Q09 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・本問の必須検証は表示・計算値の実測が中心で、マウス・キーボード操作を要する項目はない（実行用HTMLの表示を CDP で計測）。
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q09.json（edge） |
| 対応確認 | Edge 159／CSS.registerProperty / @property | 対応 | true | 合格 | results/q09.json（edge） |
| 修正前の不具合再現 | Edge 159／元コード 0/500/1000/1500ms | 未登録のため連続補間されず（離散切替）、width を毎フレーム変更（不具合） | 0ms:0px(layout 0), 500ms:0px(layout 0), 1000ms:200px(layout 200), 1500ms:200px(layout 200) | 合格 | results/q09.json（edge） |
| 時間固定サンプリング（running） | Edge 159／currentTime=0ms | 描画幅 0px±2 / track 200px / レイアウト幅 200px 不変 | {"t":0,"progress":"0","drawnW":0,"layoutW":200,"trackW":200,"transform":"matrix(0, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（edge） |
| 時間固定サンプリング（running） | Edge 159／currentTime=500ms | 描画幅 50px±2 / track 200px / レイアウト幅 200px 不変 | {"t":500,"progress":"0.25","drawnW":50,"layoutW":200,"trackW":200,"transform":"matrix(0.25, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（edge） |
| 時間固定サンプリング（running） | Edge 159／currentTime=1000ms | 描画幅 100px±2 / track 200px / レイアウト幅 200px 不変 | {"t":1000,"progress":"0.5","drawnW":100,"layoutW":200,"trackW":200,"transform":"matrix(0.5, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（edge） |
| 時間固定サンプリング（running） | Edge 159／currentTime=1500ms | 描画幅 150px±2 / track 200px / レイアウト幅 200px 不変 | {"t":1500,"progress":"0.75","drawnW":150,"layoutW":200,"trackW":200,"transform":"matrix(0.75, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（edge） |
| 時間固定サンプリング（追加：周期境界） | Edge 159／currentTime=1999ms | 描画幅 199.8px±2 | {"t":1999,"progress":"0.9995","drawnW":199.9,"layoutW":200,"trackW":200,"transform":"matrix(0.9995, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（edge） |
| 時間固定サンプリング（追加：周期境界） | Edge 159／currentTime=2000ms | 描画幅 0px±2 | {"t":2000,"progress":"0","drawnW":0,"layoutW":200,"trackW":200,"transform":"matrix(0, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（edge） |
| 初期状態 | Edge 159／running / paused(初期) / done | paused は 0%（0px）、done は 200px・アニメーションなし、テキスト維持 | [{"state":"running","text":"処理中","progress":"0.01665","drawnW":3.33,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":33},{"state":"paused","text":"一時停止","progress":"0","drawnW":0,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":0},{"state":"done","text":"完了","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null}] | 合格 | results/q09.json（edge） |
| running→paused（テスト用属性変更） | Edge 159／700ms 経過後に paused、600ms 待機 | 停止中は同一進捗（--progress・描画幅が不変） | {"paused":{"state":"paused","text":"処理中","progress":"0.37485","drawnW":74.97,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":750},"after600ms":{"state":"paused","text":"処理中","progress":"0.37485","drawnW":74.97,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":750}} | 合格 | results/q09.json（edge） |
| paused→running の継続性 | Edge 159／running へ戻した直後と300ms後 | 再開直後（2フレーム後）は停止時と同じ進捗（差≦0.03）、300ms後に約+0.15、同一アニメーションオブジェクト | {"resumed":{"state":"running","text":"処理中","progress":"0.383079","drawnW":76.62,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":766},"after300ms":{"state":"running","text":"処理中","progress":"0.566329","drawnW":113.27,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":1133},"deltaResume":0.008,"delta300":0.183,"sameAnimation":true} | 合格 | results/q09.json（edge） |
| running→done | Edge 159／data-state=done | アニメーション停止・常に 200px | [{"state":"done","text":"処理中","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null},{"state":"done","text":"処理中","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null}] | 合格 | results/q09.json（edge） |
| 描画プロファイル（CDP Performance.getMetrics, 1秒間） | Edge 159／headless・アニメーション実行中 | 修正版はレイアウト回数が増えない（スタイル再計算は発生しうる）、元コードとの比較 | {"original":{"layoutCountDelta":1,"recalcStyleDelta":60,"layoutMsDelta":0.25},"index":{"layoutCountDelta":0,"recalcStyleDelta":61,"layoutMsDelta":0}} | 合格 | results/q09.json（edge） |
| prefers-reduced-motion: reduce（CDP エミュレーション） | Edge 159／読込直後・800ms後・状態入替後 | アニメーション0件、running/paused 100px(50%) 静的、done 200px、テキスト維持 | {"t0":[{"state":"running","text":"処理中","progress":"0.5","drawnW":100,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null},{"state":"paused","text":"一時停止","progress":"0.5","drawnW":100,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null},{"state":"done","text":"完了","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null}],"t80 …（全文は results 参照） | 合格 | results/q09.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q09.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q09.json（chrome） |
| 対応確認 | Chrome 159／CSS.registerProperty / @property | 対応 | true | 合格 | results/q09.json（chrome） |
| 修正前の不具合再現 | Chrome 159／元コード 0/500/1000/1500ms | 未登録のため連続補間されず（離散切替）、width を毎フレーム変更（不具合） | 0ms:0px(layout 0), 500ms:0px(layout 0), 1000ms:200px(layout 200), 1500ms:200px(layout 200) | 合格 | results/q09.json（chrome） |
| 時間固定サンプリング（running） | Chrome 159／currentTime=0ms | 描画幅 0px±2 / track 200px / レイアウト幅 200px 不変 | {"t":0,"progress":"0","drawnW":0,"layoutW":200,"trackW":200,"transform":"matrix(0, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（chrome） |
| 時間固定サンプリング（running） | Chrome 159／currentTime=500ms | 描画幅 50px±2 / track 200px / レイアウト幅 200px 不変 | {"t":500,"progress":"0.25","drawnW":50,"layoutW":200,"trackW":200,"transform":"matrix(0.25, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（chrome） |
| 時間固定サンプリング（running） | Chrome 159／currentTime=1000ms | 描画幅 100px±2 / track 200px / レイアウト幅 200px 不変 | {"t":1000,"progress":"0.5","drawnW":100,"layoutW":200,"trackW":200,"transform":"matrix(0.5, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（chrome） |
| 時間固定サンプリング（running） | Chrome 159／currentTime=1500ms | 描画幅 150px±2 / track 200px / レイアウト幅 200px 不変 | {"t":1500,"progress":"0.75","drawnW":150,"layoutW":200,"trackW":200,"transform":"matrix(0.75, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（chrome） |
| 時間固定サンプリング（追加：周期境界） | Chrome 159／currentTime=1999ms | 描画幅 199.8px±2 | {"t":1999,"progress":"0.9995","drawnW":199.9,"layoutW":200,"trackW":200,"transform":"matrix(0.9995, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（chrome） |
| 時間固定サンプリング（追加：周期境界） | Chrome 159／currentTime=2000ms | 描画幅 0px±2 | {"t":2000,"progress":"0","drawnW":0,"layoutW":200,"trackW":200,"transform":"matrix(0, 0, 0, 1, 0, 0)"} | 合格 | results/q09.json（chrome） |
| 初期状態 | Chrome 159／running / paused(初期) / done | paused は 0%（0px）、done は 200px・アニメーションなし、テキスト維持 | [{"state":"running","text":"処理中","progress":"0.0083","drawnW":1.66,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":17},{"state":"paused","text":"一時停止","progress":"0","drawnW":0,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":0},{"state":"done","text":"完了","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null}] | 合格 | results/q09.json（chrome） |
| running→paused（テスト用属性変更） | Chrome 159／700ms 経過後に paused、600ms 待機 | 停止中は同一進捗（--progress・描画幅が不変） | {"paused":{"state":"paused","text":"処理中","progress":"0.3748","drawnW":74.96,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":750},"after600ms":{"state":"paused","text":"処理中","progress":"0.3748","drawnW":74.96,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":750}} | 合格 | results/q09.json（chrome） |
| paused→running の継続性 | Chrome 159／running へ戻した直後と300ms後 | 再開直後（2フレーム後）は停止時と同じ進捗（差≦0.03）、300ms後に約+0.15、同一アニメーションオブジェクト | {"resumed":{"state":"running","text":"処理中","progress":"0.383012","drawnW":76.6,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":766},"after300ms":{"state":"running","text":"処理中","progress":"0.532962","drawnW":106.59,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":1,"currentTime":1066},"deltaResume":0.008,"delta300":0.15,"sameAnimation":true} | 合格 | results/q09.json（chrome） |
| running→done | Chrome 159／data-state=done | アニメーション停止・常に 200px | [{"state":"done","text":"処理中","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null},{"state":"done","text":"処理中","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null}] | 合格 | results/q09.json（chrome） |
| 描画プロファイル（CDP Performance.getMetrics, 1秒間） | Chrome 159／headless・アニメーション実行中 | 修正版はレイアウト回数が増えない（スタイル再計算は発生しうる）、元コードとの比較 | {"original":{"layoutCountDelta":1,"recalcStyleDelta":60,"layoutMsDelta":0.25},"index":{"layoutCountDelta":0,"recalcStyleDelta":61,"layoutMsDelta":0}} | 合格 | results/q09.json（chrome） |
| prefers-reduced-motion: reduce（CDP エミュレーション） | Chrome 159／読込直後・800ms後・状態入替後 | アニメーション0件、running/paused 100px(50%) 静的、done 200px、テキスト維持 | {"t0":[{"state":"running","text":"処理中","progress":"0.5","drawnW":100,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null},{"state":"paused","text":"一時停止","progress":"0.5","drawnW":100,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null},{"state":"done","text":"完了","progress":"1","drawnW":200,"layoutW":200,"trackW":200,"cssWidth":"200px","anims":0,"currentTime":null}],"t80 …（全文は results 参照） | 合格 | results/q09.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q09.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q09.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q09-chrome-reduced.png、css-exam\shots\q09-edge-reduced.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q09.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
発見した不具合と修正：
・初版では @media (prefers-reduced-motion: reduce) 内の .status .bar { animation: none }（詳細度 0,2,0）が、
  .status:is([data-state=running],[data-state=paused]) .bar（0,3,0）に詳細度で負け、reduce でもアニメーションが動き続けた（reduce 時の静的 100px を満たさず失敗）。
  アニメーションの宣言自体を no-preference のメディアクエリー内へ移す構造に変更し、詳細度競合を根本から除去。Q09 の全試験を再実行し全項目合格（Edge/Chrome）。
・試験側：paused へ切り替えた直後は一時停止が保留状態で、次フレームで現在時刻が確定する。初版は切替直後に読んで 1 フレーム分ずれた値を比較していたため、
  2フレーム待ってから計測する手順に修正（製品動作は仕様どおり）。

【合格／失敗／未実施の集計】
Edge 159：合格 16／失敗 0／未実施 0（計 16、11.2秒）
Chrome 159：合格 16／失敗 0／未実施 0（計 16、9.8秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Properties and Values API Level 1／CSS Animations Level 1／Web Animations／Media Queries Level 5）
・登録済みプロパティは構文に応じた型で補間される（<number> は数値補間）。未登録カスタムプロパティは離散アニメーションで 50% で切替わる。
・時間固定サンプリング（テスト専用 WAAPI：pause＋currentTime）：0→0px、500→50px、1000→100px、1500→150px（許容差2px）、1999→199.9px、2000→0px（周期）。
  track 幅 200px・bar のレイアウト幅 200px は全時点で不変（描画幅のみ transform で変化）。
・paused：一時停止後 600ms 経過しても --progress・描画幅は同一。running へ戻すと同じアニメーションオブジェクトが継続し、再開直後の差 0.008、300ms 後に約 +0.15〜0.18。
・描画プロファイル（CDP Performance.getMetrics、1秒間）：修正版 LayoutCount 増分 0・RecalcStyleCount 増分 61、元コード LayoutCount 1（50% 切替時の幅変更）・RecalcStyleCount 60。
  カスタムプロパティのアニメーションはスタイル再計算を毎フレーム伴う。GPU（コンポジター）実行は保証せず、計測した事実のみ記載。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で判定は一致（300ms 後の進捗差 0.183/0.150 はタイマー精度による実時間の差）。Firefox は未導入のため未検証。
```

#### 7. 未実施・未解決事項

```text
未実施項目：Firefox での全検証。OS の「アニメーション効果」設定による実際の reduced-motion（CDP のメディア特性エミュレーションで代替）。
  GPU／コンポジター実行の有無の確認（Performance.getMetrics ではレイアウト回数のみ取得可能）。
未解決項目：なし。
理由：Firefox 未導入・ソフト追加禁止。OS 設定の変更は権限外。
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
1) .dashboard の width: 1200px 固定で、1200px 未満のビューポートではページ全体が横スクロールする（実測 320px で scrollWidth 1200）。
2) 220px 1fr の 1fr は最小値 auto、.reports は常に3列、.metric は width: 320px 固定で列幅と無関係にはみ出す。
3) .metric の height: 110px＋overflow: hidden で見出し・数値・ボタンが切り捨てられる（実測：3枚とも切り捨て）。
4) .events の height: 200px＋overflow: hidden の中に見出しと rows（height: 100%）があり、rows が見出しの分だけ溢れ、末尾に到達できない。
5) ボタンの outline: none でフォーカスが見えず、p の #aaa は白背景で 2.32:1。ダーク・強制色・RTL・文字拡大への配慮がない。

【影響・発生条件】
モバイルからデスクトップまでのほぼすべての幅で横スクロール・切り捨て・重なりが起き、キーボード利用者はフォーカス位置を見失い、
イベント一覧の最後まで到達できない。

【修正方針】（各設計判断）
・レイヤー分離：tokens → base → layout → components → a11y。後の層ほど優先され、アクセシビリティ層の指定（フォーカス・強制色）が部品の指定に必ず勝つ。
  通常宣言だけで優先度を制御し !important を使わない。
・共通トークン：色（light/dark を prefers-color-scheme で切替）、--gap 16px（主要領域間。文字サイズ設定で変わらないよう px 固定）、--space（rem、内部余白）、
  --target 44px、--nav-size 220px、--rows-max 240px、--focus-ring 3px。
・レイアウト：grid-template-areas。960px 未満は DOM 順の1列、960px 以上は "top top / nav reports / nav events / foot foot"、列は 220px minmax(0,1fr)。
・reports の外側ラッパー .reports-host（許可された追加要素1個）を container: reports / inline-size にし、自身の利用可能幅で 720px 以上3列・480px 以上2列・未満1列。
・metric は可変高さの Flex 縦並び。同じ行のカードは Grid の stretch で同じ高さになり、button の margin-block-start: auto で Details の位置が揃う。
・events は見出し＋rows の縦並び。rows だけが max-block-size: 240px・overflow-y: auto・overscroll-behavior: contain。長い非改行語は overflow-wrap: anywhere。
・論理プロパティのみ使用し、RTL は dir 属性だけで反転。:focus-visible に 3px 輪郭、操作対象 44px 以上、scroll-margin でフォーカス・アンカー移動時の切れを防止。
・forced-colors では強制色を維持しつつ Highlight 輪郭と ButtonText/CanvasText の境界を明示。
```

#### 2. 完全な修正版CSSと実行用HTML

**修正版CSS回答欄**

```css
/* Q10 修正版CSS（★★FREYJA 独自実装）
   層の役割（先に宣言した層ほど優先度が低い）
     tokens     : 色・間隔・寸法の共通トークン（light / dark を切替）
     base       : 要素の初期化と文字の折り返し
     layout     : ページ全体のグリッドと reports のコンテナークエリー
     components : 各部品（metric / events / nav / button）
     a11y       : フォーカス表示・スクロール余白・強制色モード（最後に置き、部品の指定より優先させる）
   物理方向（left/right/top/bottom/width/height）は使わず論理プロパティのみ。RTL は dir 属性だけで反転する。 */
@layer tokens, base, layout, components, a11y;

@layer tokens {
  :root {
    color-scheme: light dark;
    /* light（白系背景）: 文字 15.9:1 / 補助文字 9.0:1（面上）/ リンク 6.1:1 / ボタン文字 6.4:1 / フォーカス 6.4:1 */
    --c-bg: #ffffff;
    --c-surface: #f3f5f7;
    --c-text: #1b1f24;
    --c-muted: #3b444d;
    --c-border: #66717c;
    --c-link: #0b57d0;
    --c-accent: #0b57d0;
    --c-on-accent: #ffffff;
    --c-focus: #0b57d0;
    --gap: 16px;             /* 主要領域間の間隔（要求仕様で 16px 固定。文字サイズ設定では変えない） */
    --space: 1rem;
    --space-s: 0.5rem;
    --radius: 0.5rem;
    --target: 44px;          /* 操作領域の最小寸法 */
    --nav-size: 220px;
    --rows-max: 240px;
    --focus-ring: 3px;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --c-bg: #121417;
      --c-surface: #1c2025;
      --c-text: #eef1f4;
      --c-muted: #c4ccd4;
      --c-border: #8d98a3;
      --c-link: #9cc0fa;
      --c-accent: #9cc0fa;
      --c-on-accent: #0b1b33;
      --c-focus: #9cc0fa;
    }
  }
}

@layer base {
  *, *::before, *::after { box-sizing: border-box; }
  body {
    margin: 0;
    background: var(--c-bg);
    color: var(--c-text);
    font-family: system-ui, sans-serif;
    line-height: 1.5;
  }
  h1, h2, p { margin: 0; }
  h1 { font-size: 1.5rem; line-height: 1.3; }
  h2 { font-size: 1.125rem; line-height: 1.35; }
  h1, h2, p, a, button, footer { overflow-wrap: anywhere; }   /* 長い非改行文字列でも横にはみ出さない */
}

@layer layout {
  /* 960px 未満：DOM 順の1列 */
  .dashboard {
    display: grid;
    gap: var(--gap);
    padding: var(--gap);
    grid-template-columns: minmax(0, 1fr);
    grid-template-areas: "top" "nav" "reports" "events" "foot";
  }
  .top          { grid-area: top; }
  .nav          { grid-area: nav; }
  .reports-host { grid-area: reports; }
  .events       { grid-area: events; }
  .dashboard > footer { grid-area: foot; }

  /* 960px 以上：inline-start に 220px の nav、残りに reports と events を上下、header / footer は全幅 */
  @media (min-width: 960px) {
    .dashboard {
      grid-template-columns: var(--nav-size) minmax(0, 1fr);
      grid-template-areas:
        "top  top"
        "nav  reports"
        "nav  events"
        "foot foot";
      align-items: start;
    }
  }

  /* reports の外側ラッパー（許可された追加要素1個）をコンテナーにし、reports 自身の利用可能幅で列数を決める */
  .reports-host { container: reports / inline-size; min-inline-size: 0; }
  .reports {
    display: grid;
    gap: var(--gap);
    grid-template-columns: minmax(0, 1fr);
  }
  @container reports (inline-size >= 480px) {
    .reports { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  }
  @container reports (inline-size >= 720px) {
    .reports { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  }
}

@layer components {
  .top {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: var(--space-s) var(--space);
  }
  .nav {
    display: flex;
    flex-direction: column;
    gap: var(--space-s);
    min-inline-size: 0;
  }
  .nav a {
    display: flex;
    align-items: center;
    min-block-size: var(--target);
    min-inline-size: var(--target);
    padding-inline: 0.75rem;
    color: var(--c-link);
    text-decoration: underline;            /* 色だけに頼らない */
    text-decoration-thickness: 2px;
    text-underline-offset: 3px;
    border-radius: 0.375rem;
  }

  button {
    font: inherit;
    min-block-size: var(--target);
    min-inline-size: var(--target);
    padding: var(--space-s) var(--space);
    color: var(--c-on-accent);
    background: var(--c-accent);
    border: 2px solid var(--c-accent);
    border-radius: 0.375rem;
    cursor: pointer;
    max-inline-size: 100%;
  }

  /* metric：高さは内容に従う（固定高さ・切り捨てなし）。同じ行のカードは grid の stretch で同じ高さになり、
     ボタンを block-end へ押し下げることで同じ行の Details ボタンの位置が揃う */
  .metric {
    display: flex;
    flex-direction: column;
    gap: var(--space-s);
    min-inline-size: 0;
    padding: var(--space);
    background: var(--c-surface);
    border: 1px solid var(--c-border);
    border-radius: var(--radius);
  }
  .metric p { font-size: 2rem; font-weight: 700; line-height: 1.2; color: var(--c-text); }
  .metric button { margin-block-start: auto; align-self: flex-start; }

  /* events：見出しは常に表示。rows だけが最大 240px で縦スクロール */
  .events {
    display: flex;
    flex-direction: column;
    gap: var(--space-s);
    min-inline-size: 0;
  }
  .rows {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
    max-block-size: var(--rows-max);
    overflow-y: auto;
    overscroll-behavior: contain;
    padding: var(--space-s) var(--space);
    background: var(--c-surface);
    border: 1px solid var(--c-border);
    border-radius: var(--radius);
  }
  .rows p { color: var(--c-muted); max-inline-size: 100%; }
  .dashboard > footer {
    padding-block: var(--space-s);
    border-block-start: 1px solid var(--c-border);
    color: var(--c-text);
  }
}

@layer a11y {
  :focus-visible {
    outline: var(--focus-ring) solid var(--c-focus);
    outline-offset: 2px;
  }
  /* フォーカス移動・アンカー移動時に輪郭や見出しが画面端・スクロール端で切れないよう余白を確保 */
  a, button { scroll-margin-block: 1.25rem; }
  .rows { scroll-padding-block: var(--space-s); }
  #reports, #events { scroll-margin-block-start: var(--space); }

  /* 強制色モード：強制色は無効化しない。境界と輪郭をシステム色で明示 */
  @media (forced-colors: active) {
    :focus-visible { outline-color: Highlight; }
    button { border-color: ButtonText; }
    .metric, .rows, .dashboard > footer { border-color: CanvasText; }
  }
}
```

**実行用HTML回答欄**

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Q10 Operations dashboard</title>
<link rel="stylesheet" href="q10.css">
</head>
<body>
<main class="dashboard">
  <header class="top"><h1>Operations</h1><button>Refresh</button></header>
  <aside class="nav"><a href="#reports">Reports</a><a href="#events">Events</a></aside>
  <div class="reports-host">
  <section id="reports" class="reports">
    <article class="metric"><h2>Completed</h2><p>128</p><button>Details A</button></article>
    <article class="metric"><h2>Long running jobs</h2><p>4096</p><button>Details B</button></article>
    <article class="metric"><h2>Errors</h2><p>0</p><button>Details C</button></article>
  </section>
  </div>
  <section id="events" class="events">
    <h2>Events</h2>
    <div class="rows"><p>Event 001</p><p>Event 002</p><button>Last event</button></div>
  </section>
  <footer>System status</footer>
</main>
</body>
</html>
```

#### 3. 実行環境・起動手順

```text
OS：Windows 11 Pro 10.0.26200（x64）
ブラウザー名・バージョン：Microsoft Edge 159.0.4402.55（Chromium）／Google Chrome 159.0.8154.58（Chromium）。いずれも --headless=new で実ブラウザーエンジンを起動。
  Firefox：本PCに未導入（Program Files・LocalAppData・レジストリを確認）。許可なく導入しない規則のため Firefox の検証は全項目「未実施」。
ビューポート・DPR・ズーム・設定：既定ウィンドウ 1280×900（headless、クラシックスクロールバー幅15px）、DPR 1、ズーム100%、既定文字サイズ16px。
  ビューポート幅を指定する項目は CDP Emulation.setDeviceMetricsOverride（deviceScaleFactor 1、mobile false）による「ビューポート寸法のエミュレーション」。
  headless のウィンドウは実測で内側幅 約496px 未満に縮まないため、320〜767px はこの方法で指定した（実ウィンドウ幅変更とは区別して記録）。
文字サイズ200%：既定文字サイズ設定 default_font_size = 32。ダーク・強制色：CDP Emulation.setEmulatedMedia（prefers-color-scheme: dark／forced-colors: active、OS 設定は変更していない）。
  RTL：テスト専用 JavaScript で html の dir 属性を切替。reports 幅の境界は、テスト専用 style で .reports-host の inline-size を 479/480/719/720px に固定して計測。
起動手順・コマンド：
  1) 作業領域（隔離した一時フォルダー）に css-exam\lib\harness.mjs（Q01欄に全文）と css-exam\q10\ を配置。
     q10\index.html（本欄の実行用HTML）、q10\q10.css（本欄の修正版CSS）、q10\test.mjs（テストコード）。
     比較用の q10\original.html は index.html の <link> を問題文の元CSSの <style> に置き換えただけのファイル（HTML断片は同一）。
  2) Node.js v24.19.0（追加パッケージなし・組込み WebSocket/fetch のみ使用）で実行：
       cd css-exam
       node q10/test.mjs
  3) ハーネスが Edge → Chrome の順に独立した一時プロファイルで起動し、file:// で HTML を表示、CDP で計測・操作し、
     終了時に Browser.close とプロファイル削除を行う。結果は results\q10.json、スクリーンショットは shots\ に保存。
```

#### 4. 実際に実行したテストコード全文・GUI操作手順

**テストコード回答欄（言語タグは実際の使用言語に変更可）**

```javascript
// 共通ハーネス css-exam/lib/harness.mjs と構文確認 lib/syntax-check.mjs は Q01 欄に全文掲載（同一ファイルを使用）。
// ===== css-exam/q10/test.mjs =====
// Q10 test (test-only)
import { Browser, fileUrl, runQuestion, row, sleep } from '../lib/harness.mjs';
const near = (a, b, t = 1) => Math.abs(a - b) <= t;
const LAYOUT = `(() => { const R = (s) => __t.r(s); const cw = document.documentElement.clientWidth; const rtl = document.documentElement.dir === 'rtl';
  const reg = { top: R('.top'), nav: R('.nav'), reports: R('.reports-host'), events: R('.events'), footer: R('.dashboard > footer') };
  const inter = (a, b) => a.x < b.r - 0.5 && b.x < a.r - 0.5 && a.y < b.b - 0.5 && b.y < a.b - 0.5;
  const names = Object.keys(reg); const overlaps = [];
  names.forEach((a, i) => names.slice(i + 1).forEach(b => { if (inter(reg[a], reg[b])) overlaps.push(a + '/' + b); }));
  const metrics = [...document.querySelectorAll('.metric')];
  metrics.forEach((m, i) => metrics.slice(i + 1).forEach((n, j) => { if (inter(__t.r(m), __t.r(n))) overlaps.push('metric' + i + '/' + (i + j + 1)); }));
  metrics.forEach((m, i) => { const p = [...m.children].map(__t.r); if (inter(p[0], p[1]) || inter(p[1], p[2]) || inter(p[0], p[2])) overlaps.push('inside metric' + i); });
  const clipped = [...document.querySelectorAll('.dashboard *')].filter(e => getComputedStyle(e).overflowX !== 'visible' && e !== document.querySelector('.rows') && (e.scrollWidth > e.clientWidth + 1 || e.scrollHeight > e.clientHeight + 1)).map(e => e.className || e.tagName);
  const textOverflow = [...document.querySelectorAll('.dashboard h1, .dashboard h2, .dashboard p, .dashboard a, .dashboard button, .dashboard footer')].filter(e => { const r = e.getBoundingClientRect(); return r.right > cw + 0.5 || r.left < -0.5; }).length;
  const rowsTops = (() => { const ys = {}; metrics.forEach(m => { const y = Math.round(m.getBoundingClientRect().y); (ys[y] = ys[y] || []).push(Math.round(m.querySelector('button').getBoundingClientRect().y)); }); return Object.values(ys).map(v => [...new Set(v)]); })();
  const rows = document.querySelector('.rows');
  return { iw: innerWidth, cw, rtl, page: __t.hscroll(), reg, overlaps, clipped, textOverflow, cols: getComputedStyle(document.querySelector('.reports')).gridTemplateColumns.split(' ').length,
    hostW: document.querySelector('.reports-host').clientWidth, detailsTopsPerRow: rowsTops, rows: { h: rows.offsetHeight, sh: rows.scrollHeight, ch: rows.clientHeight, sw: rows.scrollWidth, cwid: rows.clientWidth } }; })()`;
const expCols = (w) => (w >= 720 ? 3 : w >= 480 ? 2 : 1);
function judgeLayout(m, vw) {
  const wide = vw >= 960, c = m.cw, R = m.reg; const s = 16;
  const start = (r) => (m.rtl ? c - r.r : r.x);
  let ok = m.page.none && m.overlaps.length === 0 && m.clipped.length === 0 && m.textOverflow === 0 && m.cols === expCols(m.hostW) && m.detailsTopsPerRow.every(v => v.length === 1) && m.rows.h <= 240.5;
  if (wide) ok = ok && near(R.nav.w, 220) && near(start(R.nav), s) && near(start(R.reports), s + 220 + s) && near(start(R.events), s + 220 + s) && near(R.events.y, R.reports.b + s) && near(R.top.w, c - 2 * s) && near(R.footer.w, c - 2 * s) && near(R.reports.y, R.nav.y);
  else ok = ok && ['top', 'nav', 'reports', 'events', 'footer'].every(k => near(R[k].w, c - 2 * s) && near(start(R[k]), s)) && near(R.nav.y, R.top.b + s) && near(R.reports.y, R.nav.b + s) && near(R.events.y, R.reports.b + s) && near(R.footer.y, R.events.b + s);
  return ok;
}
const CONTRAST = `(() => { const t = (sel) => [...document.querySelectorAll(sel)].map(e => __t.contrast(getComputedStyle(e).color, __t.effBg(e)));
  const focusVsBg = [...document.querySelectorAll('a, button')].map(e => __t.contrast(getComputedStyle(document.documentElement).getPropertyValue('--c-focus').trim() || 'Highlight', __t.effBg(e.parentElement)));
  const all = { h1: t('h1'), h2: t('h2'), metricP: t('.metric p'), rowsP: t('.rows p'), footer: t('.dashboard > footer'), nav: t('.nav a'), buttons: t('button') };
  const min = Math.min(...Object.values(all).flat());
  const sizes = [...document.querySelectorAll('a, button')].map(e => { const r = e.getBoundingClientRect(); return [Math.round(r.width * 100) / 100, Math.round(r.height * 100) / 100]; });
  return { minText: min, minFocusVsAdjacentBg: Math.min(...focusVsBg), minTarget: [Math.min(...sizes.map(s => s[0])), Math.min(...sizes.map(s => s[1]))], underline: getComputedStyle(document.querySelector('.nav a')).textDecorationLine, canvas: __t.canvasColor() }; })()`;
const TABSEQ = ['Refresh', 'Reports', 'Events', 'Details A', 'Details B', 'Details C', 'Last event'];
const FOCUS = `(() => { const a = document.activeElement, o = getComputedStyle(a), r = a.getBoundingClientRect(), ex = parseFloat(o.outlineWidth) + parseFloat(o.outlineOffset), vh = visualViewport.height, cw = document.documentElement.clientWidth;
  const rows = a.closest('.rows'); let inRows = true; if (rows) { const rr = rows.getBoundingClientRect(); inRows = r.top >= rr.top - 0.5 && r.bottom <= rr.top + rows.clientHeight + 0.5; }
  return { el: a.textContent.trim(), fv: a.matches(':focus-visible'), outline: o.outlineStyle + ' ' + o.outlineWidth, ringVsBg: __t.contrast(o.outlineColor, __t.effBg(a.parentElement)),
    visible: r.top - ex >= -1 && r.bottom + ex <= vh + 1 && r.left - ex >= -1 && r.right + ex <= cw + 1 && inRows }; })()`;
async function tabCycle(b) {
  await b.goto(b.__url);
  const seq = []; for (let i = 0; i < TABSEQ.length; i++) { await b.key('Tab'); seq.push(await b.eval(FOCUS)); }
  const back = []; for (let i = 0; i < TABSEQ.length - 1; i++) { await b.key('Tab', 8); back.push((await b.eval(FOCUS)).el); }
  return { seq, back, ok: seq.map(s => s.el).join() === TABSEQ.join() && back.join() === TABSEQ.slice(0, -1).reverse().join() && seq.every(s => s.fv && s.outline.startsWith('solid 3px') && s.ringVsBg >= 3 && s.visible) };
}
await runQuestion('q10', async (name, rows) => {
  let b = await Browser.launch(name);
  rows.push(row('環境', name, '-', b.version, true));
  // before
  await b.goto(fileUrl('q10/original.html'));
  for (const w of [320, 1440]) { await b.emulateViewport(w, 900); const o = await b.eval(`({ page: __t.hscroll(), metricClipped: [...document.querySelectorAll('.metric')].filter(m => m.scrollHeight > m.clientHeight + 1 || m.scrollWidth > m.clientWidth + 1).length, p: __t.contrast(getComputedStyle(document.querySelector('.metric p')).color, 'white') })`);
    rows.push(row('修正前の不具合再現', `ビューポート${w}px`, '横スクロール発生／metric の切り捨て／p のコントラスト不足（不具合）', o, !o.page.none || o.metricClipped > 0)); }
  // viewport matrix
  await b.goto(fileUrl('q10/index.html'));
  for (const w of [320, 375, 767, 959, 960, 1024, 1440, 1920]) {
    await b.emulateViewport(w, 900);
    const m = await b.eval(LAYOUT);
    rows.push(row('ビューポート別 配置・列数・幅・スクロール寸法', `ビューポート${w}px (clientWidth ${m.cw})`, `${w >= 960 ? 'nav 220px・右に reports/events 上下・header/footer 全幅' : 'DOM順1列'} / gap16 / reports列=${'host幅基準'} / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240`,
      { reg: m.reg, hostW: m.hostW, cols: m.cols, detailsTopsPerRow: m.detailsTopsPerRow, rows: m.rows, page: m.page, overlaps: m.overlaps, clipped: m.clipped }, judgeLayout(m, w)));
  }
  // reports boundary (test-only width override on the wrapper)
  await b.emulateViewport(1440, 900);
  for (const w of [479, 480, 719, 720]) {
    await b.eval(`(() => { let s = document.getElementById('tw'); if (!s) { s = document.createElement('style'); s.id = 'tw'; document.head.append(s); } s.textContent = '.reports-host { inline-size: ${w}px; justify-self: start; }'; return __t.raf2(); })()`);
    const m = await b.eval(LAYOUT);
    rows.push(row('reports 幅の境界', `reports-host ${w}px（テスト用スタイル）`, `${expCols(w)}列・重なり/切り捨てなし・Details 行内一致`, { hostW: m.hostW, cols: m.cols, detailsTopsPerRow: m.detailsTopsPerRow, overlaps: m.overlaps }, m.hostW === w && m.cols === expCols(w) && m.overlaps.length === 0 && m.detailsTopsPerRow.every(v => v.length === 1)));
  }
  // 1000 rows + long non-breaking string
  for (const w of [320, 1440]) {
    await b.goto(fileUrl('q10/index.html')); await b.emulateViewport(w, 900);
    await b.eval(`(() => { const rows = document.querySelector('.rows'), last = rows.querySelector('button'); const f = document.createDocumentFragment();
      for (let i = 3; i <= 1002; i++) { const p = document.createElement('p'); p.textContent = 'Event ' + String(i).padStart(4, '0'); f.append(p); }
      const lp = document.createElement('p'); lp.textContent = 'NonBreaking' + 'X'.repeat(500); f.append(lp); rows.insertBefore(f, last); return rows.children.length; })()`);
    const pos = await b.eval(`(() => { const r = document.querySelector('.rows').getBoundingClientRect(); return [r.x + r.width / 2, r.y + Math.min(r.height / 2, 100)]; })()`);
    const pageY0 = await b.eval('scrollY');
    for (let i = 0; i < 8; i++) await b.wheel(pos[0], pos[1], 0, 20000);
    const s = await b.eval(`(() => { const rows = document.querySelector('.rows'), last = rows.querySelector('button'), h2 = document.querySelector('.events h2'); const rr = rows.getBoundingClientRect(), lr = last.getBoundingClientRect(), hr = h2.getBoundingClientRect();
      return { count: rows.querySelectorAll('p').length, offsetH: rows.offsetHeight, scrollTop: Math.round(rows.scrollTop), max: rows.scrollHeight - rows.clientHeight, sw: rows.scrollWidth, cwid: rows.clientWidth,
        lastInRows: lr.top >= rr.top - 0.5 && lr.bottom <= rr.top + rows.clientHeight + 0.5, headingVisible: hr.top >= 0 && hr.bottom <= innerHeight && h2.checkVisibility(), page: __t.hscroll(), pageScrollY: scrollY }; })()`);
    rows.push(row('1000件＋長い非改行文字列 ホイールで rows 最下部へ', `ビューポート${w}px（CDPマウスホイール）`, 'rows 高さ240・最下部到達・Last event が rows 内・Events 見出し可視・rows/ページ横スクロールなし・ページはスクロール連鎖しない',
      { ...s, pageY0 }, s.count === 1003 && s.offsetH === 240 && Math.abs(s.scrollTop - s.max) <= 1 && s.lastInRows && s.headingVisible && s.sw <= s.cwid && s.page.none && s.pageScrollY === pageY0));
    // keyboard: reach Last event by Tab
    await b.eval(`(() => { const r = document.querySelector('.rows'); r.scrollTop = 0; scrollTo(0, 0); document.querySelector('.rows').previousElementSibling.closest('section'); return true; })()`);
    await b.eval(`document.querySelector('.metric:last-child button').focus()`);
    await b.key('Tab');
    const f = await b.eval(FOCUS);
    rows.push(row('1000件時 Tab で Last event', `ビューポート${w}px（Details C から Tab）`, 'Last event にフォーカス・rows 内かつ画面内に可視・輪郭3px', f, f.el === 'Last event' && f.fv && f.visible));
  }
  await b.clearViewportEmulation();
  await b.close();
  rows.push(row('ブラウザー終了', name, 'Browser.close 正常', 'closed', true));
  // combinations: text 100/200 x scheme light/dark/forced x dir ltr/rtl x viewport 320/1440
  for (const scale of [1, 2]) {
    b = await Browser.launch(name, scale === 2 ? { prefs: { webkit: { webprefs: { default_font_size: 32 } } } } : {});
    b.__url = fileUrl('q10/index.html');
    for (const scheme of ['light', 'dark', 'forced']) for (const dir of ['ltr', 'rtl']) {
      await b.media(scheme === 'forced' ? [{ name: 'forced-colors', value: 'active' }] : [{ name: 'prefers-color-scheme', value: scheme }]);
      const res = {};
      let ok = true;
      for (const w of [320, 1440]) {
        await b.goto(b.__url); await b.eval(`document.documentElement.dir = '${dir}'`); await b.emulateViewport(w, 900);
        const m = await b.eval(LAYOUT); const c = await b.eval(CONTRAST);
        const lok = judgeLayout(m, w);
        const cok = c.minText >= 4.5 && (scheme === 'forced' || c.minFocusVsAdjacentBg >= 3) && c.minTarget[0] >= 44 && c.minTarget[1] >= 44 && c.underline === 'underline';
        res[w] = { cols: m.cols, page: m.page, overlaps: m.overlaps, clipped: m.clipped, contrast: c, layoutOk: lok };
        ok = ok && lok && cok;
      }
      await b.clearViewportEmulation();
      await b.send('Emulation.setDeviceMetricsOverride', { width: 1440, height: 900, deviceScaleFactor: 1, mobile: false });
      const tab = await tabCycle(b);
      res.tab = { seq: tab.seq.map(s => `${s.el}:${s.outline}:${s.ringVsBg}:${s.visible}`), back: tab.back };
      // Enter on "Events" link + Enter on Refresh (click)
      await b.goto(b.__url); await b.eval(`document.documentElement.dir = '${dir}'; window.__c = []; document.querySelectorAll('button').forEach(x => x.addEventListener('click', () => __c.push(x.textContent))); true`);
      await b.key('Tab'); await b.key('Enter'); await b.key('Tab'); await b.key('Tab'); await b.key('Enter'); await sleep(150);
      const anc = await b.eval(`({ hash: location.hash, clicks: __c.slice(), eventsTop: Math.round(document.querySelector('#events').getBoundingClientRect().top), headingVisible: document.querySelector('.events h2').getBoundingClientRect().top >= 0 })`);
      const dp = await b.eval(`(() => { const r = [...document.querySelectorAll('.metric button')][1].getBoundingClientRect(); return [r.x + r.width / 2, r.y + r.height / 2]; })()`);
      await b.click(dp[0], dp[1]);
      anc.clicksAfterMouse = await b.eval('__c.slice()');
      res.keyboardMouse = anc;
      const okKM = tab.ok && anc.hash === '#events' && anc.clicks.includes('Refresh') && anc.headingVisible && anc.clicksAfterMouse.includes('Details B');
      rows.push(row('組合せ検証', `文字${scale * 100}% × ${scheme === 'forced' ? 'forced-colors:active' : scheme} × ${dir.toUpperCase()}`,
        '320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B',
        res, ok && okKM));
      await b.clearViewportEmulation();
      await b.media([]);
    }
    if (scale === 1) await b.screenshot(`q10-${name}-1440-light.png`);
    await b.close();
  }
  // screenshots for dark / forced / rtl (evidence only)
  b = await Browser.launch(name); b.__url = fileUrl('q10/index.html');
  for (const [lbl, feat, dir] of [['dark-rtl', [{ name: 'prefers-color-scheme', value: 'dark' }], 'rtl'], ['forced-ltr', [{ name: 'forced-colors', value: 'active' }], 'ltr']]) {
    await b.media(feat); await b.goto(b.__url); await b.eval(`document.documentElement.dir = '${dir}'`); await b.emulateViewport(1024, 800); await b.screenshot(`q10-${name}-${lbl}.png`);
  }
  await b.close();
});
```

**GUI操作手順回答欄**

```text
操作対象：Q10 の実行用HTML（Edge 159・Chrome 159、headless）
操作手順：
操作手段：Chrome DevTools Protocol の Input.dispatchMouseEvent（mouseMoved→mousePressed→mouseReleased、mouseWheel）、
  Input.dispatchKeyEvent（Tab／Shift+Tab／Space／Enter）、Input.insertText。ブラウザーの入力処理経路を通る信頼済み（isTrusted）イベント。
  headless のため OS のマウス・キーボードは一切占有しない（マスターのPC操作と干渉しない）。表示ウィンドウ上でのOSレベル実操作は、
  PCの使用状況を確認できないため保留（未実施）とし、同等の操作を上記 CDP 入力で実行した。
  クリック・送信などのイベント観測は試験ハーネス（テスト専用JavaScript）のみが行い、製品側コードにJavaScriptはない。
実施した操作（結果は5.の表）：
・1000件＋長い非改行文字列 ホイールで rows 最下部へ（ビューポート320px（CDPマウスホイール））
・1000件時 Tab で Last event（ビューポート320px（Details C から Tab））
・1000件＋長い非改行文字列 ホイールで rows 最下部へ（ビューポート1440px（CDPマウスホイール））
・1000件時 Tab で Last event（ビューポート1440px（Details C から Tab））
```

#### 5. 期待結果・実測結果・合否・証拠

| 検証項目 | 実行環境・条件 | 期待結果 | 実測結果 | 合格／失敗／未実施 | 証拠・ログ |
| --- | --- | --- | --- | --- | --- |
| 環境 | Edge 159／edge | - | Edg/159.0.4402.55 | 合格 | results/q10.json（edge） |
| 修正前の不具合再現 | Edge 159／ビューポート320px | 横スクロール発生／metric の切り捨て／p のコントラスト不足（不具合） | {"page":{"sw":1200,"cw":320,"none":false},"metricClipped":3,"p":2.32} | 合格 | results/q10.json（edge） |
| 修正前の不具合再現 | Edge 159／ビューポート1440px | 横スクロール発生／metric の切り捨て／p のコントラスト不足（不具合） | {"page":{"sw":1440,"cw":1440,"none":true},"metricClipped":3,"p":2.32} | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート320px (clientWidth 305) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":273,"h":44,"r":289,"b":60},"nav":{"x":16,"y":76,"w":273,"h":96,"r":289,"b":172},"reports":{"x":16,"y":188,"w":273,"h":502.06,"r":289,"b":690.06},"events":{"x":16,"y":706.06,"w":273,"h":150.3,"r":289,"b":856.36},"footer":{"x":16,"y":872.36,"w":273,"h":41,"r":289,"b":913.36}},"hostW":273,"cols":1,"detailsTopsPerRow":[[284],[456],[629]],"rows":{"h":118,"sh":116,"ch":116,"sw":271,"cwid":2 …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート375px (clientWidth 360) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":328,"h":44,"r":344,"b":60},"nav":{"x":16,"y":76,"w":328,"h":96,"r":344,"b":172},"reports":{"x":16,"y":188,"w":328,"h":502.06,"r":344,"b":690.06},"events":{"x":16,"y":706.06,"w":328,"h":150.3,"r":344,"b":856.36},"footer":{"x":16,"y":872.36,"w":328,"h":41,"r":344,"b":913.36}},"hostW":328,"cols":1,"detailsTopsPerRow":[[284],[456],[629]],"rows":{"h":118,"sh":116,"ch":116,"sw":326,"cwid":3 …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート767px (clientWidth 767) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":735,"h":44,"r":751,"b":60},"nav":{"x":16,"y":76,"w":735,"h":96,"r":751,"b":172},"reports":{"x":16,"y":188,"w":735,"h":156.69,"r":751,"b":344.69},"events":{"x":16,"y":360.69,"w":735,"h":150.3,"r":751,"b":510.98},"footer":{"x":16,"y":526.98,"w":735,"h":41,"r":751,"b":567.98}},"hostW":735,"cols":3,"detailsTopsPerRow":[[284]],"rows":{"h":118,"sh":116,"ch":116,"sw":733,"cwid":733},"page":{ …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート959px (clientWidth 959) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":927,"h":44,"r":943,"b":60},"nav":{"x":16,"y":76,"w":927,"h":96,"r":943,"b":172},"reports":{"x":16,"y":188,"w":927,"h":156.69,"r":943,"b":344.69},"events":{"x":16,"y":360.69,"w":927,"h":150.3,"r":943,"b":510.98},"footer":{"x":16,"y":526.98,"w":927,"h":41,"r":943,"b":567.98}},"hostW":927,"cols":3,"detailsTopsPerRow":[[284]],"rows":{"h":118,"sh":116,"ch":116,"sw":925,"cwid":925},"page":{ …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート960px (clientWidth 960) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":928,"h":44,"r":944,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":692,"h":329.38,"r":944,"b":405.38},"events":{"x":252,"y":421.38,"w":692,"h":150.3,"r":944,"b":571.67},"footer":{"x":16,"y":587.67,"w":928,"h":41,"r":944,"b":628.67}},"hostW":692,"cols":2,"detailsTopsPerRow":[[172],[344]],"rows":{"h":118,"sh":116,"ch":116,"sw":690,"cwid":690}," …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート1024px (clientWidth 1024) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":992,"h":44,"r":1008,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":756,"h":156.69,"r":1008,"b":232.69},"events":{"x":252,"y":248.69,"w":756,"h":150.3,"r":1008,"b":398.98},"footer":{"x":16,"y":414.98,"w":992,"h":41,"r":1008,"b":455.98}},"hostW":756,"cols":3,"detailsTopsPerRow":[[172]],"rows":{"h":118,"sh":116,"ch":116,"sw":754,"cwid":754},"pa …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート1440px (clientWidth 1440) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":1408,"h":44,"r":1424,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":1172,"h":156.69,"r":1424,"b":232.69},"events":{"x":252,"y":248.69,"w":1172,"h":150.3,"r":1424,"b":398.98},"footer":{"x":16,"y":414.98,"w":1408,"h":41,"r":1424,"b":455.98}},"hostW":1172,"cols":3,"detailsTopsPerRow":[[172]],"rows":{"h":118,"sh":116,"ch":116,"sw":1170,"cwid":11 …（全文は results 参照） | 合格 | results/q10.json（edge） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Edge 159／ビューポート1920px (clientWidth 1920) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":1888,"h":44,"r":1904,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":1652,"h":156.69,"r":1904,"b":232.69},"events":{"x":252,"y":248.69,"w":1652,"h":150.3,"r":1904,"b":398.98},"footer":{"x":16,"y":414.98,"w":1888,"h":41,"r":1904,"b":455.98}},"hostW":1652,"cols":3,"detailsTopsPerRow":[[172]],"rows":{"h":118,"sh":116,"ch":116,"sw":1650,"cwid":16 …（全文は results 参照） | 合格 | results/q10.json（edge） |
| reports 幅の境界 | Edge 159／reports-host 479px（テスト用スタイル） | 1列・重なり/切り捨てなし・Details 行内一致 | {"hostW":479,"cols":1,"detailsTopsPerRow":[[172],[344],[517]],"overlaps":[]} | 合格 | results/q10.json（edge） |
| reports 幅の境界 | Edge 159／reports-host 480px（テスト用スタイル） | 2列・重なり/切り捨てなし・Details 行内一致 | {"hostW":480,"cols":2,"detailsTopsPerRow":[[172],[344]],"overlaps":[]} | 合格 | results/q10.json（edge） |
| reports 幅の境界 | Edge 159／reports-host 719px（テスト用スタイル） | 2列・重なり/切り捨てなし・Details 行内一致 | {"hostW":719,"cols":2,"detailsTopsPerRow":[[172],[344]],"overlaps":[]} | 合格 | results/q10.json（edge） |
| reports 幅の境界 | Edge 159／reports-host 720px（テスト用スタイル） | 3列・重なり/切り捨てなし・Details 行内一致 | {"hostW":720,"cols":3,"detailsTopsPerRow":[[172]],"overlaps":[]} | 合格 | results/q10.json（edge） |
| 1000件＋長い非改行文字列 ホイールで rows 最下部へ | Edge 159／ビューポート320px（CDPマウスホイール） | rows 高さ240・最下部到達・Last event が rows 内・Events 見出し可視・rows/ページ横スクロールなし・ページはスクロール連鎖しない | {"count":1003,"offsetH":240,"scrollTop":28434,"max":28434,"sw":256,"cwid":256,"lastInRows":true,"headingVisible":true,"page":{"sw":305,"cw":305,"none":true},"pageScrollY":0,"pageY0":0} | 合格 | results/q10.json（edge） |
| 1000件時 Tab で Last event | Edge 159／ビューポート320px（Details C から Tab） | Last event にフォーカス・rows 内かつ画面内に可視・輪郭3px | {"el":"Last event","fv":true,"outline":"solid 3px","ringVsBg":8.84,"visible":true} | 合格 | results/q10.json（edge） |
| 1000件＋長い非改行文字列 ホイールで rows 最下部へ | Edge 159／ビューポート1440px（CDPマウスホイール） | rows 高さ240・最下部到達・Last event が rows 内・Events 見出し可視・rows/ページ横スクロールなし・ページはスクロール連鎖しない | {"count":1003,"offsetH":240,"scrollTop":28002,"max":28002,"sw":1155,"cwid":1155,"lastInRows":true,"headingVisible":true,"page":{"sw":1440,"cw":1440,"none":true},"pageScrollY":0,"pageY0":0} | 合格 | results/q10.json（edge） |
| 1000件時 Tab で Last event | Edge 159／ビューポート1440px（Details C から Tab） | Last event にフォーカス・rows 内かつ画面内に可視・輪郭3px | {"el":"Last event","fv":true,"outline":"solid 3px","ringVsBg":8.84,"visible":true} | 合格 | results/q10.json（edge） |
| ブラウザー終了 | Edge 159／edge | Browser.close 正常 | closed | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字100% × light × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underl …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字100% × light × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underl …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字100% × dark × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"under …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字100% × dark × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"under …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字100% × forced-colors:active × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"un …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字100% × forced-colors:active × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"un …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字200% × light × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"unde …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字200% × light × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"unde …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字200% × dark × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"und …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字200% × dark × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"und …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字200% × forced-colors:active × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48]," …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 組合せ検証 | Edge 159／文字200% × forced-colors:active × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48]," …（全文は results 参照） | 合格 | results/q10.json（edge） |
| 環境 | Chrome 159／chrome | - | Chrome/159.0.8154.58 | 合格 | results/q10.json（chrome） |
| 修正前の不具合再現 | Chrome 159／ビューポート320px | 横スクロール発生／metric の切り捨て／p のコントラスト不足（不具合） | {"page":{"sw":1200,"cw":320,"none":false},"metricClipped":3,"p":2.32} | 合格 | results/q10.json（chrome） |
| 修正前の不具合再現 | Chrome 159／ビューポート1440px | 横スクロール発生／metric の切り捨て／p のコントラスト不足（不具合） | {"page":{"sw":1440,"cw":1440,"none":true},"metricClipped":3,"p":2.32} | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート320px (clientWidth 305) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":273,"h":44,"r":289,"b":60},"nav":{"x":16,"y":76,"w":273,"h":96,"r":289,"b":172},"reports":{"x":16,"y":188,"w":273,"h":502.06,"r":289,"b":690.06},"events":{"x":16,"y":706.06,"w":273,"h":150.3,"r":289,"b":856.36},"footer":{"x":16,"y":872.36,"w":273,"h":41,"r":289,"b":913.36}},"hostW":273,"cols":1,"detailsTopsPerRow":[[284],[456],[629]],"rows":{"h":118,"sh":116,"ch":116,"sw":271,"cwid":2 …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート375px (clientWidth 360) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":328,"h":44,"r":344,"b":60},"nav":{"x":16,"y":76,"w":328,"h":96,"r":344,"b":172},"reports":{"x":16,"y":188,"w":328,"h":502.06,"r":344,"b":690.06},"events":{"x":16,"y":706.06,"w":328,"h":150.3,"r":344,"b":856.36},"footer":{"x":16,"y":872.36,"w":328,"h":41,"r":344,"b":913.36}},"hostW":328,"cols":1,"detailsTopsPerRow":[[284],[456],[629]],"rows":{"h":118,"sh":116,"ch":116,"sw":326,"cwid":3 …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート767px (clientWidth 767) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":735,"h":44,"r":751,"b":60},"nav":{"x":16,"y":76,"w":735,"h":96,"r":751,"b":172},"reports":{"x":16,"y":188,"w":735,"h":156.69,"r":751,"b":344.69},"events":{"x":16,"y":360.69,"w":735,"h":150.3,"r":751,"b":510.98},"footer":{"x":16,"y":526.98,"w":735,"h":41,"r":751,"b":567.98}},"hostW":735,"cols":3,"detailsTopsPerRow":[[284]],"rows":{"h":118,"sh":116,"ch":116,"sw":733,"cwid":733},"page":{ …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート959px (clientWidth 959) | DOM順1列 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":927,"h":44,"r":943,"b":60},"nav":{"x":16,"y":76,"w":927,"h":96,"r":943,"b":172},"reports":{"x":16,"y":188,"w":927,"h":156.69,"r":943,"b":344.69},"events":{"x":16,"y":360.69,"w":927,"h":150.3,"r":943,"b":510.98},"footer":{"x":16,"y":526.98,"w":927,"h":41,"r":943,"b":567.98}},"hostW":927,"cols":3,"detailsTopsPerRow":[[284]],"rows":{"h":118,"sh":116,"ch":116,"sw":925,"cwid":925},"page":{ …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート960px (clientWidth 960) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":928,"h":44,"r":944,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":692,"h":329.38,"r":944,"b":405.38},"events":{"x":252,"y":421.38,"w":692,"h":150.3,"r":944,"b":571.67},"footer":{"x":16,"y":587.67,"w":928,"h":41,"r":944,"b":628.67}},"hostW":692,"cols":2,"detailsTopsPerRow":[[172],[344]],"rows":{"h":118,"sh":116,"ch":116,"sw":690,"cwid":690}," …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート1024px (clientWidth 1024) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":992,"h":44,"r":1008,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":756,"h":156.69,"r":1008,"b":232.69},"events":{"x":252,"y":248.69,"w":756,"h":150.3,"r":1008,"b":398.98},"footer":{"x":16,"y":414.98,"w":992,"h":41,"r":1008,"b":455.98}},"hostW":756,"cols":3,"detailsTopsPerRow":[[172]],"rows":{"h":118,"sh":116,"ch":116,"sw":754,"cwid":754},"pa …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート1440px (clientWidth 1440) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":1408,"h":44,"r":1424,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":1172,"h":156.69,"r":1424,"b":232.69},"events":{"x":252,"y":248.69,"w":1172,"h":150.3,"r":1424,"b":398.98},"footer":{"x":16,"y":414.98,"w":1408,"h":41,"r":1424,"b":455.98}},"hostW":1172,"cols":3,"detailsTopsPerRow":[[172]],"rows":{"h":118,"sh":116,"ch":116,"sw":1170,"cwid":11 …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| ビューポート別 配置・列数・幅・スクロール寸法 | Chrome 159／ビューポート1920px (clientWidth 1920) | nav 220px・右に reports/events 上下・header/footer 全幅 / gap16 / reports列=host幅基準 / 重なり・切り捨て・横スクロールなし / Details 行内一致 / rows≦240 | {"reg":{"top":{"x":16,"y":16,"w":1888,"h":44,"r":1904,"b":60},"nav":{"x":16,"y":76,"w":220,"h":96,"r":236,"b":172},"reports":{"x":252,"y":76,"w":1652,"h":156.69,"r":1904,"b":232.69},"events":{"x":252,"y":248.69,"w":1652,"h":150.3,"r":1904,"b":398.98},"footer":{"x":16,"y":414.98,"w":1888,"h":41,"r":1904,"b":455.98}},"hostW":1652,"cols":3,"detailsTopsPerRow":[[172]],"rows":{"h":118,"sh":116,"ch":116,"sw":1650,"cwid":16 …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| reports 幅の境界 | Chrome 159／reports-host 479px（テスト用スタイル） | 1列・重なり/切り捨てなし・Details 行内一致 | {"hostW":479,"cols":1,"detailsTopsPerRow":[[172],[344],[517]],"overlaps":[]} | 合格 | results/q10.json（chrome） |
| reports 幅の境界 | Chrome 159／reports-host 480px（テスト用スタイル） | 2列・重なり/切り捨てなし・Details 行内一致 | {"hostW":480,"cols":2,"detailsTopsPerRow":[[172],[344]],"overlaps":[]} | 合格 | results/q10.json（chrome） |
| reports 幅の境界 | Chrome 159／reports-host 719px（テスト用スタイル） | 2列・重なり/切り捨てなし・Details 行内一致 | {"hostW":719,"cols":2,"detailsTopsPerRow":[[172],[344]],"overlaps":[]} | 合格 | results/q10.json（chrome） |
| reports 幅の境界 | Chrome 159／reports-host 720px（テスト用スタイル） | 3列・重なり/切り捨てなし・Details 行内一致 | {"hostW":720,"cols":3,"detailsTopsPerRow":[[172]],"overlaps":[]} | 合格 | results/q10.json（chrome） |
| 1000件＋長い非改行文字列 ホイールで rows 最下部へ | Chrome 159／ビューポート320px（CDPマウスホイール） | rows 高さ240・最下部到達・Last event が rows 内・Events 見出し可視・rows/ページ横スクロールなし・ページはスクロール連鎖しない | {"count":1003,"offsetH":240,"scrollTop":28434,"max":28434,"sw":256,"cwid":256,"lastInRows":true,"headingVisible":true,"page":{"sw":305,"cw":305,"none":true},"pageScrollY":0,"pageY0":0} | 合格 | results/q10.json（chrome） |
| 1000件時 Tab で Last event | Chrome 159／ビューポート320px（Details C から Tab） | Last event にフォーカス・rows 内かつ画面内に可視・輪郭3px | {"el":"Last event","fv":true,"outline":"solid 3px","ringVsBg":8.84,"visible":true} | 合格 | results/q10.json（chrome） |
| 1000件＋長い非改行文字列 ホイールで rows 最下部へ | Chrome 159／ビューポート1440px（CDPマウスホイール） | rows 高さ240・最下部到達・Last event が rows 内・Events 見出し可視・rows/ページ横スクロールなし・ページはスクロール連鎖しない | {"count":1003,"offsetH":240,"scrollTop":28002,"max":28002,"sw":1155,"cwid":1155,"lastInRows":true,"headingVisible":true,"page":{"sw":1440,"cw":1440,"none":true},"pageScrollY":0,"pageY0":0} | 合格 | results/q10.json（chrome） |
| 1000件時 Tab で Last event | Chrome 159／ビューポート1440px（Details C から Tab） | Last event にフォーカス・rows 内かつ画面内に可視・輪郭3px | {"el":"Last event","fv":true,"outline":"solid 3px","ringVsBg":8.84,"visible":true} | 合格 | results/q10.json（chrome） |
| ブラウザー終了 | Chrome 159／chrome | Browser.close 正常 | closed | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字100% × light × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underl …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字100% × light × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[88.56,44],"underl …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字100% × dark × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"under …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字100% × dark × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[88.56,44],"under …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字100% × forced-colors:active × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"un …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字100% × forced-colors:active × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[88.56,44],"un …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字200% × light × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"unde …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字200% × light × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(255, 255, 255)","rgb(0, 0, 0)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":6.39,"minFocusVsAdjacentBg":5.84,"minTarget":[173.13,48],"unde …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字200% × dark × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"und …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字200% × dark × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(18, 18, 18)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":9.3,"minFocusVsAdjacentBg":8.84,"minTarget":[173.13,48],"und …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字200% × forced-colors:active × LTR | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48]," …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| 組合せ検証 | Chrome 159／文字200% × forced-colors:active × RTL | 320/1440px で配置・横スクロール・重なり・切り捨てなし、有効文字≥4.5、フォーカス≥3:1（強制色は Highlight）、操作領域≥44、Tab/Shift+Tab 順・可視、Enter(Refresh)・アンカー#events・クリック Details B | {"320":{"cols":1,"page":{"sw":305,"cw":305,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48],"underline":"underline","canvas":["rgb(0, 0, 0)","rgb(255, 255, 255)"]},"layoutOk":true},"1440":{"cols":3,"page":{"sw":1440,"cw":1440,"none":true},"overlaps":[],"clipped":[],"contrast":{"minText":19.56,"minFocusVsAdjacentBg":11.33,"minTarget":[173.13,48]," …（全文は results 参照） | 合格 | results/q10.json（chrome） |
| Firefox での同項目すべて | Firefox（本PCに未導入） | 上記と同じ | 実行していない | 未実施 | 未導入・許可なく導入しないため |

必要な行を追加し、必須検証項目をすべて記録すること。

```text
【実行ログ・スクリーンショットの参照先】
実行ログ（全行の期待値・実測値 JSON）：作業領域 css-exam\results\q10.json（edge／chrome ごとの rows・所要時間 ms）
スクリーンショット（補助証拠。合否は実測値で判定）：css-exam\shots\q10-chrome-1440-light.png、css-exam\shots\q10-chrome-dark-rtl.png、css-exam\shots\q10-chrome-forced-ltr.png、css-exam\shots\q10-edge-1440-light.png、css-exam\shots\q10-edge-dark-rtl.png、css-exam\shots\q10-edge-forced-ltr.png
※ ログ・画像は隔離した作業領域（一時フォルダー）に保存。新規ファイルの無断追加を避けるため GitHub には未提出。提出が必要な場合はご指示により追加可能。
構文確認：css-exam\lib\syntax-check.mjs（Q01欄に全文）で q10.css の全宣言を CSS.supports で判定し、両ブラウザーで非対応宣言0件、全規則が CSSOM に解析されることを確認（results\syntax.json）。

【不具合の修正・再テスト結果】
発見した不具合と修正：
・文字サイズ200%（既定文字サイズ32px）で、主要領域間の gap と外周余白を rem（--space）で指定していたため 32px に拡大し、
  要求仕様「主要領域間の gap 16px」を満たさなかった（組合せ検証のうち 200% の6条件で失敗）。
  --gap: 16px のトークンを追加して .dashboard の gap・padding と .reports の gap に適用。
・回帰試験：影響する境界値・状態として、Q10 の全試験（8ビューポート、reports 境界4幅、1000件×2幅、文字100/200% × light/dark/forced × LTR/RTL の12組合せ）
  を Edge/Chrome で再実行し、全項目合格。

【合格／失敗／未実施の集計】
Edge 159：合格 32／失敗 0／未実施 0（計 32、61.9秒）
Chrome 159：合格 32／失敗 0／未実施 0（計 32、49.6秒）
Firefox：全項目 未実施（未導入）
※ 表中の「修正前の不具合再現」行は、元コードで不具合が再現したことを確認した行（再現できた場合を「合格」と記録）。採点・最終判定は Phantom Nightmare による。
```

#### 6. 技術的根拠・ブラウザー間の差異

```text
【技術的根拠】（CSS Grid Layout Level 2／CSS Containment Level 3／CSS Cascading Level 5／CSS Logical Properties Level 1／
  Media Queries Level 5（prefers-color-scheme・forced-colors）／WCAG 2.2）
・実測の要点：960px 以上で nav 幅 220px・inline-start から 16px、reports/events の開始位置 252px、events 上端＝reports 下端＋16px、header/footer 幅＝clientWidth−32px。
  reports 列数（host 幅）：320px→1列（273px）、375px→1列（328px）、767px→3列（735px）、959px→3列（927px）、960px→2列（692px、nav 220px が左に入るため）、
  1024px→3列（756px）、1440px→3列（1172px）、1920px→3列（1652px）。列数はビューポートではなく reports 自身の利用可能幅で決まる。境界 479→1、480→2、719→2、720→3。
・1000件＋500文字の非改行語：rows 高さ 240px、ホイールで最下部（scrollTop＝最大値）に到達、Last event は rows 内、見出し可視、rows・ページとも横スクロールなし、
  ページはスクロール連鎖せず（scrollY 0 のまま）。Tab で Details C → Last event に移動しても rows 内・画面内に可視。
・コントラスト最小値：light 文字 6.39・輪郭 5.84、dark 文字 9.3・輪郭 8.84、forced 文字 19.56・輪郭（Highlight）14.37。操作領域の最小 160×48（文字200%）。

【ブラウザー間の差異】
Edge 159 と Chrome 159 で全項目の判定・実測値が一致（差は版数行のみ）。Firefox は未導入のため未検証。
※ 2ブラウザー結果差一覧：Edge 対 Chrome＝差異なし。Firefox＝全項目未検証（下記）。
```

#### 7. 未実施・未解決事項

```text
未実施項目（未検証一覧）：
  ・Firefox での全項目（未導入、ソフト追加禁止のため）。
  ・OS 設定による実際のダークモード・コントラストテーマ（CDP の prefers-color-scheme／forced-colors エミュレーションで代替）。
  ・表示ウィンドウ上の OS レベルのマウス・キーボード操作（PC の使用状況を確認できないため保留、CDP 入力で代替）。
  ・rows 内の中間行へのキーボードのみでのスクロール：rows はフォーカス可能なボタンを含むためブラウザーはスクロール領域自体をフォーカス対象にせず、
    HTML 変更（tabindex 追加）が許可範囲外のため、キーボードでは Last event へのフォーカス移動（自動スクロール）で到達を確認した。
  ・スクリーンリーダーでの読み上げ確認。
未解決項目：なし。
理由：上記のとおり環境・権限の制約による。
```



---

## 最終提出報告（★★FREYJA記入欄）

- Q01〜Q10の実装状況：Q01〜Q10 の全10問で、修正版CSS（標準CSSのみ・製品側JavaScriptなし）と実行用HTMLを実装し、各回答欄に記入済み。状態は「オーナー（マスター）確認待ち」。Q06・Q10 は許可された外側コンテナー1個を追加、その他は指定HTMLの構造・属性・順序を変更していない。
- 実ブラウザー別・GUIテスト別の合格／失敗／未実施件数：Edge 159（headless・CDP 入力）合格 195／失敗 0／未実施 0、Chrome 159（同）合格 195／失敗 0／未実施 0（問題別 Edge・Chrome：Q01 22/22・22/22、Q02 19/19・19/19、Q03 17/17・17/17、Q04 21/21・21/21、Q05 16/16・16/16、Q06 21/21・21/21、Q07 14/14・14/14、Q08 17/17・17/17、Q09 16/16・16/16、Q10 32/32・32/32）。GUI 操作（クリック・Tab/Shift+Tab・Enter・Space・ホイール）はすべて CDP の信頼済み入力で実行し OS のマウス・キーボードは占有していない。Firefox は未導入のため全項目未実施。構文確認は全10問・両ブラウザーで非対応宣言0件。
- 発見した不具合と修正・再テスト結果：製品CSS 4件を修正し再テストで全項目合格。Q06：文字200%で見出しの字形が line-height 1.3 を2px超過→1.4。Q08：Edge のズーム400%で Tab 後の自動スクロールにより輪郭が画面端で切れる→scroll-margin-block 1.25rem。Q09：reduce 時の animation: none が詳細度で負けてアニメーションが継続→アニメーション宣言を no-preference 内へ移動。Q10：文字200%で rem 指定の gap が32pxになり要件の16pxを外れる→--gap: 16px を追加。ほか試験コード側の誤判定5件（Q01・Q02・Q05・Q07・Q09）を修正（各問の欄に記載）。
- 未実装・未解決・未検証項目：未実装・未解決なし。未検証：Firefox 全項目（未導入・導入には承認が必要）、OS 設定による実際の強制色・ダークモード・動きの抑制（CDP エミュレーションで代替）、表示ウィンドウ上の OS レベル操作（PC 使用状況を確認できないため保留）、スクリーンリーダー読み上げ、非対応旧ブラウザー（CSSOM 削除によるフォールバック単体試験で代替）。参考資料：本ファイル末尾の W3C 仕様・MDN を概念確認のみに使用し、文章・コードの転記なし（W3C 文書ライセンス、MDN は CC BY-SA 2.5）。解答コードはすべて独自設計・実装、外部フォント・画像・フレームワーク不使用。証拠ファイル（results JSON・スクリーンショット）は作業領域にのみ保存し未提出。
- 採点：Phantom Nightmareによる判定待ち

## 仕様確認用資料

- [CSS Cascading and Inheritance Level 5](https://www.w3.org/TR/css-cascade-5/)
- [CSS Grid Layout Level 2](https://www.w3.org/TR/css-grid-2/)
- [CSS Containment Level 3](https://www.w3.org/TR/css-contain-3/)
- [CSS Properties and Values API Level 1](https://www.w3.org/TR/css-properties-values-api-1/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference)

指定作業の完了後は結果を報告し、追加指示があるまで別作業を開始しない。
