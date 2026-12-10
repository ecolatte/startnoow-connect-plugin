# StartNoow Connect for Codex

StartNoow Connect lets Codex work with the projects, client consultations, finances, and company records you can access in StartNoow. The plugin connects to StartNoow’s hosted MCP service. You sign in to StartNoow and approve access for each product.

## 安装

在终端添加 StartNoow 插件源，然后安装插件。

```sh
codex plugin marketplace add ecolatte/startnoow-connect-plugin
codex plugin add startnoow-connect@startnoow
```

在 Codex 桌面端也可以打开「插件」，从 **StartNoow** 插件源选择 **StartNoow** 并安装。安装后新建聊天，在插件提示中登录 StartNoow，并依次确认 Project、Custom、财务和企业档案的权限。

[Codex 插件源安装文档](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)

## 开始使用

- **Project**　查找项目和任务，记录讨论中的待办，或回顾昨天的项目进展。
- **Custom**　查找有权限的客户咨询、商机及相关记录。
- **财务**　读取财务连接状态，并按产品权限查询账务或处理草稿。财务确认由具备权限的人员在 StartNoow 财务页面完成。
- **企业档案**　在已授权的工作区查找企业长期记录。

可以先试「查看我能访问的 StartNoow 项目」，或「在 StartNoow 里回顾昨天的任务进展」。

## 更新与授权

运行 `codex plugin marketplace upgrade startnoow` 刷新插件源。业务数据的读写权限由各产品的角色和本次授权共同决定。

[管理连接和撤销授权](https://connect.startnoow.com/connections) · [StartNoow 官网](https://www.startnoow.com/) · [支持](https://www.startnoow.com/contact) · [隐私政策](https://www.startnoow.com/privacy) · [服务条款](https://www.startnoow.com/terms)
