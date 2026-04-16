# React Components Library

共通の React コンポーネント ライブラリです。複数の React Web アプリケーションで再利用可能なコンポーネント、フック、ユーティリティを提供します。

## 機能

- **再利用可能なコンポーネント** - TypeScript で型安全なコンポーネント
- **カスタムフック** - React アプリケーション用のカスタムフック
- **ユーティリティ関数** - 共通のヘルパー関数
- **Storybook統合** - コンポーネントの開発・ドキュメント化

## セットアップ

### インストール

```bash
npm install @your-org/react-components
```

### 環境設定

`.npmrc` ファイルを作成してホームディレクトリに配置するか、プロジェクトのルートに以下の内容を追加します：

```
@your-org:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN
```

## 使い方

### コンポーネント

```typescript
import { Button } from '@your-org/react-components';

export function App() {
  return <Button variant="primary">Click me</Button>;
}
```

### フック

```typescript
import { useCounter } from '@your-org/react-components';

export function Counter() {
  const { count, increment, decrement } = useCounter(0);
  
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
    </div>
  );
}
```

### ユーティリティ

```typescript
import { clamp, formatNumber, debounce } from '@your-org/react-components';

const clamped = clamp(5, 0, 10); // 5
const formatted = formatNumber(1234567); // "1,234,567"
const debouncedFn = debounce(() => console.log('Done'), 300);
```

## 開発

### 開発環境の起動

```bash
npm install
npm run storybook
```

Storybook が `http://localhost:6006` で起動します。

### ビルド

```bash
npm run build
```

`dist` ディレクトリに CommonJS と ESM の両方の形式でビルドされます。

### リント

```bash
npm run lint
```

### 型チェック

```bash
npm run type-check
```

## 公開

タグをプッシュすると自動的に GitHub Packages に公開されます：

```bash
npm version patch  # または minor, major
git push origin main --tags
```

GitHub Actions が自動でビルドし、GitHub Packages に公開します。

## 必要な手順

### 1. リポジトリ設定

`package.json` の `@your-org` をご自身の GitHub Organization に置き換えてください。

### 2. GitHub Token

GitHub Packages に公開するには、以下の権限を持つ Personal Access Token が必要です：
- `read:packages`
- `write:packages`

### 3. ローカル設定

ローカル環境で公開するには、ホームディレクトリの `.npmrc` に GitHub Token を設定します：

```
//npm.pkg.github.com/:_authToken=ghp_xxxxxxxxxxxx
```

## ライセンス

MIT
