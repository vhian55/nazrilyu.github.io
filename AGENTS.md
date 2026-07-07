# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This is `nazrilyu.github.io`, a GitHub Pages user site. GitHub serves the repo's
files as a static website. As of now the repo contains only `README.md` — there is
no site content, build system, package manifest, or backing services yet.

### Environment
- No dependencies to install. There is no `package.json`, `Gemfile`, or other
  manifest, so the startup update script is intentionally a no-op.
- `node` and `python3` are preinstalled. Ruby/Jekyll are NOT installed; if the site
  later adds a `Gemfile`/`_config.yml` (Jekyll), install Ruby + Bundler and run
  `bundle exec jekyll serve` instead of the static server below.

### Running / previewing locally
For a plain static site (current state), serve the repo directory over HTTP:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/` (a directory listing until an `index.html` is
added). This mirrors how GitHub Pages serves the files.

### Lint / test / build
There are no lint, test, or build commands configured yet. Add this section's notes
once tooling is introduced.
