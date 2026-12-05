# 上线方式

站点就一个 `index.html`，没有构建步骤。APK 146MB，别和页面放一起。

## 方案一：GitHub Pages + Releases（推荐）

APK 走 Release 附件，页面走 Pages，都免费，单文件上限 2GB。

1. 在 `Aruo1228/PRISM` 仓库建一个 release，tag `v1.1.31`
2. 把 `deliver/Prism-1.1.31.apk` 作为附件上传（146MB，Release 支持到 2GB）
3. 把本目录（`docs/`）推到仓库，Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`，目录 `/docs`
4. 等一分钟，地址是 `https://aruo1228.github.io/PRISM/`

页面里的下载链接已经写成：

```
https://github.com/Aruo1228/PRISM/releases/download/v1.1.31/Prism-1.1.31.apk
```

如果仓库名或 tag 变了，全局替换这一行就行。

## 方案二：Netlify Drop（最快，不碰命令行）

1. 打开 https://app.netlify.com/drop
2. 把本目录整个拖进去（只有 index.html，几 KB）
3. 立刻拿到 `xxx.netlify.app` 域名，免费额度 100GB/月

APK 还是放 GitHub Release、蓝奏云或 123 网盘，页面里的链接换成对应地址。Netlify 单文件限制 100MB，146MB 的 APK 传不上去。

## 方案三：Cloudflare Pages + R2

页面放 Pages（单文件 25MB 限制，页面够用），APK 放 R2（10GB 免费存储，出站流量免费）。R2 需要绑一张卡做验证，免费额度内不扣费。

## 国内访问

GitHub Pages 在国内时快时慢。要稳的话：

- 页面用 Netlify 或 Cloudflare Pages 做镜像
- APK 放蓝奏云（免费、国内快，但下载页有广告，直链会变）
- 或者两个下载按钮：GitHub 主链接 + 网盘备用

## 校验

上传完 Release 后，把 SHA-256 写进 release 说明：

```
DE0AD127715D6D535B8BB5A6B639820EBE1F3F6D43FBE3C96D72B1F60A5B8E4E
```
