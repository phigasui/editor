# editor

CodeMirror と Asciidoctor.js を使った AsciiDoc ライブエディタ（Next.js アプリケーション）です。
左ペインで AsciiDoc を編集すると、右ペインに Asciidoctor.js で変換した HTML プレビューがリアルタイムに表示されます。

## 技術構成

- [Next.js](https://nextjs.org/) / React / TypeScript
- [CodeMirror](https://codemirror.net/)（行番号・現在行ハイライト・閉じ括弧補完・Tab インデント）
- [Asciidoctor.js](https://docs.asciidoctor.org/asciidoctor.js/latest/)（`@asciidoctor/core`）

## セットアップとコマンド

依存関係をインストールします。

```bash
yarn install
```

### 開発サーバーの起動

```bash
yarn dev
```

起動後、ブラウザで http://localhost:3000 を開きます。

### ビルドと起動

```bash
yarn build
yarn start
```

### Lint

```bash
yarn lint
```
