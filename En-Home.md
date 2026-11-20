## Start With The Agent You Need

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

| You want to build... | Start here |
| --- | --- |
| Understand the Agent runtime model | [Agent Process Runtime](En-Architecture-Agent-Process-Runtime) |
| A single tool-using Agent | [Hello Agent](En-Getting-Started-Hello-Agent) |
| An Agent with memory or skills | [Agent capabilities](En-Guides) |
| A multi-Agent workflow | [Dynamic workflows](En-Guides-Workflow) |
| A recoverable long-running Agent | [Sessions and recovery](En-Guides-Session-Replay-And-Recovery) |
| A peer-based Agent team | [Sub-Agents and collaboration](En-Guides-Sub-Agents-And-Collaboration) |
| The complete API surface | [Reference](En-Reference) |

## Learn By Building

The [Research Brief Studio curriculum](https://github.com/kongusen/deepstrike/tree/main/example) grows one product across eight runnable levels:

1. Ask questions with sources and tools.
2. Recall durable facts across sessions.
3. Load skills and task-specific knowledge.
4. React to signals and changing input.
5. Apply policies, approvals, and resource limits.
6. Pace a long-running loop and wake it later.
7. Fan out to specialists and verify structured results.
8. Bring peers together around a shared editorial task.

Every level has TypeScript and Python examples, plus a `--dry-run` path for validating wiring without provider credentials.

## Documentation Channels

- **VitePress**: run `npm run docs:dev` locally; switch between Chinese and English from the top navigation.
- **GitHub Wiki**: generated from `docs/` by CI; see [Wiki sync](https://github.com/kongusen/deepstrike/blob/main/docs/wiki/README.md).
