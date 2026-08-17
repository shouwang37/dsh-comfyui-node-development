# dsh-comfyui-node-development

**DeepSeek Harness (DSH) plugin** that packages a distilled, bilingual (中文/English) guide to
**ComfyUI custom node development** as the runtime skill `comfyui-node-dev`.

Any DSH agent can load the skill on demand — it teaches the node class contract
(`INPUT_TYPES`, `RETURN_TYPES`, `CATEGORY`, `FUNCTION`), node registration and lifecycle,
datatypes, hidden/flexible inputs, lazy evaluation, list processing, frontend JavaScript
extensions, i18n, node documentation, and the V1 → V3 migration.

> Content is summarized from the official ComfyUI documentation
> ([docs.comfy.org](https://docs.comfy.org/custom-nodes/overview), Chinese mirror at
> [docs.comfy.org/zh](https://docs.comfy.org/zh/custom-nodes/overview)). It is a study aid, not a
> replacement for the official docs.

## Features

- **One skill, everything**: `comfyui-node-dev` — load it in any conversation that touches
  ComfyUI custom nodes.
- **Deep-dive references**: `assets/skill/references/` ships `backend.md`, `frontend.md`,
  `datatypes.md`, and `links.md` for detail work.
- **Human-readable summaries**: `docs/SUMMARY.zh.md` and `docs/SUMMARY.en.md`.
- **Zero runtime dependencies**: the plugin only registers a runtime skill via `ctx.skills`;
  peer dependencies are the two DSH packages every profile already has
  (`@deepseek-ai/cordis`, `@deepseek-ai/dsh-skill`).

## Install into DSH

Requires a DSH profile (e.g. `web`). From the checkout directory:

```bash
# local path
dsh plugin --profile web add "file:C:/path/to/dsh-comfyui-node-development"

# or from GitHub once released
dsh plugin --profile web add "github:shouwang37/dsh-comfyui-node-development"
```

Then restart the DSH web server (or the profile's process manager). The plugin mounts as the
profile layer `comfyui-node-dev` and registers the `comfyui-node-dev` skill.

## Usage

Start any conversation and ask, for example:

- "帮我写一个 ComfyUI 自定义节点" / "Write a ComfyUI custom node"
- "ComfyUI 节点的 INPUT_TYPES 怎么写？" / "How does INPUT_TYPES work?"
- "怎么给 ComfyUI 节点加前端 JS 扩展？" / "How do I add a JS extension?"
- "把这段节点代码从 V1 迁移到 V3" / "Migrate this node to the V3 API"

The agent loads the skill automatically when the task matches its `whenToUse` guidance.

## Development

```bash
pnpm install
pnpm build        # tsc -> lib/
pnpm smoke        # smoke test: registers the skill against a stub context
```

## Repository Layout

```text
.
├── src/                     # plugin source (Cordis plugin entry + skill registration)
├── assets/skill/            # skill body + references shipped to agents
├── docs/                    # human-readable summaries (zh/en)
├── cordis.patch.yml         # DSH bundle patch (profile layer mount)
├── package.json             # dsh.bundle declared here
└── scripts/smoke.mjs        # smoke test
```

## License

MIT — see [LICENSE](LICENSE).

## Related

- Official docs: <https://docs.comfy.org/custom-nodes/overview>
- ComfyUI source: <https://github.com/comfyanonymous/ComfyUI>
- Official custom node examples: <https://github.com/Comfy-Org/ComfyUI_examples_custom_node>
