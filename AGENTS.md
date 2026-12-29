# AGENTS.md

Conventions for AI coding agents working on this project.

- **Next.js 16** (App Router), React 19, TypeScript strict, Tailwind v4 configured in `app/globals.css` (no `tailwind.config`).
- **pnpm only.** Dependencies use exact versions, without `^` or `~`.
- UI pieces live in `components/ui` (shadcn/ui); shared helpers in `lib`. Path alias: `@/*` → repo root.
- Oxfmt formats and ESLint lints: don't add Prettier.
- Before finishing: `pnpm format:check`, `pnpm lint`, `pnpm typecheck` and `pnpm build`.
