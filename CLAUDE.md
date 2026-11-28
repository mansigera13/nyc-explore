# nyc-explore

Helps new New Yorkers find their community and niche: the right places, groups and rooms to build a network in NYC.

Status: skeleton only. Product scope is being defined through a user interview; see `docs/product.md` once it exists. Don't build features beyond what's specified there.

## Stack
- React 19 + TypeScript, built with Vite 8
- Node 26 LTS (pinned in `.nvmrc`; run `nvm use` in the repo)
- Linting: oxlint

## Commands
- `npm run dev`: dev server at http://localhost:5173
- `npm run build`: type-check (`tsc -b`) and production build. Run this to verify changes.
- `npm run lint`: lint

## Working rules
- Do it properly: no workarounds, version downgrades or silenced errors. If something is outdated or blocking, fix the root cause and explain it.
- Verify before calling work done: `npm run build` and `npm run lint` pass, and UI changes are checked in the browser.
- Keep TypeScript strict; avoid `any`.
