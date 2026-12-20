# Research Map

An interactive map of Yizhou (Tyreal) Qian's published research: journal articles and conference proceedings papers, grouped into three overlapping themes. It appears on the [Publications & Resources](https://tyrealq.github.io/publications/) page and at [tyrealq.github.io/research-map](https://tyrealq.github.io/research-map/).

Each dot is a paper. Point at a dot to see its related papers, click it for a summary and a link, and use Map/Timeline to switch views.

## Files

| File | Purpose |
|---|---|
| `papers.yaml` | One entry per paper: title, short title (`handle`), authors, year, venue, link, one-sentence summary, abstract, and optional image |
| `themes.yaml` | The three themes, their colors, and the papers in each; `also:` places a paper in a second theme |
| `images/` | Card images, 900 px wide |
| `build.py`, `src/` | The program that draws the map |
| `.github/workflows/pages.yml` | Builds and publishes the map on every push to `main` |

## Add or edit a paper

1. Add an entry to `papers.yaml` and put its `key` under a theme in `themes.yaml`.
2. Build and preview (requires `pip install pyyaml`): `python build.py`, then open `site/index.html`.
3. Commit and push to `main`. The website shows the new map without any change to its own repository.

## How papers are linked

The build compares the words in each paper's title, summary, and abstract. A paper is linked to its three closest papers when their similarity score is at least 0.15 (`FLOOR` in `build.py`). In `themes.yaml`, `cut:` removes a link and `add:` creates one.

## Embed

```html
<div data-research-map></div>
<script src="https://tyrealq.github.io/research-map/research-map.js"></script>
```

## Credit

Built with [research-map](https://github.com/xuyiqing/research-map) by Yiqing Xu (MIT License, see `LICENSE`). This copy draws a larger overlapping map, follows the website's dark theme, shows card images at their full shape, and uses a higher link threshold than the template's 0.10.
