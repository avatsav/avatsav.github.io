# Repository guidance

- **Templates:** Edit the root `layouts/`; `avatsav/themes/abhi-right-back` links back to the repository root. Keep client-side JavaScript limited to the theme preference and toggle. In `layouts/_default/baseof.html`, keep `theme_script.html` before `style.html` to avoid a flash of the wrong theme.
- **Content:** Follow [README.md](README.md) when creating pages or posts, adding responsive images, or generating social preview images. Use the TOML front matter in `archetypes/` as the starting point.
- **Validation:** After editing templates, run `pnpm run format`. For site changes, run the Hugo build command from [the deploy workflow](.github/workflows/ci.yml) and preview affected pages using the README's local server command. There is no automated test suite.
