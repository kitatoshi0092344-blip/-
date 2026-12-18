# リプマッチング試作版 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 顔写真1枚の唇に口紅色を重ね、最大3色を並べて比較できる、ブラウザ内完結の静的Webアプリを作る。

**Architecture:** ビルド不要の静的ES modules。純粋ロジック（色合成・パレット・唇ポリゴン・ピクセル合成）は DOM 非依存にして Node の組み込みテストで検証し、顔検出とUIはブラウザ（Playwright）で煙テストする。写真は端末外へ出さない。

**Tech Stack:** バニラJS(ES modules)、MediaPipe Face Landmarker（`@mediapipe/tasks-vision` を npm から取得して `lip-matching/vendor/` に同梱）、`node --test`、Playwright（環境にインストール済み）。

**Spec:** `docs/superpowers/specs/2026-12-18-lip-matching-design.md`

## Global Constraints

- 既存 `index.html`（薬局ポートフォリオ）は変更しない。アプリは `lip-matching/` 配下のみ。
- 写真・顔データをネットワークへ送らない（全処理は端末内）。外部通信はモデル/ライブラリの取得のみで、実行時は `vendor/` の同梱ファイルを使う。
- 相性スコア、リアルタイムカメラ、アカウント、サーバー、ネイティブ化は作らない。
- 初期プリセットは約20色、色データは `{id, name, hex, finish}`（finish は `"matte"` か `"gloss"`）、保存先は localStorage。
- 比較表示は最大3色。UI文言は日本語。
- アンチゴール: 唇からはみ出す・ペンキ塗りのように見える発色にしない。

## Review Focus

- 顔が写っていない/検出できない写真: エラーメッセージ「顔を検出できませんでした」を出し、アプリは壊れない。
- 複数人が写っている写真: 最大の顔（先頭の1顔）だけに適用し、クラッシュしない。
- 大きいスマホ写真・EXIF回転付き写真: 長辺1024pxに縮小し、向きは正しいまま表示される。
- 不正なHEX入力（`#12`, `red`, 空）: 登録を拒否しメッセージを出す。
- localStorage が壊れたJSON/使用不可: プリセットにフォールバックして動き続ける。
- 唇が閉じている/開いている: 開口時は内唇（口の中）に色が乗らない。

---

### Task 1: スキャフォールドと色合成（color.js）

**Files:**
- Create: `lip-matching/package.json`, `lip-matching/src/color.js`
- Test: `lip-matching/tests/color.test.mjs`

**Interfaces:**
- Produces（`src/color.js`）:
  - `hexToRgb(hex: string): [number, number, number] | null`（`#rgb`/`#rrggbb`、大小文字不問、不正は `null`）
  - `luminance(r: number, g: number, b: number): number`（Rec.709 係数、0–255）
  - `FINISH_ALPHA: { matte: 0.85, gloss: 0.75 }`
  - `blendLipPixel(rgb: [n,n,n], target: [n,n,n], meanLum: number, alpha: number): [n,n,n]` — `target * (lum(rgb)/meanLum)` を 0–255 にクランプし、`alpha` で元色と線形補間。

- [ ] **Step 1: テストを書く** — `hexToRgb("#ff0000")` が `[255,0,0]`、`"#f00"` も同じ、`"red"`/`""`/`"#12"` が `null`。`blendLipPixel` は `alpha=0` で元色と同一、`lum(rgb)==meanLum && alpha=1` で `target` と一致、元色が meanLum より暗いと出力の `luminance` も暗い、出力は常に 0–255。
- [ ] **Step 2: 失敗を確認** — Run: `cd lip-matching && node --test tests/color.test.mjs`（FAIL: module not found）
- [ ] **Step 3: 実装** — `package.json`（`"type": "module"`, scripts: `"test": "node --test tests"`）と `src/color.js` を上記シグネチャで作成。
- [ ] **Step 4: 成功を確認** — Run: `cd lip-matching && npm test`（PASS）
- [ ] **Step 5: Commit** — `git add lip-matching && git commit -m "色合成ロジックを追加"`

### Task 2: パレット（palette.js）

**Files:**
- Create: `lip-matching/src/palette.js`
- Test: `lip-matching/tests/palette.test.mjs`

**Interfaces:**
- Consumes: `hexToRgb` from `src/color.js`
- Produces:
  - `PRESETS: {id: string, name: string, hex: string, finish: "matte"|"gloss"}[]`（20色、id一意）
  - `createPaletteStore(storage: {getItem, setItem} | null): { list(): Color[], add({name, hex, finish}): Color, remove(id: string): void }`
  - 保存キーは `"lipmatching.palette.v1"`。`add` は不正HEX・空名・不正finishで `Error` を投げる。

- [ ] **Step 1: テストを書く** — 初回 `list()` が PRESETS と同数。`add` 後に `list()` が +1 され、新しい store（同じ storage）でも残る。`remove` で消える。不正HEX（`"#12"`, `"red"`, `""`）で `add` が throw。storage が `null`、`getItem` が壊れたJSON（`"{"`）を返す、`setItem` が throw する場合でも `list()` はプリセットを返し `add` はメモリ上で成功する。
- [ ] **Step 2: 失敗を確認** — Run: `cd lip-matching && node --test tests/palette.test.mjs`
- [ ] **Step 3: 実装** — `src/palette.js`。プリセットは赤・ピンク・コーラル・ローズ・ブラウン・ベリー系を各質感混在で20色。
- [ ] **Step 4: 成功を確認** — Run: `cd lip-matching && npm test`
- [ ] **Step 5: Commit** — `git commit -m "パレットとプリセットを追加"`

### Task 3: 唇ポリゴンとピクセル合成（lips.js / render.js 純粋部分）

**Files:**
- Create: `lip-matching/src/lips.js`, `lip-matching/src/render.js`
- Test: `lip-matching/tests/lips.test.mjs`, `lip-matching/tests/render.test.mjs`

**Interfaces:**
- Consumes: `hexToRgb`, `luminance`, `blendLipPixel`, `FINISH_ALPHA` from `src/color.js`
- Produces:
  - `lips.js`: `OUTER_LIP`, `INNER_LIP`（MediaPipe 468点メッシュのインデックス配列。外唇: 61,146,91,181,84,17,314,405,321,375,291,409,270,269,267,0,37,39,40,185／内唇: 78,95,88,178,87,14,317,402,318,324,308,415,310,311,312,13,82,81,80,191）と `lipPolygons(landmarks: {x:number,y:number}[], width: number, height: number): {outer: [number,number][], inner: [number,number][]}`（正規化座標をピクセル座標へ変換）
  - `render.js`: `applyLipColor(imageData: {data: Uint8ClampedArray, width: number, height: number}, mask: Float32Array, hex: string, finish: "matte"|"gloss"): void` — `mask>0.5` の画素の輝度平均を meanLum とし、各画素を `mask` 重み付きで `blendLipPixel` 合成（alpha = `FINISH_ALPHA[finish] * mask[i]`）。`meanLum` が 0 または対象画素ゼロなら何もしない。HEXが不正なら throw。

- [ ] **Step 1: テストを書く** — `lipPolygons`: 468点ダミー（x=i/468, y=0.5）で outer の長さが `OUTER_LIP.length`、width=1000 のとき点 `OUTER_LIP[0]` の x が `OUTER_LIP[0]/468*1000`。`applyLipColor`: 4×1 画素・mask `[0,0,1,1]` で、mask 0 の画素は不変、mask 1 の画素は target に近づく（赤成分差が縮む）、全画素 mask 0 のとき全体が不変、不正HEXで throw。
- [ ] **Step 2: 失敗を確認** — Run: `cd lip-matching && node --test tests/lips.test.mjs tests/render.test.mjs`
- [ ] **Step 3: 実装** — 2ファイルを上記シグネチャで作成。
- [ ] **Step 4: 成功を確認** — Run: `cd lip-matching && npm test`
- [ ] **Step 5: Commit** — `git commit -m "唇ポリゴンとピクセル合成を追加"`

### Task 4: 顔検出・マスク生成（ブラウザ依存部）と同梱

**Files:**
- Modify: `lip-matching/package.json`（依存 `@mediapipe/tasks-vision`、script `"vendor"`）
- Create: `lip-matching/scripts/vendor.sh`, `lip-matching/src/detect.js`、マスク生成を `lip-matching/src/render.js` に追加
- Test: `lip-matching/tests/e2e/detect.e2e.mjs`（Playwright）

**Interfaces:**
- Consumes: `lipPolygons` from `src/lips.js`
- Produces:
  - `detect.js`: `detectLips(canvas: HTMLCanvasElement): Promise<{outer: [n,n][], inner: [n,n][]} | null>`（Face Landmarker を一度だけ初期化、`numFaces: 1`、IMAGE モード。顔なしは `null`）
  - `render.js` 追加: `buildLipMask(width: number, height: number, polys: {outer, inner}, featherPx: number): Float32Array` — オフスクリーンcanvasに外唇を塗り内唇を `evenodd` でくり抜き、`ctx.filter = blur(featherPx px)` でぼかして alpha を 0–1 で返す。
  - `scripts/vendor.sh`: npm の `@mediapipe/tasks-vision` の `vision_bundle.mjs` と `wasm/` を `lip-matching/vendor/` へコピーし、モデルを `https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task` から `vendor/face_landmarker.task` へ取得する。

- [ ] **Step 1: ベンダリングを実装・実行** — Run: `cd lip-matching && npm install && npm run vendor`。`vendor/face_landmarker.task` と wasm が存在することを確認。
- [ ] **Step 2: E2Eテストを書く** — 静的サーバー（`python3 -m http.server`）でページを開き、`lip-matching/tests/fixtures/` の顔写真に `detectLips` が非 null、顔のない画像（単色PNG）で `null` を返すことを検証。フィクスチャは、許諾のある顔写真をユーザーに提供してもらう（なければ顔なしケースのみ先に通し、顔ありはユーザー写真で後確認と明記）。
- [ ] **Step 3: 実装** — `detect.js` と `buildLipMask`。Chromium は `chromium.launch()`（オプション不要）。
- [ ] **Step 4: 成功を確認** — Run: `node lip-matching/tests/e2e/detect.e2e.mjs`（exit 0）
- [ ] **Step 5: Commit** — `.gitignore` で `node_modules` を除外し、`vendor/` はコミットする。`git commit -m "顔検出とマスク生成を追加"`

### Task 5: UI（読み込み・選択・プレビュー・比較）

**Files:**
- Create: `lip-matching/index.html`, `lip-matching/style.css`, `lip-matching/src/main.js`, `lip-matching/src/image.js`
- Test: `lip-matching/tests/e2e/app.e2e.mjs`

**Interfaces:**
- Consumes: `createPaletteStore`, `detectLips`, `buildLipMask`, `applyLipColor`
- Produces:
  - `image.js`: `loadPhotoToCanvas(file: File, maxSide = 1024): Promise<HTMLCanvasElement>` — `createImageBitmap(file, {imageOrientation: "from-image"})`、長辺を `maxSide` に縮小。
  - 画面（モバイル縦持ち前提）: 写真選択ボタン → プレビュー → 色チップ一覧（タップで選択、最大3色までの比較セット） → 比較ビュー（元写真＋選択色を横並び、各 canvas にキャプション=色名） → 色の追加フォーム（名前・HEX・質感）と削除。
  - エラーメッセージ領域 `#message`: 「顔を検出できませんでした」「HEXは #rrggbb の形式で入力してください」「比較できるのは3色までです」。

- [ ] **Step 1: E2Eテストを書く** — 写真選択→色を1つ選ぶ→プレビューの唇領域の画素が元と変化している、3色選択後に4色目を選ぶと `#message` に上限メッセージ、不正HEXで追加すると拒否メッセージ、顔なし画像で「顔を検出できませんでした」が出てページは操作可能なまま、を検証。
- [ ] **Step 2: 失敗を確認** — Run: `node lip-matching/tests/e2e/app.e2e.mjs`
- [ ] **Step 3: 実装** — 検出は写真ごとに1回行いマスクをキャッシュ、色切替は `applyLipColor` の再実行のみ。EXIF/縮小は `loadPhotoToCanvas`。
- [ ] **Step 4: 成功を確認** — Run: `cd lip-matching && npm test && node tests/e2e/app.e2e.mjs`（すべて exit 0）。スクリーンショット（390×844）を撮り、はみ出し・ペンキ塗りに見えないか目視確認。
- [ ] **Step 5: Commit** — `git commit -m "リプマッチングのUIを追加"`

### Task 6: 使い方メモ

**Files:**
- Create: `lip-matching/README.md`

- [ ] **Step 1:** ローカル起動手順（`python3 -m http.server` → スマホから同一ネットワークで開く）、写真は端末外へ出ないこと、色の追加方法、第2段階（相性スコア）が未実装であることを日本語で記載。
- [ ] **Step 2: Commit** — `git commit -m "使い方メモを追加"`

---

## Self-Review メモ

- Spec coverage: 試し塗り(T3–5)、比較(T5)、色登録(T2,T5)、端末内完結(T4,T5)、既存ページ非変更(全体)。非ゴール（スコア・カメラ）は含めていない。
- 設計書からの変更点: ライブラリの CDN 読み込みをやめ、npm から取得して `vendor/` に同梱（この環境のネットワーク制限と、実行時にネットワーク不要にするため）。
- 型・名称は Task 1–5 の Interfaces で一貫（`applyLipColor`/`buildLipMask`/`detectLips`）。
