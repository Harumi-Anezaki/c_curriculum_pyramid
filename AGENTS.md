# AGENTS.md — UnitLink Project Rules & Conventions

このファイルはプロジェクトの構造・絶対制約・実装規約をまとめたAIエージェント共通の正本ルールである。編集前に必ず本ファイルと `docs/SPEC.md`・`docs/DECISIONS.md` を確認すること。

---

## Part 1: Project Core（地図と絶対制約）

### 1. 概要・種別
- **UnitLink**：小・中・高の単元系統（前提・発展関係）をピラミッド階層で可視化・編集・A4横印刷・単一HTML複製できるWebアプリ。
- **種別**：`standard`（単一HTML完結型スタンドアロンWebアプリ／外部依存・ビルド・API通信なし）。

### 2. ディレクトリ構成
- `index.html`：全CSS・DOM・初期サンプルデータ（`#embedded-data`）・JSを内包する単一アプリ本体
- `AGENTS.md`：本ファイル（AIエージェント向けプロジェクト地図・実装規約）
- `docs/SPEC.md`：実装済み機能・データ仕様の正本
- `docs/DECISIONS.md`：設計判断・Non-Goals・負債バックログ
- `docs/VERIFY.md`：変更後のスモークテスト手順
- `README.md` / `README.ja.md` / `README.zh-CN.md`：英・日・中の3言語同期README

### 3. 絶対禁止事項・最重要制約
- **単一HTML自己複製の維持**：「自己HTML複製（`#btn-clone-html`）」が `document.documentElement.cloneNode(true)` で単一 `.html` を出力するため、安易に外部 `.css` / `.js` ファイルへ物理分割してスタンドアロン動作を壊さないこと。
- **シークレット・個人パス直書き禁止**：APIキー・トークン・認証情報・ローカルPC固有のユーザー名入り絶対パスをコードやドキュメントに含めないこと。
- **Non-Goalsの勝手な実装禁止**：`docs/DECISIONS.md` で非実装と定められた機能を承認なく追加しないこと。

---

## Part 2: Coding & UI Conventions（既存多数派パターンの凍結規約）

### 1. ファイル構成と論理セクション分割
- `index.html` 内の以下の4層構造とセクション区切りコメントを維持する（物理分割の代わりに論理セクションを厳守）：
  1. `<style>`：CSS変数（`:root`）、コンポーネント別スタイル、`@media (max-width: 960px)`、`@media print`
  2. `<body>` HTML：ヘッダー、左サイドバー、SVGキャンバス、右詳細パネル、`#print-sheet`、ツールチップ／トースト、モーダル
  3. `<script id="embedded-data" type="application/json">`：初期・複製保存用JSONペイロード
  4. `<script>`（`'use strict'` + IIFE）：定数 → 状態 → DOM参照 → `// --- Section Name ---` 区切りの機能セクション → `init()`

### 2. 命名規則
- **JavaScript 関数・変数**：`camelCase`（例：`computeAutoLayout`, `computeLineage`, `selectWorkspace`, `activeWorkspaceId`）
- **JavaScript 定数**：`UPPER_SNAKE_CASE`（例：`SVG_NS`, `NODE_W`, `ROW_H`, `GRADE_DEFAULT_LABELS`）
- **CSSクラス・HTML ID**：`kebab-case`（用途プレフィックスを統一）
  - ボタンID：`btn-*`（例：`btn-add-node`, `btn-clone-html`, `btn-print-lineage`）
  - 詳細パネル編集入力ID：`edit-*`（例：`edit-title`, `edit-grade-order`）
  - 新規追加モーダル入力ID：`new-*`（例：`new-title`, `new-stage`）
  - モーダルID：`modal-*`（閉じるボタンは `data-close-modal="modal-*"` 属性を使用）
- **データID採番**：
  - 動的追加単元：`node_<Date.now()>_<rand4>`
  - 動的追加エッジ：`edge_<Date.now()>_<rand4>`
  - ワークスペース：`ws_<Date.now()>_<rand4>`（初期組込は `ws_initial`）
  - 組込サンプル単元：`<stage頭文字><学年>_<2桁連番>`（例：`e1_01`, `j2_03`, `h3_04`）

### 3. 状態管理の正本と更新フロー
- **状態の正本**：IIFEスコープ内の `workspaces` 配列＋`activeWorkspaceId`、および現在表示中教科の作業バッファ `data`（`{ subject, curriculumVersion, domains, nodes, edges }`）。
- **ブラウザストレージ非使用**：`localStorage` / `sessionStorage` / IndexedDB は使用せず、「JSON保存」または「自己HTML複製（`#embedded-data` 書き換え）」で永続化する。
- **更新・再描画ルール**：
  - `data` を変更した際は `syncActiveWorkspaceFromData()` でアクティブ `workspace` と整合を保ち、`renderHeaderAndControls()` / `renderAll()` を通じて再描画する。
  - **自己HTML複製への配慮**：新しい動的DOMコンテナや入力フォームを追加した場合は、`#btn-clone-html` のクローン時クリーンアップ対象リストにも必ず追加し、複製HTML再起動時のDOM重複を防ぐ。

### 4. UIトーン・インタラクション基準
- **配色トークン（`:root` 変数を使用）**：
  - ベース：`--bg-canvas: #f8fafc`、`--bg-surface: #ffffff`、`--text-main: #0f172a`、`--text-sub: #475569`
  - アクセント：`--primary: #2563eb`、`--success: #059669`、`--danger: #dc2626`
  - 系統ハイライト：前提（祖先）＝青（`--ancestor: #2563eb` / `#dbeafe`）、発展（子孫）＝オレンジ（`--descendant: #ea580c` / `#ffedd5`）
- **ネイティブダイアログ禁止**：`window.alert` / `window.confirm` / `window.prompt` は使用しない。
  - 破壊的操作（単元削除・教科削除）：ボタンの **2段階クリック確定（armed状態）** を使う。
  - 完了・軽微エラー通知：`showToast(msg, type)` を使う。
  - モーダル入力エラー：モーダル内の `.error-box.visible` に表示する。

### 5. 現行コードの外れ値メモ（既存挙動維持のため未変更）
- `:root` ブロックが冒頭と左サイドバー定義直前（`--left-sidebar-w`）の2箇所に分かれている（新規変数は冒頭 `:root` に追加すること）。
- 教科未設定時のフォールバック文字列に `'無題の教科'` / `'教科未選択'` / `'教科未設定'` の揺れがある。
- 一部の編集・削除ハンドラで `syncActiveWorkspaceFromData()` が `renderAll() -> renderJsonSidebar()` 経由の間接呼び出しになっている（新規ハンドラでは明示呼び出しを推奨）。
