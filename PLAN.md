# OpenCode 2 migration plan

## Goal

Install and run OpenCode v2 through the documented `@opencode/cli` package while preserving CoCoon's interactive tmux agents, credential proxy, custom providers, and existing installations.

## Implementation

1. **Switch the toolbox package and handle v1 toolboxes**
   - In `packages/protocol/src/models.ts`, change `AGENT_TOOLS.opencode.npm` from `opencode-ai` to `@opencode/cli`; keep the tool ID and `opencode` binary unchanged. The existing `ImageService` installer and update checks will then use the new package automatically.
   - In `packages/server/src/updates.ts`, when `@opencode/cli` is absent, read the legacy `opencode-ai` version as OpenCode's installed version. This makes an existing v1 toolbox `outdated` rather than `unknown`, so the normal tools update rebuilds it with v2.
   - Do not add a workspace dependency or lockfile entry: OpenCode is installed dynamically into the shared toolbox, not into CoCoon's own `node_modules`.

2. **Adapt process launching to the v2 CLI**
   - In `packages/server/src/agents/manager.ts`, centrally add `--standalone` to every OpenCode launch, including persisted/custom profiles (unless an explicit `--server` is configured). This prevents the v2 shared background service from reusing another agent's environment/configuration and outliving CoCoon's tmux session.
   - Keep interactive `opencode` with `promptMode: 'arg'` and `promptFlag: '--prompt'`; do not switch to `run` or `mini`.
   - Remove the custom-provider `-m cocoon/<model>` argument produced in `packages/server/src/agents/adapters.ts`: the v2 root interactive command has no `-m` flag. The inline config's existing top-level `model` field must select the model instead.

3. **Generate native v2 provider configuration**
   - Update the OpenCode branch of `wireEndpoint` in `packages/server/src/agents/adapters.ts` to emit `update: 'disable'`, `share: 'disabled'`, top-level `model`, and `providers.cocoon` through `OPENCODE_CONFIG_CONTENT` (still supported by v2).
   - Replace `provider`/`npm`/`options` with `providers`/`package`/`settings`, using:
     - chat: `@opencode/ai/providers/openai-compatible`
     - Responses: `@opencode/ai/providers/openai-compatible/responses`
     - Anthropic Messages: `@opencode/ai/providers/anthropic-compatible`
   - Preserve the existing base-URL conventions (`/v1` appended only for Messages), model names, and `limit.context`/`limit.output`. Use `settings.apiKey: '{env:COCOON_LLM_API_KEY}'` for bearer-key OpenAI endpoints and x-api-key Anthropic endpoints; use `settings.authToken` for bearer-auth Anthropic endpoints. Keep the actual key out of the JSON and return no model CLI args.

4. **Add regression coverage and update documentation**
   - Update `packages/server/src/agents/adapters.test.ts` to assert the v2 shape and package for all three API styles, authentication variants, limits, absence of inline secrets, and absence of `-m`.
   - Add manager-level coverage that both the default and already-persisted OpenCode profiles receive `--standalone`, with and without a custom provider.
   - Add a legacy-package case to `packages/server/src/updates.test.ts` and assert the new package metadata in `packages/protocol/src/schemas.test.ts`.
   - Strengthen `tests/integration/toolbox.it.test.ts` to require `@opencode/cli` and `opencode --version` to be v2, retain the real agent-start smoke test, and add an OpenCode standalone/custom-provider start check.
   - Update the OpenCode row in `README.md` with `@opencode/cli`, standalone launching, and model selection through v2 inline config. Document that existing installations must run the tools update/rebuild. Leave `~/.config/opencode/AGENTS.md` and `~/.config/opencode/skills` unchanged; v2 still supports both.

## Verification

- Run `pnpm typecheck` and `pnpm test`.
- Run `pnpm test:integration` with Docker; verify a fresh toolbox reports OpenCode 2.x and an OpenCode TUI starts with a prompt.
- Upgrade a toolbox containing only `opencode-ai` and confirm it is offered as outdated, then replaced by `@opencode/cli` 2.x with no v1 package left.
- Smoke-test one chat, Responses, and Anthropic Messages custom provider through CoCoon, checking the selected model, endpoint path/auth header, and that no shared OpenCode background service or `-m` argument is used.

References: [OpenCode installation/CLI](https://opencode.ai/docs/), [CLI architecture](https://opencode.ai/docs/cli/), [v2 config](https://opencode.ai/docs/config/), and [v2 providers](https://opencode.ai/docs/providers/).
