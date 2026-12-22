# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

CSSエフェクト・アニメーションのスタンドアロンHTMLサンプル集。ビルドツール・パッケージマネージャ・テストフレームワークは一切なし。各ファイルをブラウザで直接開くだけで動作する。

## ファイル命名規則

`Category_DescriptiveName.html` の形式。カテゴリは以下の通り：

- `3D_` — 3D変形・立体アニメーション
- `Background_` — 背景エフェクト（グラデーション・パーティクル等）
- `Button_` — ボタンのスタイル・ホバーエフェクト
- `Card_` — カードコンポーネント（ホバー・ボーダーアニメーション等）
- `Form_` — フォームUI（フローティングラベル・グラデーションボーダー等）
- `Image_` — 画像エフェクト（ダブルエクスポージャー・SVGフィルター等）
- `Loading_` — ローディングアニメーション
- `Menu_` — ナビゲーション・メニューエフェクト
- `SVG_` — SVGパスアニメーション（JavaScript制御含む）
- `Text_` / `TextHoverEffects.html` — テキストアニメーション・ホバー

## コードの共通パターン

**依存ライブラリ（すべてCDN）:**
- Tailwind CSS — `https://cdn.tailwindcss.com` （`index.html` と一部のサンプル）
- Font Awesome 6.2.0 — アイコン（CDN）
- particles.js 2.0.0 — パーティクルエフェクト（`Sandbox_Particle.js.html` + `src/app.js`）
- microtip — ツールチップ（`index.html`）

**純CSSサンプルの典型構造:**
```html
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body { display: flex; justify-content: center; align-items: center; min-height: 100vh; }
  /* エフェクト本体 */
</style>
```

**Tailwind使用サンプル（`index.html`）:**
CSS Grid レイアウト（`grid-template-areas`）と Tailwind ユーティリティクラスを混在させた構成。カスタムCSS は `<style>` 内に記述し、Tailwind クラスと併用。

**JavaScriptを使うサンプル（`SVG_JSAnimate*.html`）:**
SVG の `getTotalLength()` / `strokeDasharray` / `strokeDashoffset` を使ったパスドローアニメーション。`DOMContentLoaded` で初期化し `setInterval` でフレーム制御。

## 新しいサンプルを追加する際のルール

1. ファイル名は `Category_DescriptiveName.html` 形式で命名する
2. スタンドアロン（単一HTMLファイル）で完結させる
3. 外部ファイル参照が必要な場合は既存の `img/` `img2/` または `src/` を使用する
4. CSSリセット（`* { margin:0; padding:0; box-sizing:border-box; }`）を先頭に置く
