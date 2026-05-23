# 项目协作规范

## 1. 文档语言

1. 没有特殊要求的情况下，所有 Markdown 文档内容必须使用中文生成，不要使用英文。
2. OpenSpec 校验必需的固定标记可以保留英文，例如 `Requirement`、`Scenario`、`GIVEN`、`WHEN`、`THEN`、`MUST`、`SHALL`。

## 2. OpenSpec 工作流

1. 非 trivial 的行为变化必须先创建 OpenSpec change，再进入实现。
2. 没有经过人工 Review 的 OpenSpec change，不允许进入正式实现。
3. `/opsx:apply` 前必须确认 `proposal.md`、`specs/`、`design.md`、`tasks.md` 已完成并通过 Review。
4. 实现阶段必须先读取对应 `openspec/changes/<change-id>/` 下的 artifacts，再按 `tasks.md` 顺序实现。
5. 实现过程中如果发现 `proposal/spec/design/tasks` 不完整、冲突或过期，必须先更新 artifact，再继续写代码。
6. 完成实现后必须运行测试和 `openspec validate --all --json`。
7. 变更合并或取消后必须 archive，避免已完成 change 长期停留在 `openspec/changes/` 根目录。

## 3. Change ID 命名

1. Change ID 必须使用 kebab-case。
2. 推荐格式为 `<verb>-<domain>-<intent>`。
3. 推荐动词包括：`add`、`update`、`fix`、`remove`、`refactor`、`migrate`、`deprecate`。
4. 一个 change 只解决一个主要问题；如果名称需要用 “and” 连接，通常应拆分。

## 4. Artifact 编写规范

1. `proposal.md` 必须说明问题、方案、范围、非目标、影响范围、风险、回滚方案和待确认问题。
2. `specs/` 只描述外部可观察行为，不写类名、函数名、内部实现或具体库选择。
3. 每个 requirement 必须至少包含一个可测试 scenario。
4. 涉及失败模式或边界条件时，必须补充负向或边界 scenario。
5. `design.md` 用于说明技术方案、取舍、兼容性、安全、失败模式、可观测性和回滚策略。
6. `tasks.md` 必须小粒度、可验证、按依赖顺序排列，并使用 `- [ ]` checkbox 格式。
7. 每个涉及 spec scenario 的实现任务，原则上都应有对应测试或明确的手动验证任务。

## 5. Review 规则

1. Review 顺序是先审 OpenSpec artifacts，再审代码 diff。
2. Proposal Review 重点检查问题是否真实、范围是否清楚、风险和回滚是否明确。
3. Spec Review 重点检查 requirement 是否描述行为、scenario 是否可测试、是否覆盖边界条件。
4. Design Review 重点检查方案、兼容性、迁移、安全、失败模式和可观测性。
5. Tasks Review 重点检查任务是否小粒度、可独立验证、是否覆盖所有 scenario。
6. Implementation Review 重点检查代码是否严格实现 spec，是否引入 spec 未定义的新行为。

## 6. 当前项目约束

1. 当前项目是嵌入式组日报/周报模板工具，第一版以静态 Web 页面为主。
2. 现有硬件组日报/周报 HTML 工具是重要参考，不应在未明确要求时修改。
3. A-F 任务类别和现有任务标签是财务研发费用统计口径，不能随意改名、删除或替换。
4. 钉钉日志复制是第一版的主要输出路径，Markdown 下载是辅助路径。

## 7. Git 与 PR 流程

1. 禁止直接在 `main` 分支提交功能变更；功能开发必须通过独立分支和 PR 合入。
2. 项目采用轻量分支模型：`main` 作为正式版本分支，`develop` 作为日常集成分支，功能分支使用 `feature/<change-id>`。
3. 每个功能 PR 必须关联 Issue；试点阶段如果远端 Issue 尚未创建，必须先在 PR 描述中说明临时关联的 OpenSpec change，并尽快补齐 Issue。
4. 每个 PR 必须标记风险等级：`L0`、`L1`、`L2`、`L3`。
5. 普通工具类或静态页面功能默认按 `L1` 处理；只改文档、注释或说明可按 `L0` 处理。
6. 涉及固件运行逻辑、通信协议、Flash/NVM、RTOS、低功耗、OTA、Bootloader、量产配置或现场客户版本的变更，默认不低于 `L2`。
7. PR 描述必须包含变更说明、风险等级、关联 Issue/Spec、影响范围、资源变化、测试情况、风险说明、AI 使用说明和 Review 关注点。
8. PR 合并前至少需要 1 名 Reviewer 明确 Approve；`L2/L3` 变更必须由模块 Owner 或高级工程师 Review。
9. PR 合并前必须记录验证结果；没有 CI 时，必须写清楚人工验证、浏览器验证、OpenSpec 校验或其他替代验证。
10. 未说明测试情况、风险等级或关联关系的 PR 不允许合并。
