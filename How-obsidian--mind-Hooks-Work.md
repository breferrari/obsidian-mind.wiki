# How obsidian-mind Hooks Work

Hooks are the backbone of obsidian-mind's session persistence. They run automatically at key moments in the Claude Code lifecycle, so context loads without manual effort.

## What are Claude Code hooks?

Claude Code supports lifecycle hooks — scripts that execute at specific points during a session. obsidian-mind uses five of them to keep Claude in sync with your vault.

## The 5 Hooks

### SessionStart

Runs on startup and resume. Re-indexes the vault with QMD, then injects your North Star goals, active work, recent git changes, open tasks, and a full file listing. This is why Claude already knows your context when you start talking.

### UserPromptSubmit

Runs on every message you send. Classifies your input — is this a decision, an incident, a win, a 1:1 note, architecture knowledge? Injects routing hints so Claude puts information in the right place.

### PostToolUse

Runs after Claude writes any `.md` file. Validates frontmatter, checks for wikilinks, and verifies the file landed in the correct folder. Catches mistakes before they become orphaned notes.

### PreCompact

Runs before context compaction. Backs up the session transcript to `thinking/session-logs/` so nothing is lost when the context window is trimmed.

### Stop

Runs at session end. A lightweight checklist: archive completed work, update indexes, check for orphans. For a thorough review, use `/wrap-up` instead.

## Why hooks matter

Without hooks, you'd manually load context every session and remember to validate every note. Hooks make the vault self-maintaining — Claude loads what it needs, validates what it writes, and preserves what it compacts.

[Full hook details in the README →](https://github.com/breferrari/obsidian-mind#readme)
