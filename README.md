# Claude Code Skills

A collection of personal [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skills for terminal multiplexing, research workflows, session management, and markdown rendering.

## Skills

### cmux

Terminal multiplexer and browser automation skill for [cmux](https://cmux.io). Provides Claude Code with full knowledge of cmux's command set including:

- Workspace, pane, and surface management
- Terminal screen reading and text injection
- Complete browser automation (Playwright-like) -- navigation, DOM interaction, screenshots, JavaScript execution
- Markdown viewer, notifications, and status bar integration

### phd

Deep research investigation mode. Turns Claude Code into a multi-round research lab that iterates autonomously -- exploring data, forming hypotheses, testing them with code, and producing a final report with publication-quality visualizations.

Key features:
- **Multi-perspective advisory board** -- each round is led by a different expert role (Survey Professor, Domain Specialist, Devil's Advocate, ML Engineer, etc.)
- **Five Iron Laws** -- no repeated angles, no claims without numbers, all plots reproducible, no "I think", reports tell a story
- **Structured workspace** -- numbered scripts, per-round data/figures directories, session logs, and a final `report.md`
- **Time-aware** -- tracks wall-clock time and enters wrap-up mode automatically

### last-word

Structured session cleanup skill. Run before `/clear` or exiting Claude Code to:

- Review the conversation for stuck points, effective patterns, and documentation gaps
- Classify learnings into the right destination (CLAUDE.md, design docs, memory, or skip)
- Save unfinished work state and generate a copy-pasteable starter prompt for the next session
- Sync GitHub issue status
- Clean stale memory and CLAUDE.md entries
- Check for uncommitted git changes

### render-markdown

Renders markdown files as styled HTML with full LaTeX math support, displayed in a cmux browser pane. Uses pandoc + MathJax for conversion and Python's built-in HTTP server for serving. Supports:

- Inline (`$...$`) and display (`$$...$$`) LaTeX math
- Embedded images with relative paths
- Tables, code blocks, blockquotes
- GitHub-like styling

**Requires:** pandoc, python3, cmux

## Installation

Clone this repo into your Claude Code skills directory:

```bash
# Remove existing skills directory if present (back up first if needed)
# Then clone directly as the skills directory:
git clone https://github.com/ej-1211/claude-skills.git ~/.claude/skills

# Or, if you already have other skills in ~/.claude/skills/,
# clone elsewhere and symlink each skill:
git clone https://github.com/ej-1211/claude-skills.git ~/claude-skills
ln -s ~/claude-skills/cmux ~/.claude/skills/cmux
ln -s ~/claude-skills/last-word ~/.claude/skills/last-word
ln -s ~/claude-skills/phd ~/.claude/skills/phd
ln -s ~/claude-skills/render-markdown ~/.claude/skills/render-markdown
```

After installation, restart Claude Code. The skills will be available automatically.

## Structure

```
claude-skills/
  cmux/
    SKILL.md          # Terminal multiplexer & browser automation
  last-word/
    SKILL.md          # Session cleanup workflow
  phd/
    SKILL.md          # Multi-round research investigation
  render-markdown/
    SKILL.md          # Markdown rendering with LaTeX support
```

## Updating

```bash
cd ~/.claude/skills   # or wherever you cloned
git pull
```

## License

MIT
