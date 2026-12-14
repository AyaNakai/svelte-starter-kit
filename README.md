# Svelte Starter Kit

Svelte 5 + Vite + TypeScript を使用した
Webフロントエンド開発用スターターキット。

## 技術構成

- Svelte 5
- Vite 8
- TypeScript 6
- Prettier
- Stylelint
- Vitest
- Svelte Testing Library

## 動作環境

- Node.js 24 推奨
- npm

## セットアップ

```bash
npm ci
npm run dev
```

## npm scripts

| コマンド             | 内容                           |
| -------------------- | ------------------------------ |
| npm run dev          | 開発サーバー                   |
| npm run build        | 本番ビルド                     |
| npm run preview      | ビルド結果の確認               |
| npm run check        | Svelte・TypeScriptの型チェック |
| npm run stylelint    | CSS・Svelteのスタイル検査      |
| npm run format:check | Prettierによる整形チェック     |
| npm run test         | コンポーネントテスト           |

## ディレクトリ

- src/components/common/ - 共通レイアウト
- src/components/ui/ - UIパーツ
- src/components/sections/ - ページセクション
- src/styles/ - 共通CSS
- src/types/ - 型定義
- src/utils/ - 共通関数
- public/ - 静的アセット

## サンプル

- Header / Footer
- Button / Card
- Hero / CTA
- カウンター

### セキュリティ対応状況

2026年12月14日時点で `npm audit` を実行し、既知の脆弱性が検出されないことを確認しています。

#### 過去の脆弱性情報

開発用依存パッケージ `@sveltejs/vite-plugin-svelte` が間接的に使用する `deepmerge` に、Low severity の脆弱性（CVE-2026-93753）が報告されていました。
しかし、2026年11月16日にセキュリティ上の脆弱性には該当しないと判断され、当該アドバイザリは撤回されました。
そのため、本件に関するパッケージの更新・変更は不要と判断しています。

- [GitHub Security Advisory（GHSA-gcqx-w48m-w2h4）](https://github.com/advisories/GHSA-gcqx-w48m-w2h4)

#### 最終確認

- 確認日：2026年12月14日
- `npm audit`：found 0 vulnerabilities
- `npm run check`：正常終了
- `npm run test`：正常終了
- `npm run build`：正常終了

今後も依存パッケージの脆弱性情報を定期的に確認し、必要に応じて対応します。

なお、`npm audit` の結果は、未報告の脆弱性を含め、すべてのセキュリティリスクが存在しないことを保証するものではありません。

## 補足

- SvelteKitは使用していません。
- ルーティング機能は未実装です。
- 画像の自動最適化は未導入です。
