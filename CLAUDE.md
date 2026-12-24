# Children's Ministry website, older version

**Superseded by [presby-kids-hub](https://github.com/joshuir/presby-kids-hub).** New features go there. This repository gets security updates only, for as long as its site stays online at https://childrens-ministry-website.vercel.app.

`AGENTS.md` and `.github/copilot-instructions.md` only point here. The setup guide is in `README.md`.

- **Commands:** `npm run dev`, `npm run typecheck`, `npm run lint`, `npm run build`, and `npm run build:static` for a static copy in `out/`
- **Stack:** Next.js 15, React 19, TypeScript 5 (not 7, which Next 15 does not support), Tailwind 3, Supabase, GSAP
- **Content:** pages read only through `lib/content.ts`, which uses Supabase when connected and the files in `content/` otherwise
- **Never** use the Supabase service key in the browser. Database rules in `supabase/schema.sql` decide access
- **Children's safety:** no child accounts or names, and group photos only with written consent
- Work on a branch and open a pull request. Run the four checks first

## Change log

- **24 December 2026:** Next.js 15.5.31 and other updates. Known weaknesses in packages: 16 to 0. `overrides` in `package.json` replaces old copies of PostCSS and Zod that other packages ask for. Added GitHub checks, licence notice and this file. `npm run lint` now calls ESLint directly
