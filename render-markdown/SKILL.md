---
name: render-markdown
description: Render a markdown file with full LaTeX math, images, tables, and code blocks in a browser pane using pandoc + MathJax + cmux
---

# Render Markdown Skill

Renders a markdown file as a styled HTML page with full support for:
- LaTeX math (`$...$` inline, `$$...$$` display blocks)
- Embedded images (relative paths)
- Tables, code blocks, blockquotes
- GitHub-like styling

## Steps

### 1. Convert markdown to HTML with pandoc + MathJax

```bash
cd "$(dirname "$FILEPATH")" && pandoc "$(basename "$FILEPATH")" \
  -o "_rendered.html" \
  --standalone \
  --mathjax \
  --metadata title="Rendered Markdown" \
  --include-in-header=<(cat <<'CSS'
<style>
  body { max-width: 900px; margin: 40px auto; padding: 0 20px; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif; font-size: 16px; line-height: 1.6; color: #24292f; background: #fff; }
  h1 { border-bottom: 2px solid #d0d7de; padding-bottom: 0.3em; }
  h2 { border-bottom: 1px solid #d0d7de; padding-bottom: 0.2em; margin-top: 2em; }
  blockquote { border-left: 4px solid #d0d7de; padding: 0.5em 1em; color: #57606a; background: #f6f8fa; margin: 1em 0; }
  code { background: #f6f8fa; padding: 0.2em 0.4em; border-radius: 3px; font-size: 90%; }
  pre { background: #f6f8fa; padding: 16px; border-radius: 6px; overflow-x: auto; border: 1px solid #d0d7de; }
  pre code { background: none; padding: 0; }
  table { border-collapse: collapse; width: 100%; margin: 1em 0; }
  th, td { border: 1px solid #d0d7de; padding: 8px 12px; text-align: left; }
  th { background: #f6f8fa; font-weight: 600; }
  tr:nth-child(even) { background: #f6f8fa; }
  img { max-width: 100%; height: auto; border: 1px solid #d0d7de; border-radius: 6px; margin: 1em 0; }
  hr { border: none; border-top: 2px solid #d0d7de; margin: 2em 0; }
</style>
CSS
)
```

Replace `$FILEPATH` with the absolute path to the markdown file.

### 2. Serve with a local HTTP server

The HTML file references relative image paths, so it must be served from the same directory.

**IMPORTANT**: Always kill any existing server on the chosen port before starting a new one, to avoid stale servers:

```bash
kill $(lsof -ti:PORT) 2>/dev/null
sleep 1
cd "$(dirname "$FILEPATH")" && python3 -m http.server PORT &>/dev/null &
sleep 2
```

Pick an available port (6420-6499 range). Check availability first:
```bash
curl -s -o /dev/null -w "%{http_code}" http://localhost:PORT/ 2>/dev/null || echo "available"
```

### 3. Open in cmux browser pane

**IMPORTANT**: Always use `new-pane` to create a fresh browser pane. NEVER use `browser navigate` on a previously opened surface — stale/dead surfaces cause the URL to be treated as a Google search query instead of navigation.

```bash
/Applications/cmux.app/Contents/Resources/bin/cmux new-pane \
  --type browser \
  --url "http://localhost:PORT/_rendered.html" \
  --direction right
```

**To refresh an existing pane** (only if you know the surface is still alive):
```bash
/Applications/cmux.app/Contents/Resources/bin/cmux browser reload --surface surface:ID
```

### Complete one-liner example

```bash
MDFILE="/path/to/document.md"
PORT=6425
DIR="$(dirname "$MDFILE")"

# Kill stale server, render, serve, open
kill $(lsof -ti:$PORT) 2>/dev/null
sleep 1
cd "$DIR" && \
pandoc "$(basename "$MDFILE")" -o _rendered.html --standalone --mathjax \
  --metadata title="Doc" \
  --include-in-header=<(echo '<style>body{max-width:900px;margin:40px auto;padding:0 20px;font-family:-apple-system,sans-serif;font-size:16px;line-height:1.6;color:#24292f}h1{border-bottom:2px solid #d0d7de;padding-bottom:.3em}h2{border-bottom:1px solid #d0d7de;padding-bottom:.2em;margin-top:2em}blockquote{border-left:4px solid #d0d7de;padding:.5em 1em;color:#57606a;background:#f6f8fa}code{background:#f6f8fa;padding:.2em .4em;border-radius:3px;font-size:90%}pre{background:#f6f8fa;padding:16px;border-radius:6px;border:1px solid #d0d7de}pre code{background:none;padding:0}table{border-collapse:collapse;width:100%;margin:1em 0}th,td{border:1px solid #d0d7de;padding:8px 12px}th{background:#f6f8fa;font-weight:600}tr:nth-child(even){background:#f6f8fa}img{max-width:100%;border:1px solid #d0d7de;border-radius:6px;margin:1em 0}hr{border:none;border-top:2px solid #d0d7de;margin:2em 0}</style>') && \
python3 -m http.server $PORT &>/dev/null & \
sleep 2 && \
/Applications/cmux.app/Contents/Resources/bin/cmux new-pane --type browser --url "http://localhost:$PORT/_rendered.html" --direction right
```

## Requirements

- `pandoc` (installed via homebrew: `brew install pandoc`)
- `python3` (for http.server)
- `cmux` (at `/Applications/cmux.app/`)
- Internet connection (MathJax loads from CDN for LaTeX rendering)

## Common Pitfalls

1. **NEVER use `browser navigate` on old surfaces** — if the surface is dead/stale, cmux passes the `--url` flag as a search query to the system browser (e.g., Arc), resulting in a Google search for "--url http://localhost:..." instead of navigation. Always use `new-pane` instead.

2. **Always kill stale servers** — if a previous `python3 -m http.server` is still running on the port, the new server won't start and you'll serve stale content.

3. **Serve from the markdown's directory** — `cd "$(dirname "$FILEPATH")"` before starting the server, so relative image paths (`![](image.png)`) resolve correctly.

4. **Wait for server startup** — use `sleep 2` after starting the server before opening the browser pane. `sleep 1` is sometimes not enough.

## Notes

- The rendered `_rendered.html` file is placed next to the source markdown so relative image paths work
- If the markdown changes, re-run the pandoc command and use `new-pane` to open a fresh view
- MathJax supports both `$...$` (inline) and `$$...$$` (display) LaTeX
- For offline use, download MathJax locally and change the `--mathjax` flag to point to the local copy
