<p align="center"><img src="docs/presentation/images/banner-en.png" alt="Hermes Remote Hosts: Let a Hermes agent run commands on the SSH hosts you name, and only those"></p>

# Hermes Remote Hosts

**English** · [Tiếng Việt](README.vi.md)

A [Hermes Agent](https://hermes-agent.nousresearch.com) plugin that turns one long-running gateway into an SSH control point. You list host aliases in `config.yaml`; the agent can run a command, read a file or write a file on those aliases. The local terminal of Hermes stays as it is. Status: v0.1.0, alpha.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/hermes-plugin-remote-hosts-en.pptx), [PDF](docs/presentation/hermes-plugin-remote-hosts-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="Four tools with narrow permissions: remote_hosts_list; remote_terminal; remote_read_file; remote_write_file"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Agent asks → Validate → Guard → SSH → Answer"></p>

## Features

- **Explicit remote execution**: every SSH operation targets a configured alias; the model cannot provide arbitrary SSH destinations
- **Four tools**: `remote_hosts_list`, `remote_terminal`, `remote_read_file`, `remote_write_file`
- **Constrained file access**: `allow_read` / `allow_write` default to off; non-empty `allowed_roots` or `workdir_only: true` is required
- **Atomic file writes**: overwrites text files through a remote `python3` helper with JSON over stdin/stdout; preserves the existing file's mode
- **Dangerous-command guard**: `remote_terminal` runs Hermes' existing dangerous-command guard with SSH semantics and fails closed when the guard is unavailable
- **Strict validation**: alias, `user`, `host`, port, timeouts, and `workdir`/`allowed_roots` paths are all validated before use

## Installation

1. Install the plugin via the Hermes CLI:
   ```bash
   hermes plugins install hitechcloudvn/hermes-plugin-remote-hosts --enable
   ```
   Or, if already installed:
   ```bash
   hermes plugins enable remote-hosts
   ```
   Or clone it manually into your Hermes plugins directory:
   ```bash
   git clone https://github.com/hitechcloudvn/hermes-plugin-remote-hosts.git ~/.hermes/plugins/hermes-plugin-remote-hosts
   ```
2. Restart the Hermes gateway after changing plugin or `remote_hosts` config.

## Prerequisites

- Local `ssh` must be installed on the Hermes gateway host.
- Remote hosts must provide `python3` and `bash`.
- SSH key authentication must work non-interactively. The plugin runs SSH with `BatchMode=yes`.
- Host keys should already be present in local `known_hosts` when `strict_host_key_checking: true` is used, which is the default.

## Configuration

Add host aliases to `config.yaml`:

```yaml
remote_hosts:
  hosts:
    desktop:
      host: desktop.example.com
      user: deploy
      port: 22
      identity_file: ~/.ssh/id_ed25519
      workdir: ~/projects
      enabled: true
      connect_timeout: 10
      command_timeout: 120
      strict_host_key_checking: true
      allow_read: false
      allow_write: false
      allowed_roots:
        - ~/projects
      workdir_only: false
```

Shorthand is also supported:

```yaml
remote_hosts:
  hosts:
    homelab: deploy@homelab
```

Disabled hosts are omitted:

```yaml
remote_hosts:
  hosts:
    old-box:
      enabled: false
      host: old-box.example.com
      user: deploy
```

## Usage

- `remote_hosts_list()`: lists enabled aliases without exposing `identity_file` or raw SSH options.
- `remote_terminal(host, command, workdir?, timeout?)`: runs a foreground command with remote `bash -lc`.
- `remote_read_file(host, path, offset?, limit?)`: reads text with line pagination using a remote `python3` helper; disabled unless the host has `allow_read: true`.
- `remote_write_file(host, path, content)`: atomically overwrites a text file using a remote `python3` helper; disabled unless the host has `allow_write: true`. Content above 200,000 characters is rejected before SSH.

Read and write tools also require either non-empty `allowed_roots` or `workdir_only: true`; unconstrained remote file access is rejected.

## Security

- The model can only target configured aliases. It cannot provide arbitrary SSH destinations.
- Local SSH is invoked as an argv list with `shell=False`.
- SSH uses `BatchMode=yes`, `RequestTTY=no`, `ConnectTimeout`, `ServerAliveInterval`, `ServerAliveCountMax`, and `StrictHostKeyChecking=yes` by default.
- `user`, `host`, alias, port, timeouts, identity file paths, `workdir`, and `allowed_roots` are validated before use.
- `workdir` and `allowed_roots` must be non-root absolute remote paths or `~/...`-anchored remote paths such as `~/src`; relative paths, `/`, and bare `~` are rejected.
- `remote_terminal` runs Hermes' existing dangerous-command guard with SSH semantics before execution. If that guard cannot be imported or fails, remote command execution fails closed instead of running unguarded.
- `remote_read_file` and `remote_write_file` pass JSON over stdin/stdout; file contents are not shell-embedded.
- `allow_read` and `allow_write` default to `false`.
- `allowed_roots` restricts remote file read/write paths and is required for file tools unless `workdir_only: true` is set. It is a guardrail enforced by the helper, not an OS sandbox.
- `workdir_only: true` restricts file tools to the configured `workdir` and disables per-call terminal workdir overrides.
- `remote_write_file` preserves an existing target file's mode when replacing it. Other metadata such as owner, group, ACLs, extended attributes, and timestamps may change.
- Tool timeouts include SSH connection and helper execution. A per-call `remote_terminal(timeout=...)` can only lower the host's `command_timeout`, not raise it. Remote-side processes may continue if the SSH client is killed by a local timeout.

This plugin is a routing boundary, not a sandbox. Remote commands still have whatever permissions the SSH user has on the remote machine; avoid configuring high-privilege SSH accounts unless the operational risk is intentional.

## Tests

Install `pytest` and run the test suite:

```bash
pip install pytest
python -m pytest -q
```

## License

MIT, see [LICENSE](LICENSE). © 2026 HiTechCloud.VN.

## Repositories

[![CI](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/ci.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/ci.yml)
[![Release](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/release.yml/badge.svg)](https://github.com/hitechcloudvn/hermes-plugin-remote-hosts/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

- GitHub: <https://github.com/hitechcloudvn/hermes-plugin-remote-hosts>
- GitLab: <https://gitlab.com/hitechcloudvn/hermes-plugin-remote-hosts>

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
