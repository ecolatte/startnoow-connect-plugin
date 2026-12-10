# WorkBuddy

[简体中文](README.md) · [English](README.en.md) · [All platforms](../../README.en.md#installation)

## Installation

The WorkBuddy connector uses `connector-meta.json` and `mcp.json` to initiate dynamic MCP OAuth registration from the WorkBuddy cloud. It requests read access to the four products by default. Build an upload package from this directory.

```sh
zip -r StartNoow-Connect-WorkBuddy.zip connector-meta.json mcp.json icon.svg
```

Enterprise administrators can configure a custom MCP connector using the Enterprise instructions. Connectors on the Open Platform follow its submission and distribution process.

## Sign-in and verification

Once the connection is enabled, WorkBuddy opens StartNoow authorization in the browser. Registration of the WorkBuddy cloud callback and calls to the products are being verified.

[WorkBuddy connector documentation](https://open.workbuddy.cn/docs/connector) · [Enterprise connector settings](https://cloud.tencent.com/document/product/1831/134453)
