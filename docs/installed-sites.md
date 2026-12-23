# Installed sites

Every site that loads the widget. After each widget release, open each live URL
and check the bubble and panel. Keep this list current: add a row when you add
the tag to a site, remove it when you take it out.

All sites load the moving major tag `@1`, so a 1.x release reaches them without
editing the sites. A site pinned to an exact version says so in its row.

| Repo | Live URL | File with the tag | Options | Notes |
| --- | --- | --- | --- | --- |
| `tiennm99/penny-pincher-provider` | https://tiennm99.github.io/penny-pincher-provider/ | `src/routes/+layout.svelte` (SvelteKit) | defaults | Live |
| `tiennm99/usefulhacks` | https://tiennm99.github.io/usefulhacks/ | `layouts/_partials/custom/head-end.html` (Hugo) | defaults | Live |
| `tiennm99/awesome-ai-dev-tools` | https://awesome-ai-dev-tools.pages.dev/ | `site/index.html` | defaults | Live |
| `tiennm99/aboutme` | https://tiennm99.github.io/aboutme/ | `scripts/build-pages.js` (demo page) | defaults, own build from Pages | Simple-setup demo, Live |
| `tiennm99/double-click-test` | https://tiennm99.github.io/double-click-test/ | `index.html` | defaults | Live |
| `tiennm99/programming-fengshui` | https://tiennm99.github.io/programming-fengshui/ | `index.html` | defaults | Live |
| `tiennm99/test-deeplink-sms` | https://tiennm99.github.io/test-deeplink-sms/ | `index.html` | defaults | Live |
| `tiennm99/timshow` | https://tiennm99.github.io/timshow/ | `docs/index.html` | defaults | Live |
| `tiennm99/xr2s25fe` | https://tiennm99.github.io/xr2s25fe/ | `index.html` and the 6 other pages | defaults | Live |
| `tiennm99/ai-labs` | https://tiennm99.github.io/ai-labs/ | `index.html` | defaults | Live; the root page only, not the sub-apps |
| `tiennm99/loldle` | https://tiennm99.github.io/loldle/ | `web/src/app.html` | defaults | Live |
| `tiennm99/thptqg` | https://tiennm99.github.io/thptqg/ | `web/src/app.html` | defaults | Live |
| `tiennm99/sudoku-solver` | https://tiennm99.github.io/sudoku-solver/ | `index.html` | defaults | Live |
| `tiennm99/exchange-rate-export` | https://exchange-rate-export.vercel.app/ | `src/app/layout.js` (Next.js) | defaults | Live |
| `tiennm99/thuvienhoangphap` | https://tiennm99.github.io/thuvienhoangphap/ | `layouts/partials/docs/inject/head.html` (Hugo) | defaults | Live |
| `tiennm99/nocturne` | https://tiennm99.github.io/nocturne/ | `exampleSite/layouts/_partials/head/custom.html` (Hugo) | defaults | Live; the theme demo only |
| `tiennm99/ocrot` | https://tiennm99.github.io/ocrot/ | `layouts/partials/head.html` (Hugo) | defaults | Live; the file is a copy of the theme's, so update it with the theme |
| `bymiti/mtmath` | https://bymiti.github.io/mtmath/ | `src/app.html` (SvelteKit) | defaults | Live; its Content-Security-Policy lists the script, Worker and avatar hosts |
| `bymiti/mtchemistry` | https://bymiti.github.io/mtchemistry/ | `src/app.html`, synced from `bymiti/mtmath` | defaults | Live; its Content-Security-Policy lists the script, Worker and avatar hosts |
| `bymiti/mtphysics` | https://bymiti.github.io/mtphysics/ | `src/app.html`, synced from `bymiti/mtmath` | defaults | Live; its Content-Security-Policy lists the script, Worker and avatar hosts |
| `bymiti/mtbiology` | https://bymiti.github.io/mtbiology/ | `src/app.html`, synced from `bymiti/mtmath` | defaults | Live; its Content-Security-Policy lists the script, Worker and avatar hosts |
| `bymiti/mtinformatics` | https://bymiti.github.io/mtinformatics/ | `src/app.html` (SvelteKit) | `data-offset="248"` | Live; its Content-Security-Policy lists the script, Worker and avatar hosts; the offset clears the step player on phones |
| `tiennm99/sokoban` | https://tiennm99.github.io/sokoban/ | `index.html` | `data-position="bottom-left"`, `data-offset="16"` | Live; clears the d-pad |
| `mtstd/tilt-maze` | https://mtstd.github.io/tilt-maze/ | `index.html` | `data-offset="80"` | Live; clears the start hint |
| `mtstd/rubik` | https://mtstd.github.io/rubik/ | `index.html` | `data-position="top-left"` | Live; clears the panel buttons |
| `tiennm99/demo-gitlab-mirror` | https://tiennm99.gitlab.io/demo-gitlab-mirror/ and https://tiennm99.github.io/demo-gitlab-mirror/ | `docs/index.html` | defaults | Live; edit the GitLab source, never the GitHub mirror |
| `tiennm99/laisaochodung` | https://tiennm99.github.io/laisaochodung/ and https://laisaochodung.pages.dev/ | `index.html` | `data-offset="96"` | Live; hidden on the driving screen, and `public/_headers` allows the script, Worker and avatar hosts |
| `tiennm99/noitu` | https://noitu.miti99.dev/ | `web/src/app.html` | `data-position="top-right"`, `data-offset="170"` | Live; clears the word input and the lobby buttons |
| `tiennm99/vngeoguessr` | https://vngeoguessr.vercel.app/ | `src/app/layout.js` (Next.js) | `data-position="bottom-left"`, `data-offset="114"` | Live; clears the Skip button and the guess map controls |
| `tiennm99/rplace` | https://rplace.tiennm99.workers.dev/ | `src/index.html` | `data-position="bottom-left"`, `data-offset="80"` | Live; clears the draw toolbar and the colour strip |
| `tiennm99/loto` | https://tiennm99.github.io/loto/ and https://lootoo.web.app/ | `web/src/app.html` | `data-position="top-left"`, `data-offset="24"` | Live; web version only, not the Android app |
