# Radio+ Logo Repository

Radio+ index URL (served via GitHub Pages):

```
https://na-ji.github.io/radio-repository/index.min.json
```

The repository contains:

- `index.json` — human-readable Radio+ logo index (station names, aliases, and relative image URLs)
- `index.min.json` — minified copy, regenerated automatically from `index.json`
- `logos/` — station logo images (PNG/JPEG)

## Index format

```json
{
  "name": "Radio+ Logos",
  "logos": [
    { "name": "Europe 1", "aliases": ["Europe un"], "url": "logos/europe-1.png" }
  ]
}
```

Each station entry includes its name, optional aliases, and a relative link to its
logo image.

## Editing the index

Edit `index.json` directly. On push, a GitHub Actions workflow validates the JSON
and automatically regenerates `index.min.json`.
