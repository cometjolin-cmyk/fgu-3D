# 佛光科技設計學習群島

用 3D 小島介紹佛光大學應用科技與設計學院的互動網站。

## 功能

- 校園地標和八座學組小島
- 點擊島民對話，認識課程
- 自訂自己的果凍島民並在島上跳躍
- 混合兩種特徵，培育新生物
- 番茄鐘和成就裝飾

## 開始使用

需要 Node.js 20 以上。

```bash
git clone https://github.com/cometjolin-cmyk/fgu-3D.git ./fgu-3D
cd ./fgu-3D
npm install --legacy-peer-deps
npm run dev
```

打開 http://localhost:3000 。

`--legacy-peer-deps` 不能省，否則套件版本衝突，安裝會失敗。

建置正式版本：`npm run build`，結果在 `dist/`。

## 怎麼用

1. 拖曳轉動視角，滾輪縮放。
2. 點小島或下方選單認識各學組。
3. 點島民對話，或到工坊做自己的角色。

## 使用技術

Three.js、React、TypeScript、Vite

## 檔案說明

`src/data/islandsData.js`（學組內容）、`newsData.js`（消息）、`src/three/`（3D 場景）

## 已知限制

- 這是學生作品，課程和招生資訊以佛光大學官網為準。
- 另一個不用安裝的版本：[jelly-island-fgu-catd-3d](https://github.com/cometjolin-cmyk/jelly-island-fgu-catd-3d)。
