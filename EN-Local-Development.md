[[Home|Português]] · **English** · [[DE-Home|Deutsch]] · [[ES-Home|Español]]

# Local development

## Running

You don't need to install anything besides a static server. With Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`. Claude Code users have the `portfolio` preset in `.claude/launch.json`
(port 8080).

## Verifying a change

1. Reload without cache: the browser tends to keep old CSS and HTML (it happened with GitHub Pages too).
2. Test **both themes** and all **4 languages**.
3. Test at phone width (about 375px) and confirm there is **no horizontal scrolling**.
4. Open the console and confirm there are **no errors**.
5. For color changes, check AA contrast (4.5:1 for text) in both themes.
6. If you touch any text, make sure the key exists in all 4 languages and that `node --check assets/js/i18n.js` passes.

## Tips

- `favicon.png` (128×128) and `og-image.png` (1200×630) were generated with Python and Pillow, in the site's palette.
- Specs and plans for each overhaul are in `docs/superpowers/specs` and `docs/superpowers/plans`.
