# Katelyn-mai.github.io

麦焮棋（Katelyn）的个人主页。撕纸拼贴风：牛皮纸底 + 荧光粉黄、撕纸边卡片、彩色胶带、手写笔刷、手绘涂鸦。

线上地址：<https://katelyn-mai.github.io/>

## 结构

```text
.
├── index.html      # 单页，CSS 内联在 style，JS 内联在 script
├── images/
│   ├── photo.jpg       # 首屏拍立得照片（已裁掉原图底部字幅）
│   ├── photo-1.jpg     # 随手拍：深夜歌单
│   ├── photo-2.jpg     # 随手拍：耳机、旧外套、老 DV
│   ├── photo-3.jpg     # 随手拍：Abbey Road 黑胶
│   └── photo-4.jpg     # 随手拍：唱片店
├── .nojekyll       # 关闭 Jekyll 处理，按静态文件直接发布
└── .gitignore      # 忽略本地截图、原始未裁剪照片
```

无构建步骤，浏览器直接打开 `index.html` 即可预览。

## 字体

全部来自 jsDelivr 上的 `@fontsource` 包，不使用 Google Fonts：

| 用途 | 字体 | 包 |
| --- | --- | --- |
| 标题、正文 | ZCOOL KuaiLe（站酷快乐体） | `@fontsource/zcool-kuaile@5.3.1` |
| 手写笔刷（Katelyn、来聊！、题字） | Ma Shan Zheng（马善政毛笔楷书） | `@fontsource/ma-shan-zheng@5.3.2` |
| 英文标签、序号 | Permanent Marker | `@fontsource/permanent-marker@5.2.5` |

## 改内容

- **换照片**：直接覆盖 `images/photo.jpg`（建议竖版，宽高比 4:5 左右，文件名不变即可）。
- **改文案**：搜 `<!-- =================` 定位板块，顺序是 Hero / About / Craft / Hobbies / Projects / Contact。
- **改配色**：`<style>` 顶部 `:root` 里的 `--kraft`（牛皮纸）、`--pink`（荧光粉）、`--yellow`（荧光黄）。
- **撕纸边**：由 `<filter id="torn">` 的 `feTurbulence` + `feDisplacementMap` 生成，`scale` 越大边缘越毛。

## 发布

```bash
git add -A
git commit -m "update"
git push
```

推送后约 1 分钟，GitHub Pages 自动更新。
