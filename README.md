# DocFlow Agent API 文档站

这是 DocFlow Agent API 文档站。站点使用 Docflow API 的 Mint 主题、蓝色和亮暗色 Logo。接口请求地址以 OpenAPI 的 `servers` 为准。

## 本地预览

在本目录运行：

```bash
mint validate
mint dev --port 3026
```

## 内容维护

- `docs.json` 定义 Guides、API 和更新日志三个页签。
- `guides/access.mdx` 保存合同审核标准版的通用接入说明。
- `api-reference/contract-standard/` 保存从《agent接口设计.html》迁移的标准版接口清单和各接口正文。正文包含字段含义、请求和返回示例、错误码及处理方式。
- `openapi/contract-standard.yaml` 为单文件 OpenAPI 规格。API 页通过 MDX 的 `openapi` 属性关联操作。改动方法、路径、请求参数或状态码时同步更新规格和对应页面。响应体的详细字段以各接口正文为准。
- `changelog.mdx` 是首版 Release Note，发布日期在正式上线时补充。

## 发布

1. 后续文档 PR 以 `ichaozai/docflow-docs` 仓库的 `docflow-agent-docs` 为目标分支。用 `online-docs-kit check` 验证源码。
2. 用公司 GitLab 流水线按文档提交构建静态站，推送测试镜像。部署清单配置独立的测试资源和内网域名。
3. 在测试站验收三个页签、接口页面和更新日志。从 `/build-info.json` 核对文档提交和工具提交。
