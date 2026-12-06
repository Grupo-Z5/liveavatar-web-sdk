# liveavatar-web-sdk

pnpm + Turborepo monorepo (pnpm@9, Node >=22). Publishes `@heygen/liveavatar-web-sdk` and ships a Next.js demo.

## Commands

Run from repo root:

- Install: `pnpm install`
- Dev (all, parallel): `pnpm dev`; demo only: `pnpm demo`
- Build: `pnpm build` (build the SDK before the demo; demo imports it via `workspace:*`)
- Lint: `pnpm lint` (`--max-warnings 0`, warnings fail)
- Typecheck: `pnpm typecheck`
- Format: `pnpm prettier` (write) / `pnpm prettier:check`
- Test: `pnpm test` (vitest with coverage, SDK only)

## Structure

- `packages/js-sdk/src/index.ts`: SDK entry; rollup builds to `lib/` (cjs + esm + d.ts).
- `packages/js-sdk/src/LiveAvatarSession/`: session lifecycle, `SessionApiClient.ts`, events.
- `packages/js-sdk/src/VoiceChat/`, `QualityIndicator/`: voice chat and connection quality (LiveKit / WebRTC).
- `packages/js-sdk/src/test/`: vitest setup, mocks, utils.
- `apps/demo/app/`: Next.js app router; `app/api/*` are server routes (start/stop/keep-alive session, ElevenLabs TTS, OpenAI chat).
- `apps/demo/src/liveavatar/`: React context and hooks wrapping the SDK.
- `packages/eslint-config`, `packages/typescript-config`: shared configs (`@repo/*`).

## Environment

No `.env.example`. The demo reads config from `apps/demo/app/api/secrets.ts` (exported constants, not env vars): `API_KEY`, `API_URL`, `AVATAR_ID`, `VOICE_ID`, `CONTEXT_ID`, `LANGUAGE`, `ELEVENLABS_API_KEY`, `OPENAI_API_KEY`.

## Testing

- Tests are colocated: `packages/js-sdk/src/**/*.test.ts` (happy-dom env).
- Single file: `pnpm --filter @heygen/liveavatar-web-sdk exec vitest run src/VoiceChat/VoiceChat.test.ts`
- Watch: `pnpm --filter @heygen/liveavatar-web-sdk test:watch`

## Gotchas

- `secrets.ts` is git-tracked and contains non-empty values. Never commit real keys there or echo its contents.
- Husky pre-commit: blocks commits on `master`, runs prettier on staged files, then lint + typecheck + test. Work on a branch.
- Demo dev server uses port 3001 (`apps/demo/README.md` says 3000, which is stale).
- CI (`.github/workflows`, PRs to `master`): lint, typecheck, prettier:check, test, on Node 20.
- `pnpm typecheck` depends on `^build`, so it builds the SDK first.
- Both `package-lock.json` and `pnpm-lock.yaml` exist; use pnpm.
- `packages/js-sdk/dist` is gitignored; `lib/` is the published build output.
