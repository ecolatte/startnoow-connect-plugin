# Codex

[简体中文](README.md) · [English](README.en.md) · [全部平台](../../README.md#安装)

## 安装

在能访问 GitHub 的终端使用支持插件的 Codex CLI 和 Git，依次执行以下命令。

```sh
codex plugin marketplace add ecolatte/startnoow-connect-plugin
codex plugin add startnoow-connect@startnoow
```

添加插件源后，也可以从桌面端的「插件」打开 **StartNoow** 插件源并安装。

[下载 v0.1.3 ZIP](https://github.com/ecolatte/startnoow-connect-plugin/releases/download/v0.1.3/StartNoow-Connect-Codex-0.1.3.zip) · [Codex 插件文档](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)

## 登录与验证

新建 Codex 聊天，按提示登录 StartNoow。依次确认所需的 Project、Custom、财务和企业档案权限。可以先说「查看我能访问的 StartNoow 项目」核对连接。

通过公开仓库安装、生产登录和四个产品的调用均已在 Codex 客户端验证。

## 更新

运行 `codex plugin marketplace upgrade startnoow` 刷新插件源。
