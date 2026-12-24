# HiveMind HackChat Bridge
<!-- agent-hint
covers: what the bridge is, how to install it and one quickstart
source: hackchat_bridge/__main__.py, pyproject.toml
generated: no
verify: for f in $(grep -ohE -- "--[a-z][a-z-]*" readme.md | sort -u); do grep -qF -- "\"$f\"" hackchat_bridge/__main__.py || case $f in --app|--shared|--name|--allow|--allow-weak-password|--access-key|--prerelease|--key|--password|--host|--port|--publish) ;; *) exit 1;; esac; done
see: docs/index.md
-->

This bridge connects a [hack.chat](https://hack.chat) channel to a [HiveMind](https://github.com/JarbasHiveMind/HiveMind-core) server (`hivemind-core`). The bridge sends each message of the channel to the server, and posts the spoken reply in the channel. The bridge is a HiveMind satellite.

```text
hack.chat channel  <->  hivemind-hackchat-bridge  <->  hivemind-core
```

![The bridge logo](./hackchat.png)

## Requirements

- Python 3.10 or later.
- A `hivemind-core` server that the bridge can reach. Install a prerelease of it: `uv pip install --prerelease=allow hivemind-core`.
- An agent behind the server. The default agent is OVOS. Without an agent, the channel gets no answer. See [Server setup](docs/setup.md).
- Network access to `wss://hack.chat`. hack.chat needs no account. See [Channel and nickname](docs/account.md).

## Install

```bash
uv pip install --prerelease=allow HiveMind-HackChatBridge
```

## Quickstart

On the server, add a client for the bridge. The command makes the access key and the password, and prints them with the node ID:

```bash
hivemind-core add-client --name hackchat-bridge --allow recognizer_loop:utterance
```

On the bridge machine, start the bridge:

```bash
hivemind-hackchat-bridge \
  --channel your_channel --username Jarbas_BOT \
  --access-key "<access key>" --password "<password>" \
  --host ws://192.168.1.100
```

Then open `https://hack.chat/?your_channel`, and write a sentence that your agent can answer. With OVOS, `what time is it?` needs the date and time skill.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order |
| [Channel and nickname](docs/account.md) | The channel, the nickname and who can reach the server |
| [Server setup](docs/setup.md) | The full path from the server to the first reply |
| [Configuration](docs/configuration.md) | Options, identity file, message flow |
| [Troubleshooting](docs/troubleshooting.md) | Errors and their repair |
| [HackChat in the HiveMind community docs](https://jarbashivemind.github.io/HiveMind-community-docs/integrations/hackchat/) | The bridge as one part of a HiveMind network |

## License

Apache 2.0. See [LICENSE](LICENSE).
