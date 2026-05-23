# 新增嵌入式组日报周报填写工具

## 1. 变更说明

本次变更新增嵌入式组日报/周报合并填写工具，并补齐后续 Git/PR 流程规范。

主要内容：

1. 新增 `嵌入式组-日报周报填写工具_v1.0.html`。
2. 支持日报和周报模式切换。
3. 内置嵌入式组成员名单。
4. 沿用硬件组产品/项目列表。
5. 保留 A-F 财务任务类别和任务标签。
6. 支持钉钉日志纯文本复制。
7. 支持 Markdown 下载。
8. 支持日报/周报必填校验、工时合计和周报类别统计。
9. 新增项目 Git/PR 执行规范、Issue 模板和 PR 模板。
10. 归档 OpenSpec change，并生成正式规格。

## 2. 风险等级

L1

判定理由：本次变更新增静态 Web 工具和流程文档，不影响固件运行逻辑、设备行为、通信协议、Flash/NVM、RTOS、OTA 或量产配置；但会影响组内日报/周报填写方式和财务分类标签使用，因此按常规风险处理。

## 3. 关联 Issue / Spec

- Issue：待创建，草稿见 `docs/issues/embedded-report-template-tool.md`
- OpenSpec：`openspec/specs/embedded-report-template/spec.md`
- 归档 change：`openspec/changes/archive/2026-05-23-embedded-report-template-tool/`

## 4. 影响范围

1. 嵌入式组日报/周报填写流程。
2. 钉钉日志复制文本格式。
3. Markdown 归档文件格式和命名。
4. 项目后续 Git 分支、Issue、PR、Review 和验证要求。
5. 不影响现有硬件组日报/周报工具。

## 5. 资源变化

无固件 RAM / Flash / Stack / Heap / NVM / 外设资源变化。

本次为静态 Web 页面和文档变更。

## 6. 测试情况

已完成：

1. HTML 脚本语法检查通过。
2. Chrome 浏览器自动化验证通过：
   - 日报填写。
   - 日报必填校验。
   - 日报工时合计。
   - 日报 Markdown 下载文件名。
   - 周报填写。
   - 周报类别统计。
   - 周报必填校验。
   - 周报 Markdown 下载文件名。
   - 钉钉复制状态。
3. `openspec validate embedded-report-template-tool --strict` 在归档前通过。
4. `openspec validate --all --json` 在归档后通过。
5. 用户手动试用确认没有问题。

未完成：

1. 当前仓库尚未配置 CI。
2. 当前本机未安装 GitHub CLI，Issue 和 PR 需要通过网页创建，或安装 `gh` 后创建。

## 7. 风险说明

潜在风险：

1. 财务分类标签被后续误改。
2. 钉钉日志粘贴格式与部分员工使用习惯不一致。
3. 后续变更绕过 Issue/PR 流程。

规避方式：

1. `AGENTS.md` 和 OpenSpec 正式规格中明确 A-F 分类不得随意修改。
2. PR 模板要求说明影响范围和测试情况。
3. 后续功能变更从 `develop` 拉 feature 分支，通过 PR 合入。

回滚方式：

1. 回滚新增 HTML 文件即可恢复到无嵌入式组工具状态。
2. 如流程模板不适用，可在后续 PR 中调整 `.github` 模板和 `docs/git-pr-workflow.md`。

## 8. AI 使用说明

使用了 AI 辅助：

1. 梳理硬件组模板内容。
2. 生成 OpenSpec proposal、design、spec 和 tasks。
3. 实现嵌入式组静态 Web 页面。
4. 执行浏览器自动化验证。
5. 归档 OpenSpec change。
6. 整理 Git/PR 流程规范和模板。

AI 输出已由用户手动试用确认，并通过本地验证。

## 9. Review 关注点

请重点关注：

1. A-F 任务类别和任务标签是否保持原口径。
2. 钉钉复制文本是否适合组内日报/周报阅读。
3. Markdown 下载内容是否满足归档需求。
4. OpenSpec 归档后的正式规格是否完整。
5. Git/PR 流程规范是否适合当前项目试点执行。
