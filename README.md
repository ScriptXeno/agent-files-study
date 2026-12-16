# AGENTS.md and CLAUDE.md in GitHub's 10,000 most-starred repos

One row per repository, behind the post [AGENTS.md vs CLAUDE.md: What 10,000 Repos Show](https://scriptxeno.github.io/posts/agents-md-vs-claude-md/).

- Repo list: the 10,000 most-starred GitHub repositories on 2026-12-13 (lowest: 6,392 stars). Two were gone when checked, so `repos.csv` has 9,998 rows.
- Files: checked with GitHub's GraphQL API on 2026-12-15, on each default branch. Symlinks: git trees API, 2026-12-16.
- `1` means the file or folder exists at exactly that path. Nested `AGENTS.md` files in subfolders aren't counted.

## Columns

| Column | Meaning |
|---|---|
| `repo`, `stars`, `language`, `created`, `pushed`, `archived` | Repository metadata on 2026-12-13 |
| `AGENTS.md` to `.mcp.json` | 1 if the path exists, 0 if not |
| `both_files_wiring` | Only for the 963 repos with both files, see below |
| `agents_md_lines`, `claude_md_lines` | Line counts (a symlink counts as 1) |

## `both_files_wiring`

| Value | Repos | Meaning |
|---|---|---|
| `import_only` | 290 | `CLAUDE.md` is nothing but an `@AGENTS.md` import |
| `claude_symlink` | 238 | `CLAUDE.md` is a symlink |
| `import_plus` | 142 | `CLAUDE.md` imports `AGENTS.md` and adds lines |
| `no_mention` | 106 | `CLAUDE.md` never mentions `AGENTS.md` |
| `mention_in_longer_file` | 60 | `CLAUDE.md` mentions `AGENTS.md` without importing it |
| `agents_symlink` | 58 | `AGENTS.md` is a symlink |
| `words_only` | 43 | A short `CLAUDE.md` asks Claude in words to read `AGENTS.md` |
| `identical` | 17 | Two identical copies |
| `agents_points_to_claude` | 9 | `AGENTS.md` is a short note pointing to `CLAUDE.md` |

The labels come from a script, with 63 samples read by hand. If your repo is labelled wrong, open an issue.

## Licence

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit ScriptXeno with a link to the post.
