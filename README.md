# 3d-engine
- own ray caster engine in TypeScript using 2d canvas

# Usage
- `npm install`
- `npm start` - webpack dev server on http://localhost:8004
- `npm run build` - type check, lint, tests + production build into `dist/`
- `npm run typecheck` - type check only (the dev server transpiles via esbuild without type checking)
- `npm run lint` - [oxlint](https://oxc.rs/docs/guide/usage/linter)
- `npm test` / `npm run test:watch` - [Vitest](https://vitest.dev/) unit tests

# Controls
- arrows / WASD - move and turn
- Space / Ctrl - shoot

# Known issues
- `npm audit` reports [GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm) in `braces` (via `webpack-dev-server` → `http-proxy-middleware` → `micromatch`). No patched version exists yet; it only affects the local dev server proxy patterns (not used here), so it is safe to ignore until a fix is released.

## Nasazení

- `npm run upload` – build a nahrání `dist/` na FTP do `/www/subdom/app/3d-engine/` = https://app.makuderovi.cz/3d-engine/
- balíček [`wedos-upload`](https://github.com/LorDOniX/wedos-upload), cíl v `package.json` pod klíčem `wedosUpload`, přístup na FTP v proměnných prostředí `WEDOS_FTP_HOST`, `WEDOS_FTP_USER`, `WEDOS_FTP_PASSWORD`
- nahrávají se jen změněné soubory (stav serveru v `build-data/upload.json`, patří do gitu); `npx wedos-upload --dry-run` vypíše změny, `--full` nahraje vše
