---
name: cmux
description: Use when interacting with cmux terminal multiplexer - managing workspaces, panes, browser automation, reading terminal screens, or opening markdown files. Trigger when user mentions cmux or needs browser automation, terminal management, or split pane operations.
---

# cmux - Terminal Multiplexer & Browser Automation

cmux is a terminal multiplexer (like tmux) with built-in browser automation. It's installed as a macOS app at `/Applications/cmux.app` with the CLI at `/Applications/cmux.app/Contents/Resources/bin/cmux`.

## Core Concepts

**Hierarchy:** Window > Workspace > Pane > Surface

- **Window**: Top-level OS window
- **Workspace**: A tab within a window (like tmux sessions)
- **Pane**: A split region within a workspace
- **Surface**: An individual terminal or browser tab within a pane

**Addressing:** Use short refs like `window:1`, `workspace:2`, `pane:3`, `surface:4` or indexes.

**Environment:** cmux auto-sets `CMUX_WORKSPACE_ID`, `CMUX_SURFACE_ID`, `CMUX_TAB_ID` in terminals. These are used as defaults for `--workspace` and `--surface` flags.

## Essential Commands

### Workspace & Layout Management

```bash
# See full layout tree
cmux tree --all

# Create workspace / pane / surface
cmux new-workspace [--cwd <path>]
cmux new-pane [--type <terminal|browser>] [--direction <left|right|up|down>] [--url <url>]
cmux new-surface [--type <terminal|browser>] [--pane <id|ref>] [--url <url>]
cmux new-split <left|right|up|down>

# Navigate
cmux select-workspace --workspace <id|ref>
cmux focus-pane --pane <id|ref>

# List
cmux list-workspaces
cmux list-panes
cmux list-pane-surfaces

# Close
cmux close-surface [--surface <id|ref>]
cmux close-workspace --workspace <id|ref>

# Rename
cmux rename-workspace [--workspace <id|ref>] <title>
cmux rename-tab [--surface <id|ref>] <title>
```

### Terminal Interaction

```bash
# Read what's on a terminal screen
cmux read-screen [--surface <id|ref>] [--scrollback] [--lines <n>]
# NOTE: read-screen only works on TERMINAL surfaces, NOT browser surfaces

# Send text to a terminal
cmux send [--surface <id|ref>] <text>

# Send a keypress
cmux send-key [--surface <id|ref>] <key>
```

### Markdown Viewer

```bash
# Open a markdown file in a formatted viewer panel with live reload
cmux markdown open <path>
```

This creates a rendered markdown surface - great for viewing plans, docs, or notes alongside terminals.

### Notifications & Status

```bash
# Desktop notification
cmux notify --title <text> [--subtitle <text>] [--body <text>]

# Sidebar status (key-value pairs shown in sidebar)
cmux set-status <key> <value> [--icon <name>] [--color <#hex>]
cmux clear-status <key>
cmux list-status

# Progress bar
cmux set-progress <0.0-1.0> [--label <text>]
cmux clear-progress

# Sidebar log
cmux log [--level <level>] [--source <name>] <message>
```

## Browser Automation

cmux has a full Playwright-like browser automation suite. This is its killer feature over tmux.

### Opening a Browser

```bash
# Open URL in a new browser pane
cmux new-pane --type browser --url "https://example.com"

# Or as a new tab in an existing pane
cmux new-surface --type browser --pane <id|ref> --url "https://example.com"

# Or using the browser command (creates split in caller's workspace)
cmux browser open "https://example.com"
```

### Navigation

```bash
cmux browser navigate <url> --surface <id|ref>
cmux browser back --surface <id|ref>
cmux browser forward --surface <id|ref>
cmux browser reload --surface <id|ref>
cmux browser url --surface <id|ref>     # get current URL
```

### Reading Page Content

```bash
# Get DOM snapshot (compact tree structure)
cmux browser snapshot --surface <id|ref> [--compact] [--interactive]

# Get text content of an element
cmux browser get text "<css-selector>" --surface <id|ref>

# Get other properties
cmux browser get html "<css-selector>" --surface <id|ref>
cmux browser get title --surface <id|ref>
cmux browser get url --surface <id|ref>
cmux browser get value "<css-selector>" --surface <id|ref>
cmux browser get count "<css-selector>" --surface <id|ref>

# Take a screenshot
cmux browser screenshot --surface <id|ref> [--out <path>] [--json]
```

### Interacting with Pages

```bash
# Click, hover, etc.
cmux browser click "<css-selector>" --surface <id|ref>
cmux browser dblclick "<css-selector>" --surface <id|ref>
cmux browser hover "<css-selector>" --surface <id|ref>

# Type into focused element
cmux browser type "<css-selector>" "<text>" --surface <id|ref>

# Fill an input (clears first)
cmux browser fill "<css-selector>" "<text>" --surface <id|ref>

# Press a key
cmux browser press "<key>" --surface <id|ref>    # e.g., "Enter", "Tab", "End"

# Scroll
cmux browser scroll --surface <id|ref> [--selector <css>] [--dx <n>] [--dy <n>]

# Select dropdown
cmux browser select "<css-selector>" "<value>" --surface <id|ref>

# Check/uncheck
cmux browser check "<css-selector>" --surface <id|ref>
cmux browser uncheck "<css-selector>" --surface <id|ref>
```

### Execute JavaScript

```bash
# Run arbitrary JS in the page context
cmux browser eval "<script>" --surface <id|ref>

# Examples:
cmux browser eval "document.title" --surface surface:28
cmux browser eval "document.querySelectorAll('li').length" --surface surface:28
```

### Wait for Content

```bash
cmux browser wait --selector "<css>" --surface <id|ref>
cmux browser wait --text "<text>" --surface <id|ref>
cmux browser wait --url-contains "<text>" --surface <id|ref>
cmux browser wait --load-state complete --surface <id|ref>
cmux browser wait --function "<js>" --surface <id|ref>   # wait until JS returns truthy
```

### Cookies & Storage

```bash
cmux browser cookies get --surface <id|ref>
cmux browser cookies set --surface <id|ref> [...]
cmux browser cookies clear --surface <id|ref>
cmux browser storage local get --surface <id|ref>
cmux browser storage session get --surface <id|ref>
```

### Browser Tabs

```bash
cmux browser tab new --surface <id|ref>
cmux browser tab list --surface <id|ref>
cmux browser tab switch <index> --surface <id|ref>
cmux browser tab close --surface <id|ref>
```

### State & Debugging

```bash
cmux browser state save <path> --surface <id|ref>    # save browser state
cmux browser state load <path> --surface <id|ref>    # restore browser state
cmux browser console list --surface <id|ref>          # view console logs
cmux browser errors list --surface <id|ref>           # view JS errors
cmux browser highlight "<css-selector>" --surface <id|ref>
cmux browser is visible "<css-selector>" --surface <id|ref>
cmux browser is enabled "<css-selector>" --surface <id|ref>
```

### Inject Scripts & Styles

```bash
cmux browser addscript "<js>" --surface <id|ref>
cmux browser addstyle "<css>" --surface <id|ref>
cmux browser addinitscript "<js>" --surface <id|ref>   # runs on every navigation
```

## Practical Patterns

### Scraping a Web Page

```bash
# 1. Open the page
cmux new-pane --type browser --url "https://example.com"
# Returns: OK surface:N pane:N workspace:N

# 2. Wait for it to load
sleep 3

# 3. Read the content
cmux browser get text "body" --surface surface:N

# 4. Or use eval for more control
cmux browser eval "document.querySelector('.content').innerText" --surface surface:N
```

### Scraping a Dynamic Page (e.g., Discord, Twitter)

```bash
# 1. Open the page, log in manually if needed
cmux new-pane --type browser --url "https://discord.com/channels/..."

# 2. Use eval to scroll and load content (dynamic pages virtualize their lists)
cmux browser eval "
const scroller = document.querySelector('THE_SCROLL_CONTAINER');
scroller.scrollTop = 0;  // scroll to top
'done'
" --surface surface:N

# 3. Wait for content to load
sleep 2

# 4. Read loaded content
cmux browser get text "THE_CONTENT_SELECTOR" --surface surface:N

# 5. Scroll incrementally and re-read for lazy-loaded content
cmux browser eval "
const s = document.querySelector('THE_SCROLL_CONTAINER');
s.scrollTop = s.scrollHeight;
s.dispatchEvent(new Event('scroll'));
'ok'
" --surface surface:N
```

### Reading a Terminal in Another Pane

```bash
# Find the surface you want
cmux tree --all

# Read its screen content
cmux read-screen --surface surface:N --scrollback --lines 100
```

### Opening a Document Alongside Your Work

```bash
# Open a markdown file in a rendered viewer
cmux markdown open /path/to/document.md
```

## Tips

- `cmux tree --all` is your best friend for understanding the current layout
- Browser `eval` is the most powerful command - it can do anything Playwright can
- `read-screen` is for terminals only; use `browser get text` or `browser eval` for browser surfaces
- When scraping dynamic pages, you often need to scroll + wait + read in a loop because content is lazy-loaded
- Use `--snapshot-after` on interaction commands to see the result immediately
- `browser wait` is better than `sleep` for reliability
- The `--surface` flag can usually be omitted if you're targeting the current surface (auto-set via `CMUX_SURFACE_ID`)
