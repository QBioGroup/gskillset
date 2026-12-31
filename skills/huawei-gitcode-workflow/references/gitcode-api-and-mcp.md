# GitCode / AtomGit API、MCP 与代码协作

## 读取与认证

- 先核对仓库的命名空间、默认分支和权限。公开资源优先使用网页或文档支持的匿名读接口；接口需要授权时，通过使用中的客户端、已配置的受信任连接器或平台支持的认证流程授权。[AtomGit API 快速开始](https://atomgit-api-doc.atomgit.com/guide/1.quick-start.html)
- 使用目标操作所需的最小权限。通过客户端的凭据管理传递访问令牌，避免将凭据放进 URL、命令示例、日志或共享配置。凭据无效时按平台流程重新登录；权限不足时核对账号、项目角色和操作所需权限。[AtomGit 认证与鉴权](https://atomgit-api-doc.atomgit.com/guide/2.auth.html)
- MCP 的方法与参数以已连接服务的工具说明为准。优先使用所需的只读工具。若工具接口与官方 API 参数不一致，先核对文档和权限，再考虑使用同样受支持的接口完成已授权操作。[GitCode MCP Server](https://gitcode.com/atomgit-cli/gitcode-mcp-server)

## 从变更到 PR

1. 用 `git status --short` 核对工作区并保留现有修改。检查 fork 与上游的关系，报告中只记录去掉凭据或不公开部分的地址。以项目实际分支名为准。
2. 对齐基线，在独立分支组织变更。检查 diff、测试结果、第三方材料许可和提交范围。
3. 获得对应操作授权后，向明确的 fork 和分支推送。创建 PR 时核对上游 base 和 fork head，附变更范围、测试矩阵、性能基线与结果。
4. 核验远程提交和 PR 状态。实验分支、公开评论、合并、删除分支都有各自的外部影响，按用户给定的范围处理。
