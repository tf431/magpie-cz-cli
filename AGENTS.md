# AGENTS.md

How `magpie-cz-cli` is built, for whoever maintains it and for AI agents working
on it. What users read is [README.md](README.md) and
[README.zh-CN.md](README.zh-CN.md) — keep the two in step with each other, and
keep this file English.

## Shape

An **agent plugin** for magpie, not a provider plugin. magpie has no wiring of
its own for cz-cli; a package whose `package.json` says `magpie.agent` gives it
one. magpie compiles the module (`internal/agentplug`, in moejs, in magpie's
own process) and makes the agent it describes an `Agent` beside the built-in
ones — Agents page, `magpie cz-cli`, model picker, stash/restore, Usage.

```
export const agent = { id, name, bin, dir, config, format, model, prefix, icon, effort, notice }
export function connect({ gateway, models }) { … }
```

**The entry exports exactly one function.** magpie calls *every* function the
module exports as a plugin, so helpers stay unexported (an object, like `agent`,
is not called). No imports, no Node APIs: the module runs in moejs, not Node,
and anything it imported would have to be bundled.

## Files

| File | What it holds |
|---|---|
| `cz-cli.agent.js` | the descriptor, `modelEntry()`, `connect()` |
| `cz-cli.agent.test.mjs` | `bun test` unit tests, no network |
| `package.json` | npm metadata; `magpie.agent` names the module |
| `README.md` / `README.zh-CN.md` | what users read |

## What cz-cli is, and where its model goes

cz-cli is ClickZetta Lakehouse's agent CLI: an OpenCode TUI (vendored, patched)
with ClickZetta's tools, system prompt and branding. It keeps every LLM it can
use in `~/.clickzetta/llm.json` — an OpenCode config (`$schema`
`https://opencode.ai/config.json`) — and hands that file to OpenCode as
`OPENCODE_CONFIG` (`packages/cz-cli/src/bootstrap/opencode-injection.ts`,
`applyAgentRuntimeInjection`). Its active model is that file's top-level
`model`, `<entry>/<model id>` (`native-config.ts`, `setActiveModel`), and
`packages/core/src/model-selection.ts` only takes a `config.model` whose entry
and model really exist.

The provider schema is OpenCode **v1**'s (`packages/core/src/v1/config/provider.ts`):

- `provider.<id>`: `name`, `npm`, `api`, `env`, `options.{baseURL, apiKey}`, `models`
- each model: `name`, `tool_call`, `reasoning`, `attachment`, `temperature`,
  `limit` (`{context, output}` — **both are required when `limit` is there**),
  `modalities.{input, output}`, `cost`, `options`, `variants`

So this plugin writes one provider of its own, `magpie`, and lets magpie write
`model` as `magpie/<magpie model id>`. `agent.prefix` is `magpie/`; `agent.model`
is the key path `model`.

### Slashed model ids

A magpie model id can hold a slash: `deepseek/deepseek-chat`, or a routing
group's `group/fast`. cz-cli splits a model ref at its **first** slash
(`parseModelRef` in `packages/core/src/model-selection.ts`; cz-cli's
`validateModelRef` in `native-config.ts` does the same), so `magpie/group/fast` is entry `magpie`, model `group/fast` — the
`models` key stays the full id. Tested in a sandbox: `cz-cli agent run` on
`magpie/deepseek/deepseek-chat` reached that model.

### Why one whole object under `provider.magpie`

`connect` returns `{"provider.magpie": {…}}`, not leaf keys. magpie stashes
what that key held before its first write and puts it back on Disconnect, so a
user's own entry named `magpie` (unlikely but possible) comes back whole; and
each catalog change rewrites the block as one unit, so models that left magpie's
catalog leave cz-cli's list too. cz-cli's own writers keep what they don't
understand: `writeLlmEntries` (`native-config.ts`) preserves an entry whose
reduced view is unchanged, `models` map included, so `cz-cli agent llm add`
beside this does not clobber the catalog. Verified: adding another entry left
`provider.magpie.models` and `model` intact, and magpie still read the agent as
connected.

### What `connect` gets, and what each field becomes

`connect({ gateway, models })`:

- `gateway.v1` (`http://127.0.0.1:3425/v1`) → `options.baseURL`; cz-cli's
  `@ai-sdk/openai-compatible` appends `/chat/completions`
- `gateway.key` (`magpie-cz-cli`) → `options.apiKey`
- each of `models` (`{id, name, context, output, images, efforts}`) → a
  `models[id]` entry: `name` (id when unnamed), `tool_call: true`,
  `reasoning` = has `efforts`, `attachment` = `images`, `modalities` (image
  input when `images`), and `limit` only when **both** `context` and `output`
  are known

`npm` is `@ai-sdk/openai-compatible`, which cz-cli bundles
(`BUNDLED_PROVIDERS` in `packages/opencode/src/provider/provider.ts`); the bare
name in a config is rewritten only for ClickZetta's own package, so nothing
else needs the env stub.

`effort: true` gives the agent magpie's own effort field: the level is kept in
magpie (`provider.SetAgentEffort`) and asked for on the gateway's requests, so
cz-cli needs no key for it and no restart.

`ua` is deliberately absent: cz-cli sends `User-Agent: opencode/<version>`
(`packages/opencode/src/session/llm/request.ts`, `USER_AGENT`). Usage is named
by the gateway key `magpie-cz-cli` instead, which is why README says Usage names
cz-cli.

### Not done, on purpose

- **No `own()` export.** It would list cz-cli's other providers' models in the
  picker, but cz-cli's ClickZetta entry keeps no `models` map — OpenCode
  discovers those at runtime from the gateway's `/v1/models`
  (`packages/opencode/src/provider/provider.ts`, the `clickzetta` loader) — so
  `own()` would show a misleading half-list. magpie's default still offers the
  currently set own model as an option.
- **No `library` places.** cz-cli does read instructions/MCP, but magpie's
  Library wiring for it is untested; add it only with a real check.

## Testing

The repository is https://github.com/tf431/magpie-cz-cli. Clone it, then add
the folder:

```sh
git clone https://github.com/tf431/magpie-cz-cli.git
magpie plugin add ./magpie-cz-cli
```

Unit tests:

```sh
bun test
```

End-to-end, in a throwaway HOME so the real magpie's files are untouched (this
was the check for 0.1.0; magpie 0.1.5910, cz-cli 2.0.10):

```sh
# a fake OpenAI-compatible upstream on 127.0.0.1:18081, answering
# GET /v1/models and POST /v1/chat/completions (stream and not)
export HOME=/tmp/czt/maghome
magpie provider add fake url=http://127.0.0.1:18081/v1 key=sk-fake models=fake-model
magpie plugin add /path/to/magpie-cz-cli
MAGPIE_ADDR=127.0.0.1:3455 magpie serve &        # keep MAGPIE_ADDR on every command
MAGPIE_ADDR=127.0.0.1:3455 magpie cz-cli fake/fake-model
cat "$HOME/.clickzetta/llm.json"                  # provider.magpie + model
HOME=/tmp/czt/maghome CLICKZETTA_TEST_HOME=/tmp/czt/maghome cz-cli agent run "say hi" --dangerously-skip-permissions
MAGPIE_ADDR=127.0.0.1:3455 magpie usage today     # names cz-cli
```

`MAGPIE_ADDR` must be on `magpie cz-cli` too: the wiring takes its address from
`gateway.URL()` (`settings.GatewayAddr()`), so without it the file names the
default 3425 while the sandbox listens elsewhere.

Checks worth repeating when the module changes:

1. `magpie cz-cli <model>` writes `provider.magpie` and `model`; a user's own
   entry and model survive, and `magpie cz-cli disconnect` restores them.
2. `magpie sync` after a catalog change rewrites `provider.magpie.models`.
3. `cz-cli agent llm show` reads the entry as `openai-compatible` with
   `base_url` and a masked key; `cz-cli agent llm add` preserves the block.
4. `cz-cli agent run` reaches the gateway (Usage names cz-cli) and answers.
5. `magpie cz-cli` shows the model and `effort`, no drift.

## Style

Conventional commits (`feat:`, `fix:`, `docs:`, …). Repo code, comments, docs
and commit messages in English; the Chinese README is a translation, not a
second source of truth. MIT, as `LICENSE` says.
