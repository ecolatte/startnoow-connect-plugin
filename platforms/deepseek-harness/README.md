# DeepSeek Harness

[简体中文](README.md) · [English](README.en.md) · [全部平台](../../README.md#安装)

## 安装

使用 Harness 自带的远程 MCP 支持。选择 Streamable HTTP，填写 `https://connect.startnoow.com/api/mcp`，用 OAuth 登录。支持配置覆层的 Harness 可将 [StartNoow 服务条目](startnoow-connect.patch.yml) 追加到已有的 `cordis.patch.yml`，保留原有条目。自定义宿主需要加载 MCP 管理器和凭据服务。

## 登录与验证

覆层默认申请四个产品的读取权限。配置后从 Harness 的授权入口登录。生产登录和产品调用仍在验证。

[DeepSeek Harness MCP 管理器](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/mcp/mcp-manager/README.md) · [MCP OAuth 配置](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/mcp/mcp-client/README.md#oauth)
