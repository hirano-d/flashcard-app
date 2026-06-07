# フラッシュカードアプリ - 初期セットアップ

Volta + React + Vite + TypeScript + pnpm + ESLint + Prettier でフラッシュカードアプリのフロントエンドを構築するための初期セットアップ手順です。

## 前提条件

- Volta がインストール済み
- macOS で Homebrew を使用している場合：`brew install volta`

## 1. Volta をセットアップ（未実施の場合）

```bash
curl https://get.volta.sh | bash
source ~/.zshrc  # または exec zsh
volta --version  # 確認
```

## 2. プロジェクト作成

```bash
npm create vite@latest flashcard-app -- --template react-ts
cd flashcard-app
```

## 3. Volta で Node.js と pnpm を固定

```bash
# 最新の LTS Node.js を固定
volta pin node@20

# pnpm バージョンを固定（Volta が自動的に管理）
volta pin pnpm@9
```

これで `package.json` に以下が記録されます：

```json
{
  "volta": {
    "node": "20.10.0",
    "pnpm": "9.0.0"
  }
}
```

## 4. pnpm で依存パッケージをインストール

```bash
pnpm install
```

## 5. ESLint & Prettier のインストール

```bash
pnpm add -D eslint prettier \
  eslint-plugin-react eslint-plugin-react-hooks \
  eslint-plugin-react-refresh \
  @typescript-eslint/eslint-plugin @typescript-eslint/parser \
  eslint-config-prettier \
  @eslint/js globals
```

## 6. ESLint 設定

`eslint.config.js` ファイルを作成または編集：

```js
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import tseslint from 'typescript-eslint'
import prettier from 'eslint-config-prettier'

export default tseslint.config(
  { ignores: ['dist'] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended, prettier],
    files: ['**/*.{ts,tsx}'],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
    },
    plugins: {
      'react-hooks': reactHooks,
      'react-refresh': reactRefresh,
    },
    rules: {
      ...reactHooks.configs.recommended.rules,
      'react-refresh/only-export-components': ['warn', { allowConstantExport: true }],
    },
  },
)
```

## 7. Prettier 設定

`.prettierrc` ファイルを作成：

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

## 8. package.json にスクリプト追加

以下をスクリプトセクションに追加：

```json
"scripts": {
  "dev": "vite",
  "build": "tsc -b && vite build",
  "lint": "eslint .",
  "lint:fix": "eslint . --fix",
  "format": "prettier --write 'src/**/*.{ts,tsx,css}'",
  "preview": "vite preview"
}
```

## 9. Git 初期化 & GitHub 公開

### 方法1: GitHub CLI を使用する場合

```bash
# Git 初期化
git init
git add .
git commit -m "initial setup: React + Vite + TypeScript + ESLint + Prettier"

# GitHub にリポジトリを作成して push
gh repo create flashcard-app --public --push --source=.
```

### 方法2: GitHub サイトから手動作成する場合

1. GitHub で新規リポジトリ `flashcard-app` を作成
2. 以下を実行：

```bash
git init
git add .
git commit -m "initial setup: React + Vite + TypeScript + ESLint + Prettier"
git remote add origin https://github.com/<your-username>/flashcard-app.git
git branch -M main
git push -u origin main
```

## 利用可能なコマンド（pnpm 使用）

```bash
# 開発サーバー起動
pnpm dev

# ビルド
pnpm build

# Lint チェック
pnpm lint

# Lint 自動修正
pnpm lint:fix

# コード整形
pnpm format

# プレビュー
pnpm preview
```

## 追加情報

### Volta で設定を確認

```bash
# 固定されたバージョンを確認
cat package.json | grep -A 5 '"volta"'

# または
volta show node
volta show pnpm
```

### pnpm について

- npm より高速でディスク効率が良い
- monorepo に対応
- npm/yarn と 100% 互換

## オプション：GitHub CLI で公開

GitHub CLI (`gh`) がない場合は [cli.github.com](https://cli.github.com) からインストール後、`gh auth login` で認証を行ってください。
