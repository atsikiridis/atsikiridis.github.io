# artemtsikiridis.com

Source of [artemtsikiridis.com](https://artemtsikiridis.com), built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (v1.2). In al-folio v1 the layouts, includes and styles come from Ruby gems (`al_folio_core` and the other `al_*` gems pinned in `Gemfile.lock`); this repository holds only the site's own content, configuration and a few deliberate overrides.

## Where things live

| What | File |
| --- | --- |
| Home page: position and affiliation (`subtitle`), contact lines under the photo (`more_info`), bio, number of news items, selected papers on/off | `_pages/about.md` |
| News items | `_news/announcement_N.md` |
| Publications (home page and `/publications/`) | `_bibliography/papers.bib`; `selected = {true}` puts a paper on the home page, `abbr` is its tag (a new conference paper gets the next C number) |
| Sections of the publications page | `_pages/publications.md` |
| Bold venue acronym in publication lists, e.g. (**EC**) | `_includes/hook/bib.liquid`, a hook that al-folio's bib layout calls; it bolds the last parenthesised part of `booktitle` |
| Service page | `_pages/service.md`: one `- **Venue**: years` bullet per venue; keep the `{: .service-cols}` line directly under each list (it gives the two columns and the line above the list's heading) |
| PDFs (papers, posters, theses) | `assets/pdf/` |
| Profile photo | `assets/img/prof_pic.jpg` (the 480/800/1400px WebP versions are generated at build time) |
| Profile links (ORCID, Scholar, LinkedIn, DBLP, arXiv) | `_data/socials.yml` |
| Browser-tab icon and iPhone home-screen icon | `assets/img/favicon.svg` (`icon` in `_config.yml`) and `assets/apple-touch-icon.png` (180×180, the same design with square corners; iOS rounds them) |
| Name, URL, site description (shown in search results and link previews), site-wide switches | `_config.yml` |
| Font (Nunito Sans) | loaded by `third_party_libraries.google_fonts` in `_config.yml`, applied by the `body` rule in `_sass/_themes.scss` |
| Light theme as the default (visitors can still switch to dark or to their system setting) | `assets/js/theme.js` (local override of the file shipped in `al_folio_core`; the only change is the fallback in `determineThemeSetting`, `"light"` instead of `"system"`) |
| Colours and small style additions (University of Warsaw palette, navy navigation bar, link colours, dark mode, publication tags, gold award button, service columns) | `_sass/_themes.scss` (local override of the file shipped in `al_folio_core`; after editing it, run the `overrides accept` command below) |

## Workflow

1. Work on a branch: `git switch -c <name>`.
2. Preview locally with Docker: `docker compose up`, then open <http://localhost:8080>. Run `docker compose pull` first after an al-folio upgrade. The preview reloads after content and style edits, but not after `_config.yml` edits: run `docker compose restart` for those.
3. When happy: `git switch master && git pull && git merge --no-ff <name> && git push origin master`.
4. The push to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch. Pushing any other branch deploys nothing.

Two things run on their own:

- Dependabot (`.github/dependabot.yml`) opens pull requests for new versions of the al-folio gems (weekly, one pull request) and of the GitHub Actions (monthly). Each runs the build without deploying. Before merging one that bumps `al_folio_core`, check out its branch and run the overrides audit below.
- On the first of each month, `.github/workflows/broken-links.yml` checks every link on the published site and opens (or updates) an issue labelled `broken-links` if any are broken. Run it at any time with `gh workflow run broken-links.yml`.

## Upgrading al-folio

Follow "Upgrading from a previous version" in al-folio's `docs/INSTALL.md`. Inside the running container:

```bash
docker compose exec jekyll bundle exec al-folio upgrade audit
docker compose exec jekyll bundle exec al-folio upgrade overrides audit
```

The second command reports when a newer `al_folio_core` has changed a file that the site overrides (`_sass/_themes.scss`, `assets/js/theme.js`); `.al-folio-overrides.yml` records the version last reviewed. After reviewing, or after editing an override yourself, record the current version with:

```bash
docker compose exec jekyll bundle exec al-folio upgrade overrides accept _sass/_themes.scss
docker compose exec jekyll bundle exec al-folio upgrade overrides accept assets/js/theme.js
```

For `assets/js/theme.js`, reviewing means copying the new upstream file and making the one-line change again.
