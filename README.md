# OMV-MCP for OpenMediaVault

Ask your AI assistant which disks are nearly full, which Docker containers
stopped, or what updates are pending. [OMV-MCP](https://pypi.org/project/omv-mcp/)
is a Model Context Protocol (MCP) server with 48 tools to inspect and manage
an OpenMediaVault NAS over SSH.

**Try it offline.** Open [`docs/demo.html`](https://github.com/vnaveenb/openmediavault-mcp-ssh/blob/main/docs/demo.html)
in a browser (on GitHub, choose **Download raw file** first). Reveal a sample
health summary for a nearly full disk and a stopped container. The simulation
uses synthetic data and needs no NAS, credentials or installation.

## Quickstart with a real NAS

You need a reachable OpenMediaVault NAS, a client that supports MCP over
stdio (such as Claude Desktop), and [uv](https://docs.astral.sh/uv/).
It includes `uvx` and can install the required Python 3.12+. Docker is
optional for storage checks. Stack tools require a Portainer API key.

> **Root SSH access required.** Use only with a trusted client. There is no
> read-only mode. `run_command` can run any shell command as root and `omv_rpc`
> can change NAS settings without confirmation.

On your computer, check the version, then start interactive setup.

```sh
uvx omv-mcp --version
uvx omv-mcp setup
```

1. Enter the NAS address, SSH user (`root`) and port (default `22`). Setup
   tries key login first. It may generate a key pair and use your SSH password
   to add the public key to the NAS. It then runs `omv-rpc` and checks `docker ps`.
2. Leave the Portainer key blank to skip stacks. Accept **B** to run OMV-MCP
   on your computer. Setup rewrites `config.env` and tries to register or replace
   the `omv` entry if the Claude Code CLI is installed. For Claude Desktop,
   VS Code or Cursor, copy the printed configuration into your client.
3. Ask your client “Use `storage_summary` to show free space on each mount.
   Make no changes.” Expect usage for `/` and mounts under `/srv/`. With Docker,
   ask “Use `list_containers` to show any stopped containers.”

The client writes the summary. Wording varies by model, and asking for no
changes does not restrict its permissions.

## Two modes, one package

**Mode B — run anywhere (default).** The server runs on *your* machine and
sends NAS commands over **one persistent SSH connection**. The NAS needs no
OMV-MCP installation.

```
your machine                                 NAS (OMV, Debian)
┌────────────────────────────┐               ┌──────────────────────┐
│ MCP client ──▶ omv-mcp     │ ═ ssh (1) ══▶ │ omv-rpc / docker / … │
│              (uvx omv-mcp) │ ─ tunnel ───▶ │ Portainer :9000      │
└────────────────────────────┘               └──────────────────────┘
```

**Mode A — run on the NAS (advanced).** Choose `A` during setup: it installs
uv on the NAS and registers the client to launch the server *there* over
stdio-on-SSH. Commands are then local subprocess calls on the NAS.

```
your machine                        NAS (OMV, Debian)
┌─────────────┐                     ┌────────────────────────────────┐
│ MCP client ─┼── ssh … uvx omv-mcp ▶ omv-mcp ─▶ omv-rpc / docker / …│
└─────────────┘                     └────────────────────────────────┘
```

Set `OMV_HOST` for Mode B. If it is empty or unset, commands run **locally
on the machine running the server**, even if that machine is your computer.

## Configuration

`omv-mcp setup` writes this for you. File location:
`%APPDATA%\omv-mcp\config.env` (Windows) or `~/.config/omv-mcp/config.env`
(macOS/Linux/NAS). Real environment variables override the file.

| Key | Default | Meaning |
|---|---|---|
| `OMV_HOST` | *(empty)* | NAS address. Set = Mode B (remote); empty = Mode A (on-NAS). |
| `OMV_SSH_USER` | `root` | SSH user (v1 requires root). |
| `OMV_SSH_PORT` | `22` | SSH port. |
| `OMV_SSH_KEY` | *(empty)* | Explicit private key path; default is ssh-agent, then `~/.ssh` keys. |
| `PORTAINER_URL` | *(auto)* | Explicit Portainer API URL. Auto = `localhost:9000` in Mode A, SSH tunnel in Mode B. |
| `PORTAINER_API_KEY` | *(empty)* | Enables the stack tools. |
| `PORTAINER_ENDPOINT_ID` | `1` | Portainer endpoint id. |

Host keys are trust-on-first-use, pinned in `<config dir>/known_hosts`; a
changed host key fails loudly. Dropped SSH connections reconnect once,
transparently. Mode B tunnels Portainer traffic over SSH by default.
Setting `PORTAINER_URL` bypasses the tunnel.

## Register a client manually

Setup prints these for you; for reference (Mode B):

```json
{ "mcpServers": { "omv": { "command": "uvx", "args": ["omv-mcp"] } } }
```

```bash
claude mcp add omv -- uvx omv-mcp
```

VS Code (`.vscode/mcp.json`) uses `"servers"` with `"type": "stdio"`, same
command. For Mode A, setup prints the equivalent `ssh …@nas -T -- uvx omv-mcp`
form.

**Updating:** `uvx` caches the package; refresh with `uvx omv-mcp@latest --version`
(or `uv cache clean omv-mcp`).

## ⚠️ Safety

This server executes as **root on the NAS** and is meant for a single trusted
user. There is **no deny-list**. `run_command` and `omv_rpc` are unrestricted,
and `docker_exec` runs arbitrary commands as the container user.

Only `reboot`, `shutdown`, `apply_updates`, `docker_prune`, `stop_container`,
`stop_stack`, `restart_stack`, `update_stack` and `run_smart_test` require
`confirm=True`. The client can supply this argument. Other actions, including
`restart_container`, can change state without it.

Setup stores any Portainer API key in plain text in the per-user config file
on the machine running the server. Do not expose this server to untrusted clients.

## Tools

| Group | Tools |
|---|---|
| System | `get_system_info`, `disk_usage`, `list_block_devices`, `top_processes`, `memory_info`, `network_info`, `service_status`, `service_logs`, `available_updates`, `apply_updates` ⚠️, `run_command` ⚠️, `reboot` ⚠️, `shutdown` ⚠️ |
| Storage / health | `list_filesystems`, `list_disks`, `storage_summary`, `smart_status`, `smart_health`, `smart_attributes`, `smart_selftest_log`, `run_smart_test` ⚠️, `disk_temperatures`, `cpu_temp`, `sensors_readout`, `list_shared_folders`, `list_smb_shares`, `omv_rpc` ⚠️ |
| Users/groups | `list_users`, `list_groups` |
| Docker | `list_containers`, `container_stats`, `container_inspect`, `container_logs`, `list_images`, `list_volumes`, `list_networks`, `docker_system_df`, `start_container`, `restart_container`, `stop_container` ⚠️, `docker_exec` ⚠️, `docker_prune` ⚠️ |
| Portainer stacks | `list_stacks`, `get_stack_compose`, `start_stack`, `stop_stack` ⚠️, `restart_stack` ⚠️, `update_stack` ⚠️ |

⚠️ = unrestricted command or RPC access, or requires `confirm=True`.
Unmarked tools can also change state.

## Resources

Read-only NAS context any client can pull without a tool call:

| URI | Content |
|---|---|
| `omv://system` | live host/OMV info (JSON) |
| `omv://storage/overview` | per-mount usage for OS + data disks (JSON) |
| `omv://health` | SMART status, disk/CPU temperatures and filesystem usage (JSON). For Docker status, call `list_containers` separately. |
| `omv://stacks` | Portainer stacks (JSON) |
| `omv://container/{name}/logs` | last 100 log lines (template) |
| `omv://stack/{stack_id}/compose` | compose YAML (template) |

## Prompts & completions

Canned diagnostic workflows — `diagnose_storage_health`, `triage_containers`,
`whats_using_space`, `audit_shares_and_permissions` — plus argument
autocompletion for container names, stack ids, and share names.

`apply_updates`, `docker_prune`, `stop_stack`, `restart_stack`, and
`update_stack` are async and emit MCP log/progress notifications while they run.

## Development

```bash
git clone https://github.com/vnaveenb/openmediavault-mcp-ssh.git
cd openmediavault-mcp-ssh
uv sync                                  # venv with Python 3.12 + deps
uv run pytest                            # unit tests (no NAS needed)
uv run python tests/smoke_client.py      # live smoke test (uses your config.env)
uv run omv-mcp setup --dev               # register THIS checkout instead of PyPI
```

**PRs welcome!** See [CONTRIBUTING.md](https://github.com/vnaveenb/openmediavault-mcp-ssh/blob/main/CONTRIBUTING.md) for the workflow
(GitHub Flow, conventional commits, squash-merge).

> ⚠️ This server runs as **root** on the NAS. Review every change with that in
> mind — never merge a PR you haven't read and understood.

## License

[MIT](https://github.com/vnaveenb/openmediavault-mcp-ssh/blob/main/LICENSE) © 2026 Naveen Busiraju.
