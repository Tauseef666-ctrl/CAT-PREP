# Good first issues

Five contributor-sized tasks grounded in the current repository. None is a reported bug; each fills a gap visible in the code today. Open an issue or pull request referencing the task, keep the change scoped, and run `npm run typecheck` and `npm run build` before requesting review.

## 1. Add CI for typecheck and build

**Today:** There is no `.github/workflows` directory. `package.json` defines `typecheck` (`tsc --noEmit`) and `build` (`next build`), but nothing runs them on pull requests.

**Task:** Add a GitHub Actions workflow that runs on pushes to `main` and on pull requests. It should use Node.js 20 or newer, install with `npm ci`, then run `npm run typecheck` and `npm run build`. No secrets are needed.

**Done when:** The workflow passes on a pull request against the current code and fails when a type error is introduced.

## 2. Add JSON import in Settings to restore exported progress

**Today:** `src/app/settings/page.tsx` has an **Export data (JSON)** button that copies the current state to the clipboard, plus **Erase data**. There is no way to restore that JSON. State is stored under `catcommand:state:v1` in `src/lib/store/AppProvider.tsx`.

**Task:** Add an import control in Settings that accepts an exported JSON file or pasted JSON, validates that the parsed object has the expected `AppState` top-level fields, and restores it after an explicit confirmation. Invalid JSON or a missing field should show an error and leave current data untouched. Reuse the existing provider persistence path rather than writing a second storage format.

**Done when:** Exporting, erasing, importing the saved JSON, and reloading restores the plan, topic progress, notes, and bookmarks. A malformed file leaves current state unchanged.

## 3. Add a custom 404 page

**Today:** There is no `src/app/not-found.tsx`, so unmatched routes fall through to the default Next.js 404 screen.

**Task:** Add `src/app/not-found.tsx` with the CAT Command wordmark, a short message, and links to `/`, `/dashboard`, `/learn`, and `/syllabus`. Use the existing Tailwind tokens and components so light and dark themes match the rest of the app.

**Done when:** Visiting an unknown route such as `/does-not-exist` renders the branded page with working links and still returns HTTP 404.

## 4. Expose the media verification script as an npm script

**Today:** `scripts/verify-media.mjs` checks video candidates through YouTube oEmbed and past-paper URLs for PDF responses. It reads `scripts/tmp/videos-candidates.json` and `scripts/tmp/papers-candidates.json`, then writes `scripts/tmp/verified-videos.json` and `scripts/tmp/verified-papers.json`. No npm script runs it, and the README mentions the script only in Content integrity without documenting its inputs, outputs or usage.

**Task:** Add `"verify:media": "node scripts/verify-media.mjs"` to `package.json` and document usage in the README or a short doc under `docs/`: network access is required, the script rate-limits requests, and it rewrites the two `verified-*.json` files. Mention that failures are printed and excluded from the verified output.

**Done when:** `npm run verify:media` starts from the repo root, the docs explain its inputs and outputs, and `npm run typecheck` / `npm run build` still pass.

## 5. Add the first tests for the planner and readiness engines

**Today:** There is no test runner and no test files. Pure functions in `src/lib/engine/planner.ts`, `readiness.ts`, and `metrics.ts` take an `AppState` and content fixtures, which makes them testable without a browser.

**Task:** Choose a lightweight TypeScript test setup (for example Node's test runner with a TypeScript loader, or Vitest), add `npm test`, and write the first focused tests:

- `quickMode(10)` returns one or more blocks whose minutes sum to at most 10, and `quickMode(0)` returns no blocks.
- `readinessIndex(defaultState())` returns a score between 0 and 100 with all component fields defined.
- `buildDailyPlan` returns a non-empty plan for a default state with a 60-minute budget.

**Done when:** `npm test` runs in CI-ready form, the tests pass, and the README quickstart or Contributing section mentions the new command.
