<p align="center"><img src="images/banner-en.png" alt="Hermes Remote Hosts"></p>

# Hermes Remote Hosts: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Let a Hermes agent run commands on the SSH hosts you name, and only those.

Download: [PowerPoint](hermes-plugin-remote-hosts-en.pptx) · [PDF](hermes-plugin-remote-hosts-en.pdf)

## Why not just give the agent ssh

| Before | With this project |
| --- | --- |
| The agent could connect to any address it invents | It can only pick an alias that a person configured |
| File access over SSH is all or nothing | Reading and writing are off until you allow them, inside set folders |
| One wrong command on a server is costly | The dangerous command guard of Hermes runs first, or nothing runs |

## Four tools with narrow permissions

<img src="images/features-en.png" alt="remote_hosts_list; remote_terminal; remote_read_file; remote_write_file">

## What happens on remote_terminal

<img src="images/flow-en.png" alt="Agent asks → Validate → Guard → SSH → Answer">

## What is in the repository

| Part | What it does |
| --- | --- |
| plugin.yaml, __init__.py | Plugin manifest and tool registration |
| tests/test_remote_hosts.py | Unit tests for validation, tools and guard behaviour |
| pyproject.toml | Package metadata |
| .github/workflows/ | CI, package publishing and releases |

## Connect the first host

1. Make sure key login works: ssh -o BatchMode=yes deploy@web1.example.com
2. Install the plugin and add one alias to config.yaml
3. Restart the gateway and ask for remote_hosts_list

```bash
hermes plugins install \
  hitechcloudvn/hermes-plugin-remote-hosts --enable

# config.yaml
remote_hosts:
  hosts:
    web1:
      host: web1.example.com
      user: deploy
      workdir: ~/app
      workdir_only: true
      allow_read: true
```

## What it does not protect

- **A routing boundary, not a sandbox.** Commands have every permission of the SSH user; do not configure a powerful account
- **Remote needs.** python3 and bash on the remote host, key login without a prompt
- **Local timeout.** A process may continue on the remote host after the local ssh is stopped

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](hermes-plugin-remote-hosts-en.pdf)
