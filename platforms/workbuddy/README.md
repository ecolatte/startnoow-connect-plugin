# WorkBuddy

[简体中文](README.md) · [English](README.en.md) · [全部平台](../../README.md#安装)

## 安装

`connector-meta.json` 和 `mcp.json` 使用 WorkBuddy 的连接器格式，通过 WorkBuddy 云端发起 MCP OAuth 动态注册。连接器默认申请四个产品的读取权限。

开发者可从此目录生成平台上传包。

```sh
zip -r StartNoow-Connect-WorkBuddy.zip connector-meta.json mcp.json icon.svg
```

企业版管理员可按企业版文档配置自定义 MCP 连接器。开放平台的连接器走平台提交与分发流程。

## 登录与验证

启用连接后，WorkBuddy 在浏览器发起 StartNoow 授权。WorkBuddy 云端回调登记及实际产品调用仍在验证。

[WorkBuddy 连接器规范](https://open.workbuddy.cn/docs/connector) · [企业版连接器管理](https://cloud.tencent.com/document/product/1831/134453)
