# Zero to Interpretability

A Quarto blog, published to <https://tanparhar.github.io> by GitHub Actions on every push to `main`.
How it fits into the challenge: see *Writing in public* in `~/Desktop/ml-interview-prep/PLAN-6-MONTH.md`.

## Write a post

1. Make a folder and copy a template into it:
   ```bash
   mkdir posts/2026-12-06-kickoff
   cp _templates/journey-post.qmd posts/2026-12-06-kickoff/index.qmd      # or technical-post.qmd
   ```
   Images go in the same folder: `![caption](plot.png)`.
   A Jupyter notebook works too: save it as `index.ipynb` with a first markdown cell holding
   the same front matter (`title`, `date`, `description`, `categories`, `draft`).
2. Keep `draft: true` while you write. Drafts never appear on the live site.
3. Preview with live reload: `quarto preview` (opens a browser; drafts are visible there).

## Publish

Delete the `draft: true` line, then:
```bash
git add -A && git commit -m "Post: <title>" && git push
```
The site updates 1–2 minutes later. Check the run under the repo's **Actions** tab if it doesn't.

## Code in posts

- **`.qmd` posts:** `{python}` cells run when *you* preview or render the post, using whatever Python is
  active (activate the ARENA venv for torch). The output is saved in `_freeze/`. Commit that folder;
  GitHub Actions uses the saved output and never runs your code.
- **`.ipynb` posts:** rendered with the outputs saved in the notebook. Nothing is re-run.

## Files

| Path | What |
|---|---|
| `_quarto.yml` | Site title, navbar, theme |
| `index.qmd` | Home page: the list of posts |
| `about.qmd` | About page, a draft until you write it (instructions inside) |
| `posts/` | One folder per post; `_metadata.yml` sets the author and freeze for all of them |
| `_templates/` | Post skeletons. Not published |
| `.github/workflows/publish.yml` | Renders the site and pushes it to the `gh-pages` branch |
