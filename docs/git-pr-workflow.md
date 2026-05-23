# Git 与 PR 执行规范

## 1. 目标

本规范用于约束本项目后续 Git 提交、分支、Issue、PR、Review 和验证流程，避免直接在 `main` 上提交功能变更，并确保每次变更都能追溯到需求、规格和测试结果。

## 2. 分支模型

| 分支 | 用途 | 规则 |
|---|---|---|
| `main` | 正式版本分支 | 禁止直接提交功能变更，只接受 PR 或发布流程合入 |
| `develop` | 日常集成分支 | 功能完成后通过 PR 合入 |
| `feature/<change-id>` | 新功能开发分支 | 从 `develop` 拉出，完成后 PR 回 `develop` |
| `bugfix/<issue-id>` | 普通缺陷修复分支 | 从 `develop` 拉出，完成后 PR 回 `develop` |
| `hotfix/<issue-id>` | 紧急修复分支 | 从 `main` 拉出，修复后同步回 `develop` |

## 3. 标准流程

```text
OpenSpec change 或需求说明
        ↓
创建 Issue
        ↓
判断风险等级
        ↓
从 develop 创建 feature/bugfix 分支
        ↓
实现与本地验证
        ↓
提交 commit
        ↓
创建 PR 到 develop
        ↓
AI Review + 人工 Review
        ↓
验证通过后合并
        ↓
归档 OpenSpec change
```

## 4. 风险等级

| 等级 | 定义 | 本项目示例 | 最低要求 |
|---|---|---|---|
| `L0` | 不影响功能行为 | 文档、说明、注释、模板文字微调 | Issue + PR + 1 人 Review + 基础验证 |
| `L1` | 单工具或单页面常规功能 | 报表工具页面、表单校验、Markdown 输出 | Issue + PR + 1 人 Review + 浏览器/脚本验证 |
| `L2` | 影响多个模块或嵌入式关键资源 | 协议处理、低功耗、Flash/NVM、RTOS、通信链路 | 完整 OpenSpec + Owner Review + 专项测试 |
| `L3` | 影响发布、安全、升级、量产或现场稳定性 | OTA、Bootloader、签名验签、量产参数、客户现场版本 | 设计评审 + 高级工程师 Review + 实机/HIL 验证 + 放行 |

## 5. PR 必填信息

每个 PR 必须包含以下内容：

1. 变更说明：说明具体改了什么。
2. 风险等级：标记 `L0/L1/L2/L3`。
3. 关联 Issue / Spec：关联任务来源和 OpenSpec。
4. 影响范围：说明影响哪些页面、工具、模块、数据口径或用户流程。
5. 资源变化：嵌入式代码需说明 RAM/Flash/Stack/Heap/NVM/外设资源变化；纯 Web/文档变更可写“无”。
6. 测试情况：列出浏览器验证、脚本检查、OpenSpec 校验、CI 或人工验证结果。
7. 风险说明：说明潜在风险、规避方式和回滚方式。
8. AI 使用说明：说明 AI 参与了哪些环节，以及人工复核结果。
9. Review 关注点：提示 Reviewer 重点看什么。

## 6. 本次试点变更要求

`embedded-report-template-tool` 作为第一批试点变更，按 `L1` 常规风险执行。

本次 PR 应至少记录：

1. 关联 OpenSpec：`embedded-report-template`。
2. 变更内容：新增嵌入式组日报/周报静态页面，补充 OpenSpec 规范和项目协作规范。
3. 影响范围：组内日报/周报填写工具、钉钉日志复制文本、Markdown 下载文件。
4. 测试情况：
   - HTML 脚本语法检查通过。
   - Chrome 浏览器自动化验证通过。
   - `openspec validate --all --json` 通过。
   - 用户手动试用通过。
5. 资源变化：无固件 RAM/Flash/Stack/Heap/NVM/外设资源变化。
6. AI 使用说明：AI 参与需求梳理、OpenSpec artifact 生成、页面实现、验证脚本执行和文档整理；输出已由用户试用确认。

## 7. 暂未具备 CI 时的处理

当前仓库尚未配置 CI。没有 CI 时，PR 不应空缺验证说明，必须在 PR 描述中写明本地替代验证结果。

最小替代验证包括：

1. 对 Web 页面执行浏览器验证或手动验证。
2. 对 OpenSpec 执行 `openspec validate --all --json`。
3. 对脚本或页面执行语法检查。
4. 将验证命令和结果写入 PR 描述。
