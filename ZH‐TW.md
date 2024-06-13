
# 櫻花和星星背景包

---
# [ONLine Demo | 在线演示](https://thed0ublec.github.io/ParticleBackground/)

[English](https://github.com/TheD0ubleC/Background/wiki/EN) | [简体中文](https://github.com/TheD0ubleC/Background/wiki/ZH‐CN) | [繁體中文](https://github.com/TheD0ubleC/Background/wiki/ZH‐TW) | [日本語](https://github.com/TheD0ubleC/Background/wiki/JP)

---

一個輕量級的 JavaScript 庫，用於在網頁上添加美麗的櫻花和星星粒子背景效果。

## 功能

- 櫻花（櫻花瓣）和星星粒子。
- 夜間模式切換。
- 響應和互動性，支持鼠標和設備方向。

## 安裝

### 使用 script 標籤

你可以通過 GitHub Pages 鏈接或 Cloudflare Pages 鏈接直接包含該包。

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

## 使用

### 基本使用

1. **包含腳本**

   確保在你的 HTML 文件中包含 `backgroundEffect.js` 腳本：

    ```html
    <script type="module">
        import backgroundEffect from 'https://thed0ublec.github.io/ParticleBackground/package/backgroundEffect.js';
        backgroundEffect.init();
    </script>
    ```

    或者，使用 Cloudflare Pages URL：

    ```html
    <script type="module">
        import backgroundEffect from 'https://background-dhy.pages.dev/backgroundEffect.js';
        backgroundEffect.init();
    </script>
    ```

2. **添加所需的圖像**

   確保所需的圖像（`sakura.png` 和 `star.png`）位於相應的 GitHub Pages 或 Cloudflare Pages 路徑下。圖像文件應直接放在相應的目錄下。如果將圖像放在不同的目錄，請相應地更新 `backgroundEffect.js`。

### 示例

以下是一個完整的示例，演示如何使用背景效果：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>測試背景效果</title>
    <style>
        body {
            position: relative; /* 確保主體內容正確定位 */
            z-index: 1; /* 確保主體內容在背景層上方 */
        }
    </style>
</head>
<body>
    <h1>測試1</h1>
    <script type="module">
        import backgroundEffect from 'https://thed0ublec.github.io/ParticleBackground/package/backgroundEffect.js';
        backgroundEffect.init();
    </script>
    <!-- 或者，使用 Cloudflare Pages URL -->
    <!-- <script type="module">
        import backgroundEffect from 'https://background-dhy.pages.dev/backgroundEffect.js';
        backgroundEffect.init();
    </script> -->
    <h1>測試2</h1>
</body>
</html>
```

### 自定義

你可以通過修改 `backgroundEffect.js` 文件來自定義粒子的數量、大小和其他屬性。

#### 更改粒子數量

要更改最大粒子數量，可以更新 `backgroundEffect.js` 文件中的 `maxParticles` 變量：

```javascript
const maxParticles = 100; // 增加或減少粒子數量
```

#### 更新粒子圖像

要為粒子使用不同的圖像，請在 `backgroundEffect.js` 文件中更新 `createParticle` 和 `updateParticleImages` 函數以引用新圖像。

## 許可證

此項目根據 MIT 許可證授權。

---

## 貢獻

如果你發現任何問題或有改進建議，請隨時在 [GitHub 倉庫](https://github.com/TheD0ubleC/Background) 中提出問題或提交拉取請求。

## 聯繫方式

如有任何問題或查詢，請聯繫 [TheD0ubleC](https://github.com/TheD0ubleC)。
