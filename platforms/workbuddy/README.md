# WorkBuddy

`connector-meta.json` 和 `mcp.json` 使用 WorkBuddy 的连接器格式，通过 WorkBuddy 云端发起 MCP OAuth 动态注册。连接器默认申请四个产品的读取权限。

开发者可从此目录生成平台上传包。

```sh
zip -r StartNoow-Connect-WorkBuddy.zip connector-meta.json mcp.json icon.svg
```

从 WorkBuddy 开放平台提交连接器配置。WorkBuddy 云端回调需要在 StartNoow 登记，并完成真实账号授权验收。企业版管理员可按企业版文档配置自定义 MCP 连接器。

[WorkBuddy 连接器规范](https://open.workbuddy.cn/docs/connector) · [企业版连接器管理](https://cloud.tencent.com/document/product/1831/134453)
