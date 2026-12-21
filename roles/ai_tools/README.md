# ai_tools

Installs and configures AI development tools such as MCP servers. Skills are
deployed for **Claude Code**, **Cursor**, **ChatGPT**, **Codex**, **Zed**, and
**OpenCode** automatically.

## Requirements

- Ansible 2.9+
- `sudo` access on the target host (for system package installation)

## Role variables

### General

| Variable | Default | Description |
|---|---|---|
| `ai_tools_install_dir` | `~/.local/share/ai_tools` | Base directory where tools are cloned and built |

### Gerrit MCP Server

| Variable | Default | Description |
|---|---|---|
| `ai_tools_gerrit_mcp_enabled` | `true` | Whether to install and configure the Gerrit MCP server |
| `ai_tools_gerrit_mcp_repo` | upstream GitHub URL | Git repository to clone |
| `ai_tools_gerrit_mcp_version` | `master` | Branch, tag, or commit to check out |
| `ai_tools_gerrit_mcp_default_gerrit_url` | `''` | Default Gerrit base URL written to `gerrit_config.json` |
| `ai_tools_gerrit_mcp_hosts` | `[]` | List of Gerrit host definitions (see below) |
| `ai_tools_gerrit_mcp_config_path` | `~/.config/gerrit-mcp/gerrit_config.json` | Path of the config file written for the server; also exported as `GERRIT_CONFIG_PATH` |

#### `ai_tools_gerrit_mcp_hosts`

A list of Gerrit instances the server can connect to. Each entry supports the following fields:

```yaml
ai_tools_gerrit_mcp_hosts:
  - name: "My Gerrit"                      # Human-readable label
    external_url: "https://review.example.com/"
    authentication:
      type: "http_basic"                   # http_basic | git_cookies | gob_curl
      username: "your-username"
      auth_token: "your-auth-token"
```

**This file contains credentials and should be encrypted with ansible-vault:**

```bash
ansible-vault encrypt roles/ai_tools/vars/main.yml
```

### Todoist MCP Server

| Variable | Default | Description |
|---|---|---|
| `ai_tools_todoist_mcp_enabled` | `true` | Whether to configure the Todoist MCP server |
| `ai_tools_todoist_mcp_url` | `https://ai.todoist.net/mcp` | URL of the hosted Todoist MCP server |

Todoist MCP is a hosted service — no local installation is required. Authentication
is handled via OAuth on first use. The role registers the server in
`~/.claude.json`, `~/.cursor/mcp.json`, and Zed's `settings.json` so these
clients can connect to it over streamable HTTP.

### GitHub MCP Server

| Variable | Default | Description |
|---|---|---|
| `ai_tools_github_mcp_enabled` | `true` | Whether to install and configure the GitHub MCP server |
| `ai_tools_github_mcp_token` | `''` | GitHub Personal Access Token for authentication |
| `ai_tools_github_mcp_toolsets` | `''` | Comma-separated list of toolsets to enable (empty = all toolsets) |
| `ai_tools_github_mcp_host` | `''` | GitHub Enterprise host URL (empty = github.com) |

The GitHub MCP server runs as a Docker container (`ghcr.io/github/github-mcp-server`).
On Fedora, the role installs `podman-docker` so that the `docker` command is
available via Podman. Set `ai_tools_github_mcp_token` to a Personal Access Token
with the scopes your toolsets require.

### Jira (Atlassian Rovo) MCP Server

| Variable | Default | Description |
|---|---|---|
| `ai_tools_jira_mcp_enabled` | `true` | Whether to configure the Jira MCP server |
| `ai_tools_jira_mcp_url` | `https://mcp.atlassian.com/v1/mcp/authv2` | URL of the hosted Atlassian Rovo MCP server |

Jira MCP is a hosted service provided by Atlassian. It uses `npx mcp-remote` as a
bridge and authenticates via OAuth on first use. Requires Node.js v18+ and `npx`
on the target host.

## Transport modes

The Gerrit MCP server runs in **stdio** mode — the AI tool spawns it as a child
process and communicates over stdin/stdout. No network port is opened.

The GitHub MCP server runs in **stdio** mode via a Docker container — the AI
tool invokes `docker run` on each connection. On Fedora, `podman-docker` provides
the `docker` shim so no separate Docker installation is needed.

The Todoist MCP server is **hosted remotely** — the AI tool connects to it via
streamable HTTP.

The Jira MCP server is **hosted remotely** — the AI tool connects via
`mcp-remote` which proxies the remote streamable HTTP endpoint through a local
stdio process.

## Where configuration is written

| Component | Claude Code | Cursor | ChatGPT / Codex | Zed | OpenCode |
|-----------|-------------|--------|-----------------|-----|----------|
| MCP servers | `~/.claude.json` under `mcpServers` | `~/.cursor/mcp.json` under `mcpServers` | `~/.codex/config.toml` under `mcp_servers` | `~/.config/zed/settings.json` under `context_servers` | `~/.config/opencode/opencode.json` under `mcp.servers` |
| Global rules | `~/.claude/rules/karpathy-guidelines.md` | `~/.cursor/rules/karpathy-guidelines.mdc` | n/a | n/a | `~/.config/opencode/AGENTS.md` |
| Status line | `~/.claude/statusline.sh` + `statusLine` in `~/.claude/settings.json` | n/a | n/a | n/a | n/a |
| Skills | `~/.claude/skills/<name>` → symlink into the skills repo clone | `~/.cursor/skills/<name>` → symlink | `~/.agents/skills/<name>` → symlink | `~/.agents/skills/<name>` → symlink | `~/.config/opencode/skills/<name>` → symlink |
| Wiki skill (when `ai_tools_wiki_path` set) | `<wiki>/.claude/skills/wiki/` → symlink to `.agents/skills/wiki/` | `<wiki>/.agents/skills/wiki/SKILL.md` (native) | `<wiki>/.agents/skills/wiki/SKILL.md` (native) | `<wiki>/.agents/skills/wiki/SKILL.md` (native) | `<wiki>/.agents/skills/wiki/SKILL.md` (native) |

Skills are no longer deployed from this role's templates (the `wiki` skill is the
exception — it is rendered from a role template and deployed into the vault).
The role clones the [skills repository](https://github.com/slawqo/skills) into
`ai_tools_skills_dest` and symlinks every top-level skill directory of the repo
into each agent's skills directory. Per-machine skill configuration (watched
projects, Todoist destination) is rendered to
`~/.config/ai-tools/skills/reviews.json` and read by the skills at invocation
time. |

OpenAI documents `~/.agents/skills/` as the user-level skill location for both
ChatGPT desktop and Codex. See the [Codex skill documentation](https://developers.openai.com/codex/build-skills/).
The ChatGPT desktop app and Codex also share MCP configuration in
`~/.codex/config.toml`; see the [Codex MCP documentation](https://developers.openai.com/codex/extend/mcp/).

OpenCode v2 discovers skills and agents from separate files under its
configuration directory. MCP servers are configured in the `mcp.servers` object
in `opencode.json`, following the native OpenCode v2 layout. During deployment
the role also removes legacy OpenCode v1 `mcp.<name>` entries that earlier
versions of this role wrote, so existing installations migrate cleanly.

Zed uses `context_servers` in its user settings for local servers (`command`,
`args`, `env`) and remote servers (`url`). Zed's native agent also reads global
skills from `~/.agents/skills/` and project-local skills from `.agents/skills/`,
so no additional skill deployment is needed. See the [Zed MCP docs](https://zed.dev/docs/ai/mcp)
and [Zed skills docs](https://zed.dev/docs/ai/skills). The settings updater accepts
JSONC files; when it writes `settings.json`, existing comments and formatting are
normalized to plain JSON (other settings are retained).

## Example playbook

```yaml
- name: Configure workstation
  hosts: localhost
  connection: local
  roles:
    - role: ai_tools
```

### With custom Gerrit instances

Define your hosts in a vault-encrypted vars file (e.g. `host_vars/localhost/ai_tools_vault.yml`)
and include it alongside the role:

```yaml
# host_vars/localhost/ai_tools_vault.yml  (encrypt with ansible-vault)
ai_tools_gerrit_mcp_hosts:
  - name: "Work Gerrit"
    external_url: "https://review.example.com/"
    authentication:
      type: "http_basic"
      username: "jdoe"
      auth_token: "secret-token"
  - name: "OpenStack Gerrit"
    external_url: "https://review.opendev.org/"
    authentication:
      type: "http_basic"
      username: "jdoe"
      auth_token: "another-secret-token"
```

```yaml
- name: Configure workstation
  hosts: localhost
  connection: local
  roles:
    - role: ai_tools
      vars:
        ai_tools_gerrit_mcp_default_gerrit_url: "https://review.example.com/"
```

Run with:

```bash
ansible-playbook playbook.yml --ask-vault-pass
```

### Karpathy guidelines

| Variable | Default | Description |
|---|---|---|
| `ai_tools_karpathy_guidelines_enabled` | `true` | Deploy Karpathy behavioral guidelines globally for Claude Code, Cursor, and OpenCode |
| `ai_tools_karpathy_guidelines_repo` | multica-ai GitHub URL | Git repository to clone |
| `ai_tools_karpathy_guidelines_version` | `main` | Branch, tag, or commit to check out |

Clones [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) into
`ai_tools_install_dir` and copies the upstream rule files into your user-level rules directories
so they apply to every repository you open in Claude Code, Cursor, or OpenCode.

### Status line

| Variable | Default | Description |
|---|---|---|
| `ai_tools_statusline_enabled` | `true` | Configure a custom Claude Code status line |
| `ai_tools_statusline_script` | `~/.claude/statusline.sh` | Path where the status line script is deployed |

Deploys an executable status line script and registers it under `statusLine` in
`~/.claude/settings.json` (other settings in that file are preserved). The script
reads Claude Code's session JSON from stdin and renders two lines: model, current
directory and git branch on the first; a color-coded context usage bar, session
cost and duration on the second. Requires [`jq`](https://jqlang.org/) on the
target host. See the [Claude Code docs](https://code.claude.com/docs/en/statusline).

### OpenCode

| Variable | Default | Description |
|---|---|---|
| `ai_tools_opencode_enabled` | `true` | Configure OpenCode v2 skills, instructions, and MCP servers |
| `ai_tools_opencode_config_dir` | `~/.config/opencode` | OpenCode user configuration directory |

### Codex

| Variable | Default | Description |
|---|---|---|
| `ai_tools_codex_enabled` | `true` | Configure MCP servers shared by Codex and ChatGPT desktop |
| `ai_tools_codex_config_dir` | `~/.codex` | Codex user configuration directory |

### Zed

| Variable | Default | Description |
|---|---|---|
| `ai_tools_zed_enabled` | `true` | Configure Zed MCP servers; global skills are shared with Codex via `~/.agents/skills/` |
| `ai_tools_zed_config_dir` | `~/.config/zed` | Zed user configuration directory |

### Skills

| Variable | Default | Description |
|---|---|---|
| `ai_tools_skills_enabled` | `true` | Clone the skills repo and link skills into `~/.claude/skills/`, `~/.cursor/skills/`, `~/.agents/skills/` (ChatGPT, Codex, and Zed), and `~/.config/opencode/skills/` |
| `ai_tools_skills_repo` | `https://github.com/slawqo/skills.git` | Git repository containing the skills |
| `ai_tools_skills_version` | `main` | Branch, tag, or commit of the skills repo to check out |
| `ai_tools_skills_dest` | `~/.local/share/ai_tools/skills` | Where the skills repo is cloned |
| `ai_tools_skills_config_dir` | `~/.config/ai-tools/skills` | Directory where per-machine skill config files (`reviews.json`, `wiki.json`) are written |
| `ai_tools_skills_legacy_dirs` | `review-patch`, `summarize-reviews`, `make-reviews-plan` | Skills previously deployed as plain directories by older versions of this role; removed before linking |
| `ai_tools_skills_summary_gerrit_projects` | `[]` | Gerrit projects to watch (`summarize-reviews`, `make-reviews-plan`) |
| `ai_tools_skills_summary_github_projects` | `[]` | GitHub repos to watch |
| `ai_tools_skills_summary_gitlab_projects` | `[]` | GitLab projects to watch |
| `ai_tools_skills_make_reviews_plan_todoist_project` | `''` | Todoist project name for review tasks |
| `ai_tools_skills_make_reviews_plan_todoist_label` | `''` | Todoist label for review tasks |
| `ai_tools_wiki_path` | `''` | Obsidian vault root. When set, creates `sources/` + `notes/` structure, seeds `notes/index.md` and `log.md`, and deploys the `wiki` skill to `<wiki>/.agents/skills/wiki/`. Cursor and Zed read it from there natively; Claude Code gets a symlink at `<wiki>/.claude/skills/wiki/`. When empty, wiki is not deployed. |

The role clones the [skills repository](https://github.com/slawqo/skills) into
`ai_tools_skills_dest` (every top-level directory in the repo is a skill) and
symlinks each skill into the agents' skills directories, so adding a new skill
to the repository is enough — no role changes needed. Skills that need
per-machine configuration read it from JSON files in `ai_tools_skills_config_dir`:

| Config file | Used by | Keys |
|---|---|---|
| `reviews.json` | `summarize-reviews`, `make-reviews-plan` | `gerrit_projects`, `github_projects`, `gitlab_projects`, `todoist_project`, `todoist_label` |

The **make-reviews-plan** skill syncs open changes from the watched platforms into Todoist: it creates tasks for new or updated reviews, updates tasks when a change moves forward, and deletes tasks when a change is merged or no longer needs your review. Requires Todoist MCP (`ai_tools_todoist_mcp_enabled`) and Gerrit MCP for Gerrit-hosted projects.

The **wiki** skill maintains a personal second-brain Obsidian vault and, unlike the other skills, is deployed directly into the vault by this role (with the vault path rendered into it) rather than from the skills repository. Drop documents into `sources/`; the skill writes structured notes under `notes/` with summaries, keywords, and links back to the source. It keeps `notes/index.md` as a master catalog and appends every operation to `log.md`. Invoke it three ways:

- `/wiki sources/personal/document.pdf` — read one source file and create/update its note
- `/wiki https://example.com/page` — fetch a web page and write a note under `notes/web/`
- `/wiki` — scan for new sources (spawning a subagent per file), create missing notes, and delete orphan notes whose source was removed
