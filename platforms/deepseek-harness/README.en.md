# DeepSeek Harness

[简体中文](README.md) · [English](README.en.md) · [All platforms](../../README.en.md#installation)

## Installation

Use the native remote MCP settings in DeepSeek Harness. Select Streamable HTTP, enter `https://connect.startnoow.com/api/mcp`, and select OAuth. If your Harness uses configuration overlays, add the [StartNoow server entry](startnoow-connect.patch.yml) to your existing `cordis.patch.yml`. A custom host needs the MCP manager and credentials provider.

## Sign-in and verification

The overlay requests read access to all four products. Sign in through the authorization entry in Harness. Production sign-in and product calls are being verified.

[Harness MCP manager](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/mcp/mcp-manager/README.md) · [MCP OAuth options](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/mcp/mcp-client/README.md#oauth)
