# CAT Command

[![Live demo](https://img.shields.io/badge/Live%20demo-0d9488?style=for-the-badge&logo=vercel&logoColor=white)](https://cat-prep-liard.vercel.app)
[![Run locally](https://img.shields.io/badge/Run%20locally-4f46e5?style=for-the-badge&logo=gnubash&logoColor=white)](#60-second-quickstart)
[![Report bug](https://img.shields.io/badge/Report%20bug-dc2626?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tauseef666-ctrl/CAT-PREP/issues/new)
[![Star on GitHub](https://img.shields.io/badge/Star%20on%20GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Tauseef666-ctrl/CAT-PREP)

CAT Command is a local-first CAT (Common Admission Test) preparation web app built with Next.js, TypeScript, and Tailwind CSS. It covers notes, practice questions, PYQs, mock tests, revision, and a daily study planner, and keeps progress in the browser's `localStorage` with no account or backend.

> Independent and non-commercial. Not affiliated with the IIMs. Verify official exam details on `iimcat.ac.in`.

![CAT Command landing page](docs/screenshot.png)

_CAT Command landing page, live at [cat-prep-liard.vercel.app](https://cat-prep-liard.vercel.app)._

## Who it's for

CAT aspirants who want to study and track progress in one place without creating an account. If you are preparing for QA, DILR, or VARC and want a daily plan, practice, PYQs, revision, and mock analysis on your own device, open the live deployment or run the app locally.

Contributors are welcome: [Good first issues](docs/GOOD_FIRST_ISSUES.md) lists five scoped places to start.

## 60-second quickstart

Requirements: Node.js 18.17 or newer and npm. No `.env` file is required.

```bash
git clone https://github.com/Tauseef666-ctrl/CAT-PREP.git
cd CAT-PREP
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and select **Start Preparing**. The five-step `/onboarding` flow (You, Time, Subjects, Style, Roadmap) builds the study plan used across the app. Every step has defaults; course, college, and city can be left blank.

To check a production build:

```bash
npm run typecheck
npm run build
npm run start
```

There is no automated test suite yet. Typecheck and production build are the checks run before each release.

## What it does

- **Learn**: syllabus browser with notes, rules, formulas, examples, self-checks, and revision scheduling for each topic.
- **Practice**: topic questions, timed sets, DILR set browser, RC trainer, and past-year questions.
- **Analyze**: mistake notebook, accuracy and speed metrics, readiness score, sectional mix, and weekly report.
- **Revise**: spaced revision queue, formula sheet, and personal notes.
- **Test**: topic tests, sectionals, and full mocks with a timed exam interface and post-test analysis.
- **Plan**: daily plan and weekly planner built from recorded progress, available time, and weak areas.
- **PWA**: installable manifest, service worker, and `/offline` fallback page.
- **Local state**: progress, bookmarks, notes, and attempts stay in `localStorage`. Use `/settings` to copy the current state as JSON to the clipboard or erase all data.

<details>
<summary>App map (routes)</summary>

| Route                                                     | Purpose                                                                   |
| --------------------------------------------------------- | ------------------------------------------------------------------------- |
| `/`                                                       | Landing page and calls to action                                          |
| `/onboarding`                                             | Five-step setup that builds the study plan                                |
| `/dashboard`                                              | Mission card, readiness gauge, stats, revision due, next test             |
| `/today`                                                  | Today's plan runner built from `buildDailyPlan`                           |
| `/learn`                                                  | Syllabus browser (`sections → chapters → topics`)                         |
| `/learn/[section]/[chapter]/[topic]`                      | Topic page: concept, rules, formulas, examples, self-check, revision      |
| `/practice`                                               | Question runs (free and timed), DILR sets, mixes                          |
| `/reading`, `/rc-lab`                                     | RC trainer: external-article reader and timed passage runs                |
| `/pyq`                                                    | Past-year question browser with filters, reveal, bookmark, mistake log    |
| `/tests`, `/tests/[id]`, `/tests/[id]/analysis`           | Mock center, timed exam interface, post-test analysis                     |
| `/revision`                                               | Due-for-revision queue using spaced repetition                            |
| `/mistakes`                                               | Mistake notebook with retry and master flow                               |
| `/quick`, `/time-pressure`, `/challenge`                  | 10-minute chunk, countdown drills, daily hard question                    |
| `/planner`                                                | Weekly planner fed by weakness analysis                                   |
| `/analytics`, `/report`                                   | Trends, sectional mix, XP, habits, weekly report                          |
| `/notes`, `/formulas`                                     | Personal notes and formula sheet                                          |
| `/videos`, `/resources`                                   | Curated video links and past-paper PDF links, each with a `verified` flag |
| `/bookmarks`, `/search`, `/profile`, `/settings`, `/more` | Utilities and preferences                                                 |
| `/syllabus`, `/cat-exam`, `/strategy`                     | Public syllabus, exam pattern, and strategy pages                         |

</details>

## Content integrity

Content rules are part of the codebase, not marketing copy:

- **No invented questions or data**: PYQs, questions, statistics, and passages appear only when real and verifiable. Nothing is added to inflate volume.
- **Resources carry a `verified` flag**: unverified videos show an "unverified link" chip and unverified resources show a "verify" chip. A video without a stored URL links to a YouTube search instead of a guessed URL.
- **Past-paper PDFs are checked**: entries added through `scripts/verify-media.mjs` are kept only when the URL returns a PDF response.
- **No pirated material**: paid books and courses are named, never copied.

## Tech stack

- **Next.js 14** (App Router, `src/` layout) with **React 18** and **TypeScript**
- **Tailwind CSS 3.4** with CSS variables for light and dark themes
- **Client state**: React context store (`useStore()`) persisted to `localStorage` under `catcommand:state:v1`
- **PWA**: manifest at `/manifest.webmanifest`, service worker in `public/sw.js`, offline route at `/offline`
- **Content pipeline**: source files in `src/lib/content/*`, verification and build helpers in `scripts/`

### Core logic

- `src/lib/store/AppProvider.tsx`: state shape, persistence, and mutator actions
- `src/lib/engine/planner.ts`: `buildDailyPlan` and `quickMode`
- `src/lib/engine/readiness.ts`: `readinessIndex` and `sectionalReadiness`
- `src/lib/engine/metrics.ts`: `overallMetrics`, `sectionMetrics`, revision due list
- `src/lib/engine/testBuilder.ts`: `buildTest`, presets, attempt scoring, next-test suggestion
- `src/lib/engine/achievements.ts`: badge evaluation
- `src/lib/content/*`: syllabus, questions, videos, formulas, and resources consumed by the engines

Pages that call `useSearchParams` are wrapped in `<Suspense>` for Next.js 14 prerendering.

## Deploy

The app is live at [cat-prep-liard.vercel.app](https://cat-prep-liard.vercel.app) and builds with the standard Next.js build command, so it can be deployed to Vercel or any Node.js host that runs `npm run build` and `npm run start`.

`src/app/robots.ts` and `src/app/sitemap.ts` read `NEXT_PUBLIC_SITE_URL` (defaulting to the live URL above) for the sitemap and robots.txt URLs. Set it to your own origin when deploying elsewhere.

## Design docs

`docs/architecture.md` is a design proposal for future accounts, sync, a CMS, and a resource-verification dashboard. None of that backend exists in the current app.

## Roadmap (not built)

- Server sync (Supabase) so progress is not tied to one browser.
- Adaptive mock scheduling that prompts a full sit-down mock at the right band.
- Offline analytics export beyond the current JSON clipboard copy.

## Contributing

Issues and pull requests are welcome. Read [Good first issues](docs/GOOD_FIRST_ISSUES.md) for five scoped tasks, keep changes focused, and run `npm run typecheck` and `npm run build` before opening a PR. Found a bug? [Open an issue](https://github.com/Tauseef666-ctrl/CAT-PREP/issues/new) with steps to reproduce.

If CAT Command is useful for your preparation, consider [starring the repository](https://github.com/Tauseef666-ctrl/CAT-PREP) so other aspirants can find it.

## Social preview

GitHub does not pull the repository social preview from the code. Download [docs/social-preview.png](docs/social-preview.png) (1280×640) and upload it in **Settings → Social preview**.

## License

[MIT](LICENSE) © 2026 Tauseef Khan
