# claude-code-safety-hooks

Two Python hooks for Claude Code that add deterministic safety checks: one guards against destructive shell commands; the other validates that research outputs cite approved sources before they are written.

## Status

Stable. Maintained as a small, focused hook bundle.

## What this is

Claude Code supports user-defined hooks that fire on PreToolUse / PostToolUse / SessionStart events. These two hooks demonstrate how to use that surface for safety-critical checks: stopping known-destructive commands before they run, and refusing to accept research outputs that lack source attribution. Both are runnable as standalone Python scripts.

## Hooks

### destructive_command_guard.py

PreToolUse hook for the Bash tool. Intercepts every Bash command before execution and checks it against three layered pattern sets:

- **Always-blocked**: fork bombs, `rm -rf /`, `rm -rf /*`, writes to raw disk devices -- no override path.
- **Destructive patterns**: `rm -rf`, `git reset --hard`, `git push --force`, `git clean -f`, `git branch -D`, SQL `DROP`/`TRUNCATE`/`DELETE FROM` without WHERE, `kill -9`, `mkfs`, `dd` to device, `pip uninstall -y`, curl with a password in the body.
- **File-write bypass detection**: `echo`/`printf`/`cat`/`tee` redirects and Python one-liners that write `.py` files, which would otherwise bypass the Write/Edit tool hooks. Exempt: `/dev/null` redirects, stderr redirects, `.log` and `.tmp` writes.

On a match, exits 2 with a structured denial message that names the matched pattern and suggests a safer alternative. Exits 0 (allow) for everything else.

### validate_research.py

PreToolUse hook for the Write and Edit tools. Intercepts writes to `.py` files and blocks them unless a `research.md` file exists at the project root that:

1. Was modified within the last hour.
2. Contains at least one `https://` citation URL.
3. That URL's domain matches the configurable `APPROVED_DOMAINS` list (default: `arxiv.org`, `github.com`, `docs.python.org`, `scikit-learn.org`, `mlflow.org`, `pypi.org`, `readthedocs.io`, `docs.anthropic.com`).

Project root is resolved from the target file's path using `git rev-parse --show-toplevel`, with a fallback walk up the directory tree looking for `.git/` or `CLAUDE.md`. This prevents false blocks when writing files in a sub-project with a different working directory. On a successful gate pass, the approved citation URL is appended to `.claude/research_citations.log` for auditability. Paths under `/memory/`, `/.claude/`, `/docs/`, and similar are exempt.

## Installation

Add both hooks to your Claude Code `settings.json` (typically at `~/.claude/settings.json` for user-level, or `.claude/settings.json` at the project root for project-level):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python /path/to/destructive_command_guard.py"
          }
        ]
      },
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python /path/to/validate_research.py"
          }
        ]
      }
    ]
  }
}
```

Replace `/path/to/` with the absolute path to wherever you cloned this repo. Python 3.10+ required (uses `tuple[...]` return type annotation). No external dependencies -- stdlib only.

## Usage

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [{"type": "command", "command": "python /home/user/claude-code-safety-hooks/destructive_command_guard.py"}]
      },
      {
        "matcher": "Write|Edit",
        "hooks": [{"type": "command", "command": "python /home/user/claude-code-safety-hooks/validate_research.py"}]
      }
    ]
  }
}
```

## Why publish this

Most Claude Code users either do not write hooks at all, or write hooks that are too permissive; these two are concrete examples of the deterministic-safety pattern that makes certain failure modes mechanically impossible rather than merely discouraged.

## License

MIT. Copyright (c) 2026 0SxD.

## Notes

Issues welcome. The destructive-command list is intentionally conservative; users should fork and tune for their environment.

The `APPROVED_DOMAINS` list in `validate_research.py` is similarly conservative. Add domains that are authoritative for your stack. The intent is that agents cannot write code without first fetching evidence from a source you trust.
