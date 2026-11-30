# Model Roster — `opencode-go`

Snapshot: 2026-11-29. Prices are USD per 1M tokens from the OpenCode model
catalog (`input` / `output`). Availability, context and prices can change.
Verify with:

```sh
opencode models
opencode api model.list --param "location[directory]=<workspace>"
```

This is a role map, not a benchmark. The roster is a hypothesis to validate
against real tasks.

## All models

| Model | Context | Output | In / Out | Best role |
|---|---:|---:|---:|---|
| `opencode-go/beam-free` | 1M | 131k | 0 / 0 | Long-context scout, first pass |
| `opencode-go/claude-haiku-5-5` | 1M | 128k | 0.10 / 0.50 | Verifier, documenter |
| `opencode-go/deepseek-v4-pro` | 1M | 384k | 0.66 / 1.98 | Backend/SQL reviewer, red team |
| `opencode-go/deepseek-v4.1-flash` | 1M | 384k | 0.15 / 0.60 | Default implementer, scout |
| `opencode-go/gemini-4-argon` | 1M | 65k | 4.00 / 20.00 | Vision, video, audio, PDF |
| `opencode-go/glm-5.3` | 1M | 131k | 1.40 / 4.40 | Architect, deep reasoning |
| `opencode-go/glm-5.3-flash` | 1M | 131k | 0.15 / 0.50 | Frontend scout, video |
| `opencode-go/gpt-5.6-luna` | 1.05M | 128k | 0.20 / 1.20 | Alternative code |
| `opencode-go/gpt-6-luna` | 1.05M | 128k | 0.10 / 0.50 | Cheap code/scout |
| `opencode-go/grok-4.7` | 500k | 500k | 2.00 / 6.00 | Adversarial review, security |
| `opencode-go/hungerg-free` | 1M | 65k | 0 / 0 | Free multimodal scout |
| `opencode-go/hy3` | 256k | 128k | 0.14 / 0.58 | Cheap generalist |
| `opencode-go/hy4` | 1M | 65k | 0.83 / 2.50 | Multimodal generalist |
| `opencode-go/hy4-flash-free` | 1M | 65k | 0 / 0 | Free multimodal scout |
| `opencode-go/hy4-preview` | 1M | 65k | 0.83 / 2.50 | Preview only |
| `opencode-go/iceman-contributor-free` | 262k | 131k | 0 / 0 | Free text scout |
| `opencode-go/kimi-k2.7-code` | 262k | 262k | 0.95 / 4.00 | Code specialist |
| `opencode-go/kimi-k3` | 1M | 1M | 3.00 / 15.00 | Premium long-context reasoning |
| `opencode-go/kimi-k3.1-pro` | 1M | 1M | 2.00 / 10.00 | Premium architect |
| `opencode-go/longcat-2.5` | 1M | 262k | 0.30 / 1.20 | Long context, cheap |
| `opencode-go/mimo-v2.6-flash` | 1M | 131k | 0.14 / 0.28 | Cheap media scout |
| `opencode-go/mimo-v2.6-pro` | 1M | 131k | 0.44 / 0.87 | Media/audio/video reviewer |
| `opencode-go/minimax-m3` | 1M | 131k | 0.30 / 1.20 | Generalist |
| `opencode-go/minimax-m3.1-flash` | 1M | 512k | 0.15 / 0.60 | Long output scout |
| `opencode-go/muse-spark-1.2-contributor` | 1M | 131k | 0.10 / 0.20 | Cheap multimodal |
| `opencode-go/muse-spark-1.3-contributor` | 1M | 131k | 0.10 / 0.20 | Cheap multimodal |
| `opencode-go/qwen3.7-plus` | 1M | 65k | 0.40 / 1.60 | Generalist |
| `opencode-go/qwen3.8-flash` | 1M | 131k | 0.15 / 0.47 | Cheap scout |
| `opencode-go/qwen3.8-max` | 1M | 131k | 2.00 / 6.00 | Code/reasoning |
| `opencode-go/qwen4-max` | 1M | 262k | 1.50 / 4.50 | Coordinator/architect |
| `opencode-go/step-5-preview` | 1M | 65k | 1.00 / 2.70 | Visual reasoning preview |

## Default roster by tier

### Fix (3)

| Role | Model |
|---|---|
| Coordinator | `opencode-go/qwen4-max` |
| Implementer | `opencode-go/deepseek-v4.1-flash` |
| Verifier | `opencode-go/claude-haiku-5-5` |

### Common (4)

| Role | Model |
|---|---|
| Coordinator | `opencode-go/qwen4-max` |
| Main implementer | `opencode-go/kimi-k2.7-code` |
| Specialist | `opencode-go/deepseek-v4-pro` |
| Verifier | `opencode-go/claude-haiku-5-5` |

### Complex (10)

| Role | Model |
|---|---|
| Coordinator | `opencode-go/qwen4-max` |
| Obsidian context | `opencode-go/deepseek-v4.1-flash` |
| Skills/standards | `opencode-go/claude-haiku-5-5` |
| Frontend scout | `opencode-go/glm-5.3-flash` |
| Backend/SQL scout | `opencode-go/deepseek-v4-pro` |
| Infra/CI scout | `opencode-go/qwen3.8-max` |
| Frontend implementer | `opencode-go/kimi-k2.7-code` |
| Backend implementer | `opencode-go/deepseek-v4.1-flash` |
| Visual verifier | `opencode-go/gemini-4-argon` |
| Test/security verifier | `opencode-go/grok-4.7` |
| Documenter (optional) | `opencode-go/claude-haiku-5-5` |

## Cost policy

- Default to cheap/free models for scouting and context mapping.
- Use premium models only for architecture, visual verification, or high-risk review.
- `gemini-4-argon` only when image, video, audio or PDF is actually in scope.
- `kimi-k3`/`kimi-k3.1-pro` only when the 1M output or deep reasoning is required.
- Use at least six cheap/free agents in the complex tier.
- Do not use ten premium agents for a routine task.

## Model diversity

The complex tier intentionally uses different families: Qwen, DeepSeek, Claude,
GLM, Kimi, Gemini and Grok. Consensus between different families is more useful
than five runs of the same model, but it is still not proof.

## Revalidation

Before locking a roster, run the test plan in `tests/test-plan.md` on real tasks.
Record quality, time, cost, conflicts and missed context. Update this file only
with evidence.
