# 星海 · Gemini Prism — 公开产物仓库

此仓库**只存放构建产物**：不含源码、不含 Android 工程、不含签名材料。源码在私有仓库 `gemini-prism-src`，由 GitHub Actions 构建后推送至此。

## 在线玩

| 入口 | 内容 |
|---|---|
| https://cmrpcmr1-boop.github.io/gemini-prism-colossus/2d/ | **2D 版《星海：生态战略沙盒》**（最新） |
| https://cmrpcmr1-boop.github.io/gemini-prism-colossus/ | 3D 版《Gemini Prism 星际巨像阵营战》v1.0.6 |
| https://cmrpcmr1-boop.github.io/gemini-prism-colossus/playable.html | 3D 轻量直玩版 |

## 下载 APK

https://github.com/cmrpcmr1-boop/gemini-prism-colossus/releases/latest/download/xinghai.apk

- 包名 `com.luminacmrp.xinghai`
- 调试签名，可直接安装；覆盖更新请确保签名一致

## 更新方式

私有仓库 `gemini-prism-src` 推送到 `main` 后，Actions 自动构建 APK 并把站点产物推到这里（需配置 `DEPLOY_TOKEN`，见私有仓库 `docs/发布架构.md`）。
