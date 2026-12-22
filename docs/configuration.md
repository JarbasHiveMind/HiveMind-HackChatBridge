# Configuration
<!-- agent-hint
covers: each option of the command, which messages the bridge takes and what it posts
source: hackchat_bridge/__main__.py, hackchat_bridge/__init__.py
generated: no
verify: for f in $(grep -ohE -- "--[a-z][a-z-]*" docs/configuration.md | sort -u); do grep -qF -- "\"$f\"" hackchat_bridge/__main__.py || case $f in --app|--shared|--name|--allow|--allow-weak-password|--access-key|--prerelease|--python|--key|--password|--host|--port|--publish) ;; *) exit 1;; esac; done
see: troubleshooting.md
-->

This page lists the options of `hivemind-hackchat-bridge` and tells you how a message moves through the bridge. `python -m hackchat_bridge` runs the same command.

## Example

```bash
hivemind-hackchat-bridge \
  --channel your_channel --username Jarbas_BOT \
  --access-key "<access key>" --password "<password>" \
  --host ws://192.168.1.100 --port 5678 --lang en-us
```

## Options

| Option | Default | Effect |
| :--- | :--- | :--- |
| `--channel` | required | Channel to join |
| `--username` | `Jarbas_BOT` | Nickname of the bot |
| `--access-key` | identity file | HiveMind access key |
| `--password` | identity file | HiveMind password |
| `--host` | `ws://127.0.0.1` | Server host, with `ws://` or `wss://` |
| `--port` | `5678` | Server port |
| `--self-signed` | off | Accept a self-signed certificate of the server |
| `--lang` | `en-us` | Language of the utterances |

The identity file is `~/.config/hivemind/hackchat-bridge/_identity.json`. If it does not exist and the shared `~/.config/hivemind/_identity.json` exists, the bridge reads the shared file.

## Message flow

```mermaid
sequenceDiagram
    participant U as Channel user
    participant B as Bridge
    participant S as hivemind-core
    U->>B: message
    B->>S: recognizer_loop:utterance (context user)
    S->>B: speak (context user)
    B->>U: @user , reply
```

- The bridge takes each chat message except its own.
- It changes the text to lower case, and removes `@<username>` of the bot.
- The utterance has the session id `hackchat-<nickname of the sender>`.
- On `hive.complete_intent_failure`, the bridge posts `I don't know how to answer that`.
- The bot also posts messages when it joins and when a user joins or leaves.

## Python use

The constructor connects to the server, and fails after 10 handshake attempts. `run()` joins the channel and does not return.

```python
from hackchat_bridge import JarbasHackChatBridge

bridge = JarbasHackChatBridge(
    username="Jarbas_BOT", channel="your_channel",
    access_key="<access key>", password="<password>",
    host="ws://192.168.1.100", port=5678,
)
bridge.run()
```

## Test against hack.chat

`tests/e2e/test_hackchat_live.py` joins a random channel on the public server. It needs no credentials, and it skips without network access. It needs a checkout and the `e2e` extra.

```bash
git clone https://github.com/JarbasHiveMind/HiveMind-HackChatBridge
cd HiveMind-HackChatBridge
uv venv && uv pip install --python .venv/bin/python --prerelease=allow -e ".[e2e]"
.venv/bin/python -m pytest tests/e2e/test_hackchat_live.py
```

---
[← Server setup](setup.md) · [Home](index.md) · [Troubleshooting →](troubleshooting.md)
