# huangguoX · HGhubX 分支

基于 [zxsos/HGhubX](https://github.com/zxsos/HGhubX) 的跨平台短剧客户端，使用 Tauri 2、React 和 Rust。本仓库独立维护，保留上游 HGhubX 应用标识；与上游的关系及本地改动见 [UPSTREAM.md](UPSTREAM.md)。

## 获取与使用

本仓库尚未发布 Release。需要安装包时，请区分[上游发行版](https://github.com/zxsos/HGhubX/releases)与本仓库源码构建，两者的代码和签名分别维护。

应用提供分类浏览、搜索、播放、收藏和观看记录，包含播放线路、代理设置及网络诊断。媒体来自第三方站点，本项目不提供或托管音视频文件，也不提供下载功能。

## 开发

需要 Node.js 20.19+ 或 22.12+、pnpm，以及 Rust 1.90 或以上版本；桌面构建还需对应系统的 [Tauri 开发依赖](https://v2.tauri.app/start/prerequisites/)。

~~~sh
git clone https://github.com/ani13-teach/huangguoX.git
cd huangguoX
pnpm install --frozen-lockfile
pnpm app:dev
~~~

~~~sh
pnpm build
pnpm app:build
~~~

`pnpm build` 检查 TypeScript 并构建前端；`pnpm app:build` 构建当前系统的桌面程序。Android 和 iOS 需要各自 SDK、签名及宿主环境，入口见 [package.json](package.json) 和 [.github/workflows/](.github/workflows/)。

## 升级与数据

收藏、观看记录和偏好使用 `hghubx_*` 存储键，旧 `hghub_*` 数据在同一 WebView 存储空间内迁移。更换应用标识或安装签名时，需单独迁移数据。

网络设置使用 `HGHUBX_PROXY` 等环境变量，兼容原 `HGHUB_*` 名称。提交反馈前请遮蔽代理凭据和媒体直链。本分支的问题请提交到本仓库。

## 许可与来源

沿用上游 [PolyForm Noncommercial 1.0.0](LICENSE)，授权用于非商业目的；商业分发、广告变现、收费会员及收费服务使用需取得额外授权。此项目的许可包含非商业限制。

Required Notice: Copyright (c) 2026 HGhubX contributors (https://github.com/zxsos/HGhubX)

分发源码或修改版时保留上述声明及许可证全文或链接。媒体内容的授权由相应权利人决定，软件许可证未授予媒体内容的使用权。
