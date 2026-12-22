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
- A `hivemind-core` server that the bridge can reach.
- Network access to `wss://hack.chat`. hack.chat needs no account. See [Channel and nickname](docs/account.md).

## Install

```bash
uv pip install --prerelease=allow HiveMind-HackChatBridge
```

## Quickstart

On the server, add a client for the bridge. The command makes the access key and the password:

```bash
hivemind-core add-client --name hackchat-bridge --allow recognizer_loop:utterance
```

```text
Database backend: SQLiteDB
Credentials added to database!

Node ID: 3
Admin Privileges: False
Friendly Name: hackchat-bridge
Access Key: 81bbf382fbfef2ae515c6030e8382845
Password: 8f910f7ba6f4268bda9ae11d85eba49a
Allowed Message Types: recognizer_loop:utterance
```

On the bridge machine, start the bridge:

```bash
hivemind-hackchat-bridge \
  --channel your_channel --username Jarbas_BOT \
  --access-key "<access key>" --password "<password>" \
  --host ws://192.168.1.100
```

Then open `https://hack.chat/?your_channel`, and write `what time is it?`.

## Documentation

| Page | What you get there |
| :--- | :--- |
| [Index](docs/index.md) | The reading order |
| [Channel and nickname](docs/account.md) | The channel, the nickname and who can reach the server |
| [Server setup](docs/setup.md) | The full path from the server to the first reply |
| [Configuration](docs/configuration.md) | Options, identity file, message flow |
| [Troubleshooting](docs/troubleshooting.md) | Errors and their repair |

## License

Apache 2.0. See [LICENSE](LICENSE).
