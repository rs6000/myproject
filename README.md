# 🚀 Docusaurus v3.9 + TailwindCSS v4 範例專案

這是一個完整的 **Docusaurus 3.8** 搭配 **TailwindCSS 4** 的設定範例，
並且支援 GitHub Pages 自動部署。


![demo](assets/images/demo.png)

---

## 📦 安裝流程

### 1️⃣ 建立新專案
```bash
npx create-docusaurus@latest mywebsite classic
cd mywebsite
```

### 2️⃣ 安裝必要套件
```bash
npm install tailwindcss @tailwindcss/postcss autoprefixer
```

### 3️⃣ 建立 Tailwind 設定檔
手動建立檔案：`tailwind.config.js`
```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./src/**/*.{js,jsx,ts,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

### 4️⃣ 建立 PostCSS 設定
建立檔案：`postcss.config.js`
```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
    autoprefixer: {},
  },
};
```

### 5️⃣ 建立 Tailwind CSS 檔案
建立檔案：`src/css/tailwind.css`
```css
@import "tailwindcss";
```

---

## ⚙️ 修改設定

### 編輯 `docusaurus.config.js`
```js
theme: {
  customCss: [
    './src/css/custom.css',
    './src/css/tailwind.css', // ✅ 新增 Tailwind
  ],
},
```

---

## 🧩 範例首頁

`src/pages/index.js`
```jsx
import React from "react";
import Layout from "@theme/Layout";
import Link from "@docusaurus/Link";

export default function Home() {
  return (
    <Layout>
      <div className="tailwind">
        <section className="min-h-screen flex flex-col items-center justify-center bg-gradient-to-r from-blue-500 to-purple-500 text-white text-center">
          <h1 className="text-5xl font-bold mb-4">Welcome to My Docusaurus</h1>
          <p className="mb-6 text-lg max-w-2xl">
            TailwindCSS v4 已成功整合進 Docusaurus v3.8！
          </p>
          <Link
            to="/docs/intro"
            className="px-6 py-3 bg-white text-purple-700 font-semibold rounded-lg shadow hover:bg-gray-200 transition"
          >
            前往 Docs
          </Link>
        </section>
      </div>
    </Layout>
  );
}
```

---

## 🚀 部署到 GitHub Pages

### 1️⃣ 修改設定
在 `docusaurus.config.js` 加入：
```js
url: "https://你的帳號.github.io",
baseUrl: "/你的-repo-name/",
projectName: "你的-repo-name",
organizationName: "你的帳號",
deploymentBranch: "gh-pages",
trailingSlash: false,
```

### 2️⃣ 執行部署
```bash
npm run build
npm run deploy
```

---

## 🤖 GitHub Actions 自動部署（可選）

建立 `.github/workflows/deploy.yml`
```yaml
name: Deploy Docusaurus to GitHub Pages
on:
  push:
    branches: [ main ]
jobs:
  build-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run build
      - run: npx docusaurus deploy --yes
```

---

## ✅ 驗證 Tailwind 是否生效
在首頁加上：
```html
<h2 className="text-3xl text-green-500">TailwindCSS 已啟用！</h2>
```

如果出現綠色字樣，代表設定成功 🎉

---

## 🧰 常見問題
- 如果 `npx tailwindcss init` 無法執行 → Tailwind v4 不再使用 init 指令。
- 若樣式衝突，可用限定範圍 `.tailwind` 容器包覆首頁內容。

---

Made with ❤️ by ChatGPT
