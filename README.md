# Button & Link UI States Demo

ボタンとリンクの各種UI状態を視覚的に確認できるHTMLデモ集です。

## 概要

このリポジトリには、Webアプリケーションでよく使用されるボタンとリンクの様々な状態（normal、hover、active、focus、disabled等）を個別に表示するHTMLファイルが含まれています。各状態を明確に確認できるよう、スクリーンショット撮影に適した枠線付きレイアウトになっています。

## 使い方

### 1. ローカルで確認する場合

```bash
git clone https://github.com/yuto343/button-link-ui-states.git
cd button-link-ui-states
```

ブラウザで `index.html` を開いてください。各状態のデモページへのリンクが表示されます。

### 2. GitHub Pagesで確認する場合

https://yuto343.github.io/button-link-ui-states/

（リポジトリのSettingsからPagesを有効にした場合）

## 含まれるデモ

### ボタンの状態
- **通常状態** (`button-normal.html`) - デフォルトの見た目
- **ホバー状態** (`button-hover.html`) - マウスカーソルを重ねた時
- **アクティブ状態** (`button-active.html`) - クリック・タップした瞬間
- **フォーカス状態** (`button-focus.html`) - カスタムフォーカスリング
- **デフォルトフォーカス状態** (`button-focus-default.html`) - ブラウザ標準のフォーカスリング
- **無効状態** (`button-disabled.html`) - クリックできない状態
- **ローディング状態** (`button-loading.html`) - 処理中を示すスピナー付き

### リンクの状態
- **通常状態** (`link-normal.html`) - デフォルトの見た目
- **ホバー状態** (`link-hover.html`) - マウスカーソルを重ねた時
- **アクティブ状態** (`link-active.html`) - クリック・タップした瞬間
- **フォーカス状態** (`link-focus.html`) - カスタムフォーカスリング
- **デフォルトフォーカス状態** (`link-focus-default.html`) - ブラウザ標準のフォーカスリング
- **無効状態** (`link-disabled.html`) - クリックできない状態

### ボタン風リンクの状態
- **通常状態** (`link-button-normal.html`) - ボタンのような見た目のリンク
- **ホバー状態** (`link-button-hover.html`) - マウスカーソルを重ねた時
- **アクティブ状態** (`link-button-active.html`) - クリック・タップした瞬間

## 特徴

- **スクリーンショット対応**: 各ページに青い点線の枠線があり、撮影範囲が明確
- **大きなサイズ**: ボタン・リンクは通常の2倍サイズで見やすく表示
- **純粋なHTML/CSS**: 依存関係なし、軽量で高速
- **レスポンシブ対応**: 様々なデバイスサイズに対応

## ファイル構成

```
.
├── README.md                    # このファイル
├── index.html                   # メインナビゲーションページ
├── button-states-demo.html      # 全状態統合デモページ（参考用）
│
├── button-normal.html           # ボタン通常状態
├── button-hover.html            # ボタンホバー状態
├── button-active.html           # ボタンアクティブ状態
├── button-focus.html            # ボタンカスタムフォーカス状態
├── button-focus-default.html    # ボタンデフォルトフォーカス状態
├── button-disabled.html         # ボタン無効状態
├── button-loading.html          # ボタンローディング状態
│
├── link-normal.html             # リンク通常状態
├── link-hover.html              # リンクホバー状態
├── link-active.html             # リンクアクティブ状態
├── link-focus.html              # リンクカスタムフォーカス状態
├── link-focus-default.html      # リンクデフォルトフォーカス状態
├── link-disabled.html           # リンク無効状態
│
├── link-button-normal.html      # ボタン風リンク通常状態
├── link-button-hover.html       # ボタン風リンクホバー状態
└── link-button-active.html      # ボタン風リンクアクティブ状態
```

## 用途

- **デザイナー**: UI状態の仕様確認・スクリーンショット撮影
- **エンジニア**: 実装時の見た目確認・テスト
- **QAエンジニア**: 各状態の動作確認
- **教育**: UI/UXデザインの学習教材

## スクリーンショット撮影

各ページの青い点線枠内を撮影することで、統一感のあるUI状態のスクリーンショットを作成できます。

## ライセンス

MIT License

## 貢献

Issue報告やPull Requestを歓迎します。