# Publishing a release

How to publish a new build of the dashboard to `github.com/Yogeshkum84/CoPilot-Dashboard`. Current release: **v20.2**.

## Repository layout

| Path | Purpose |
|---|---|
| `Copilot_Adoption_Dashboard_v20.2.html` | Current build — the only file users need |
| `README.md` | Landing page |
| `CHANGELOG.md` | Release notes, newest first |
| `EXPORT_GUIDE.md` | How to export each source file |
| `docs/` | Screenshots (synthetic data only) |
| `archive/` | Earlier builds (v6, v7, v8) and the v8 design document |
| `LICENSE` | MIT |

Keep one current build in the root. When a new version ships, move the previous HTML into `archive/`.

## Release checklist

- [ ] Version bumped in the HTML (`DASHBOARD_VERSION`, `<title>`, cover page, upload-screen card)
- [ ] `CHANGELOG.md` entry added; README version badge and quick-start file name updated
- [ ] Previous HTML moved to `archive/`
- [ ] Tested with **Use Sample Data**: every page opens, no red "Some panels could not be drawn" banner
- [ ] Screenshots in `docs/` taken from sample or synthetic data — **never a real tenant**

## Option 1 — command line

```bash
git clone https://github.com/Yogeshkum84/CoPilot-Dashboard.git
cd CoPilot-Dashboard
git checkout -b release/v20.2
git mv Copilot_Adoption_Dashboard_v8.html archive/        # previous build
cp ~/Downloads/Copilot_Adoption_Dashboard_v20.2.html .
git add -A
git commit -m "Release v20.2"
git push -u origin release/v20.2
```

Then open a pull request on GitHub and merge it into `main`.

## Option 2 — GitHub web

1. **Add file → Upload files**, drop the new HTML and updated docs, commit to a new branch, and open a pull request.
2. To move an old build: open it, choose **Edit**, and change the path to `archive/<file name>`.

## Option 3 — tag a release

**Releases → Draft a new release** → tag `v20.2` → title `v20.2 — Nexloft` → paste the CHANGELOG entry → attach the HTML file → **Publish**.

Direct download link for users:
`https://github.com/Yogeshkum84/CoPilot-Dashboard/raw/main/Copilot_Adoption_Dashboard_v20.2.html`
