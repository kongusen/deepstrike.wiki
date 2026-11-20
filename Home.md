## 从你要构建的 Agent 开始

::: code-group

```bash [Python]
pip install deepstrike
```

```bash [Node.js / TypeScript]
npm install @deepstrike/sdk
```

```toml [Rust]
[dependencies]
deepstrike-sdk = "0.2"
```

```bash [WASM]
npm install @deepstrike/wasm
```

:::

| 你要构建…… | 从这里开始 |
| --- | --- |
| 理解 Agent 的运行时模型 | [Agent Process Runtime](Architecture-Agent-Process-Runtime) |
| 一个使用工具的 Agent | [Hello Agent](Getting-Started-Hello-Agent) |
| 一个拥有 Memory 或 Skill 的 Agent | [Agent 能力](Guides) |
| 一个多 Agent 工作流 | [动态工作流](Guides-Workflow) |
| 一个可恢复的长时间运行 Agent | [Session 与恢复](Guides-Session-Replay-And-Recovery) |
| 一个协作式 Agent 团队 | [Sub-Agent 与协作](Guides-Sub-Agents-And-Collaboration) |
| 完整 API | [参考](Reference) |

## 边做边学

[Research Brief Studio 课程](https://github.com/kongusen/deepstrike/tree/main/example) 用八个可运行等级逐步扩展同一个产品。

1. 使用来源和工具回答问题。
2. 跨 Session 召回持久事实。
3. 加载 Skill 和任务相关 Knowledge。
4. 响应 Signal 和变化中的输入。
5. 应用策略、审批和资源限制。
6. 让长时间运行的循环自定节奏并在之后唤醒。
7. 扇出给专业 Agent，验证结构化结果。
8. 让多个 peer 围绕同一个编辑任务协作。

每一级都有 TypeScript 和 Python 示例，并提供 `--dry-run`，无需 Provider 凭据即可验证接线。

## 文档渠道

- **VitePress**：运行 `npm run docs:dev` 本地预览，顶部可以切换中文和 English。
- **GitHub Wiki**：由 CI 根据 `docs/` 自动生成，见 [Wiki 同步说明](./wiki/README.md)。
