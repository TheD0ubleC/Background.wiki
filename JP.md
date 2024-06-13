
# 桜と星の背景パッケージ

---
# [ONLine Demo | 在线演示](https://thed0ublec.github.io/ParticleBackground/)

[English](https://github.com/TheD0ubleC/Background/wiki/EN) | [简体中文](https://github.com/TheD0ubleC/Background/wiki/ZH‐CN) | [繁體中文](https://github.com/TheD0ubleC/Background/wiki/ZH‐TW) | [日本語](https://github.com/TheD0ubleC/Background/wiki/JP)

---

ウェブページに美しい桜と星のパーティクル背景効果を追加するための軽量なJavaScriptライブラリ。

## 機能

- 桜（桜の花びら）と星のパーティクル。
- ナイトモードの切り替え。
- マウスやデバイスの方向に対応したレスポンシブでインタラクティブな機能。

## インストール

### scriptタグを使用

GitHub PagesリンクまたはCloudflare Pagesリンクから直接パッケージを含めることができます。

#### GitHub Pages

```html
<script type="module">
    import backgroundEffect from 'https://thed0ublec.github.io/ParticleBackground/package/backgroundEffect.js';
    backgroundEffect.init();
</script>
```

#### Cloudflare Pages

```html
<script type="module">
    import backgroundEffect from 'https://background-dhy.pages.dev/backgroundEffect.js';
    backgroundEffect.init();
</script>
```

## 使用方法

### 基本的な使用方法

1. **スクリプトを含める**

   HTMLファイルに `backgroundEffect.js` スクリプトを含めてください：

    ```html
    <script type="module">
        import backgroundEffect from 'https://thed0ublec.github.io/ParticleBackground/package/backgroundEffect.js';
        backgroundEffect.init();
    </script>
    ```

    または、Cloudflare Pages URLを使用：

    ```html
    <script type="module">
        import backgroundEffect from 'https://background-dhy.pages.dev/backgroundEffect.js';
        backgroundEffect.init();
    </script>
    ```

2. **必要な画像を追加**

   必要な画像（`sakura.png` と `star.png`）がGitHub PagesまたはCloudflare Pagesの正しいパスにあることを確認してください。画像ファイルは対応するディレクトリに直接配置する必要があります。異なるディレクトリに画像を配置する場合は、`backgroundEffect.js` ファイルを適宜更新してください。

### 例

以下は、背景効果の使用方法を示す完全な例です：

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>背景効果のテスト</title>
    <style>
        body {
            position: relative; /* メインコンテンツが正しく配置されていることを確認 */
            z-index: 1; /* メインコンテンツが背景レイヤーの上にあることを確認 */
        }
    </style>
</head>
<body>
    <h1>テスト1</h1>
    <script type="module">
        import backgroundEffect from 'https://thed0ublec.github.io/ParticleBackground/package/backgroundEffect.js';
        backgroundEffect.init();
    </script>
    <!-- または、Cloudflare Pages URLを使用 -->
    <!-- <script type="module">
        import backgroundEffect from 'https://background-dhy.pages.dev/backgroundEffect.js';
        backgroundEffect.init();
    </script> -->
    <h1>テスト2</h1>
</body>
</html>
```

### カスタマイズ

`backgroundEffect.js` ファイルを修正して、パーティクルの数、サイズ、その他のプロパティをカスタマイズできます。

#### パーティクルの数を変更する

最大パーティクル数を変更するには、`backgroundEffect.js` ファイルの `maxParticles` 変数を更新します：

```javascript
const maxParticles = 100; // パーティクル数を増減する
```

#### パーティクル画像の更新

異なる画像をパーティクルに使用するには、`backgroundEffect.js` ファイルの `createParticle` と `updateParticleImages` 関数を更新して新しい画像を参照します。

## ライセンス

このプロジェクトはMITライセンスの下でライセンスされています。

---

## コントリビューティング

問題が発生した場合や改善の提案がある場合は、[GitHubリポジトリ](https://github.com/TheD0ubleC/Background)でイシューを提出するか、プルリクエストを送信してください。

## お問い合わせ

質問やお問い合わせは、[TheD0ubleC](https://github.com/TheD0ubleC)までご連絡ください。
