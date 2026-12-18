# Lucinuo Website System

Source for [Lucille Huang’s public website](https://lucinuo.github.io/). The bilingual site brings together research, publications, and selected interactive projects. It uses HTML, CSS, and JavaScript and runs on GitHub Pages without a build step.

## Visit the site

| Section | Link |
| --- | --- |
| Research | [Research overview](https://lucinuo.github.io/#my-research) · [Urolithin A](https://lucinuo.github.io/research/urolithin-a/) |
| Publications | [Citation and DOI records](https://lucinuo.github.io/publications/) |
| Projects | [Project index](https://lucinuo.github.io/projects/) · [Ink Current](https://lucinuo.github.io/ink-current/) · [Phase Shift](https://lucinuo.github.io/phase-shift/) · [Lighthouse](https://lucinuo.github.io/lighthouse/) · [Restaurant Rookie](https://lucinuo.github.io/four-shifts/) |
| About | [Background and contact](https://lucinuo.github.io/about/) |

## Repository layout

| Path | Contents |
| --- | --- |
| [`site/`](site/) | Files published by GitHub Pages |
| [`site/assets/`](site/assets/) | Shared styles, language and theme controls, and site behavior |
| [`tests/`](tests/) | Page and link checks, game tests, and browser checks |
| [`docs/`](docs/) | Release checklist and technical notes |
| [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) | Verification and GitHub Pages deployment |

## Local preview and checks

From the repository root, start a static server. Open [http://127.0.0.1:4181/](http://127.0.0.1:4181/).

```sh
python3 -m http.server 4181 --directory site
```

CI uses Node.js 24. Run the page, data, and game checks locally with:

```sh
node --test tests/site-validation.test.cjs tests/bearing-data.test.cjs tests/four-shifts-rules.test.mjs tests/four-shifts-art.test.mjs tests/ink-current.test.mjs tests/phase-shift.test.mjs
```

The browser checks for [Restaurant Rookie](tests/four-shifts-browser.test.mjs) and [Ink Current](tests/ink-current-browser.test.mjs) use Chrome. Set `CHROME_PATH` if Chrome is installed outside the default path, and set `SCREENSHOT_DIR` to an existing writable directory to choose where screenshots go.

## Publishing and private workspace

GitHub Actions publishes `site/` from `main`. Use the [release checklist](docs/release-checklist.md) before merging website changes.

The [Bearing case study](https://lucinuo.github.io/projects/bearing/) describes the design. The private app and its data live on a separate deployment. Existing workspace redirects preserve old entry points. See the [public and private workspace architecture](docs/private-workspace-architecture.md) for the boundary and migration policy.

## License

Copyright remains with Lucille Huang. A separate code or content license has not been selected. Background music was generated with Google Gemini (Lyria 3) and carries a SynthID watermark. No copyright is claimed over it.
