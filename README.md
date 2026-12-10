# B站 Toy 项目优化 Skill

为 B站 Toy 项目编写、审查可执行的适配与优化 prompt，并在用户要求实际改造项目时按同一方法推进。

采用“真实上下文 → 可比较基线 → 分阶段验证 → 完整流程与故障恢复 → 验收 → 回退 → 证据交付”的任务书写法。

## 能做什么

- **写优化 prompt**：根据工程现状生成可直接交给执行 Agent 的任务书，明确目标、边界、步骤与验收。
- **Toy 平台适配**：检查内容 iframe、相对资源路径、入口、路由、最终构建包及平台能力。
- **Godot Web 优化**：分析初始化、WASM／PCK、首段依赖、拆包路线和缓存。普通 HTML 项目不套用 Godot 流程。
- **存档与移动端**：关注账号隔离、云档冲突、请求合并、限流、横屏／容器、软键盘和音频手势。
- **真实验证**：区分本地模拟、作者预览、正式平台和真机结果，避免把局部改善或缓存命中当成完整优化成功。

## 安装

下载本仓库，将其中的 `SKILL.md`、`agents/` 和 `references/` 放入 Codex 技能目录下的 `bilibili-toy-optimizer/` 文件夹：

```text
~/.codex/skills/bilibili-toy-optimizer/
├── SKILL.md
├── agents/openai.yaml
└── references/
```

Windows 默认位置为用户目录下的 `.codex\skills\bilibili-toy-optimizer\`。如果配置了其他技能目录，使用实际配置路径。

## 使用示例

```text
用 $bilibili-toy-optimizer 检查当前 Toy 项目，写一份加载优化 prompt。
```

```text
用 $bilibili-toy-optimizer 把这个 HTML 项目适配到 B站 Toy，完成本地验证。
```

```text
用 $bilibili-toy-optimizer 排查手机端云存档不同步，保留现有玩家数据，直接修复并验证。
```

用户只要求写 prompt 时，技能会输出任务书；明确要求改工程时才实施相应修改。上传、提交审核等操作按当前会话授权与工具实际要求处理。

## 文件说明

| 文件 | 内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 技能入口、任务分流、执行方法与交付要求 |
| [agents/openai.yaml](agents/openai.yaml) | 显示名称和默认调用提示 |
| [平台适配](references/toy-platform.md) | Toy 资源、SDK、存档、移动端与发布交接 |
| [Godot Web](references/godot-web.md) | Godot 加载、依赖、拆包与缓存 |
| [测量验收](references/measurement.md) | 指标定义、测试条件、统计口径和回退 |
| [Prompt 模板](references/prompt-template.md) | 可按项目裁剪的任务书结构 |
| [来源与更新](references/sources.md) | 官方核验入口、历史资料及适用边界 |

## 适用边界

这是自定义工程优化技能，不是 B站官方发布工具。平台额度、SDK 参数、引擎接口与线上状态需要按任务当时的证据核对；不会把历史项目的 10 MB、30% 提速或 140 MB 额度套给所有 Toy。

创建时已通过技能格式、内部引用及分发包完整性校验。技能检查不能代替具体项目的运行和真机验收。
