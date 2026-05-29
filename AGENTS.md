# Agent Root (`/root/proj`)

This directory is the **working directory the agent worker is bound to**, not a
real project. Cursor's agent worker (used from Slack / cloud agents) must be
attached to a single registered repo, so `/root/proj` is abstracted into the
`agent-root` repo whose only tracked content is this `AGENTS.md`.

Everything else under `/root/proj` is an independent local checkout with its own
git repository and its own rules — those checkouts are intentionally git-ignored
here.

## How to work

1. **Read the task** and decide which project it concerns.
2. **`cd` into that project's directory** before doing anything else.
3. **Follow that project's own rules** — its `AGENTS.md` / `.claude/CLAUDE.md` /
   `.cursor/` config takes precedence over this file. The per-project Claude/agent
   configs are distributed by `ai-for-work` (see `ai-for-work/CLAUDE.md`).
4. Do not commit anything in `/root/proj` itself except changes to this file.

## Project map

Canonical project directories (numeric suffixes like `zbs2`, `vcfs2` are
parallel working copies of the same project):

| Directory | Project | Notes |
| --- | --- | --- |
| `ai-for-work/` | AI/agent config hub | Skills, docs and per-project `CLAUDE.md`; start here to find a project's rules |
| `zbs/` | ZBS | High-performance distributed storage (C++); commits start with `[ZBS-xxx]` |
| `zadp/` | ZADP / libzadp | Standalone libzadp SDK/RPM release project |
| `vcfs/` | VCFS | Cluster shared file system (C++20) |
| `procurator/` | Procurator | ZBS management plane (Go) |
| `zbs-client-py/` | zbs-client-py | ZBS Python client (Python 3.10+) |
| `vcfs-client-py/` | vcfs-client-py | VCFS Python client (Python 3.10+) |
| `qemu/` | QEMU | QEMU work |
| `libzbs-ng/` | libzbs-ng | Next-gen libzbs |

If the relevant directory is not listed above, inspect `/root/proj` and look for
the checkout matching the task, then follow its in-repo rules.
