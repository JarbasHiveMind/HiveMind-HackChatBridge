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
| `--host` | `ws://127.0.0.1` | Server address, `ws://` or `wss://` |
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
- The bridge posts a `speak` only when its context has the `user` key that the bridge sent.
- On `hive.complete_intent_failure`, the bridge posts `I don't know how to answer that`. `hivemind-core` and `ovos-core` do not send this message type. With an OVOS server, a sentence that no skill matches does not produce this text.
- The bot also posts messages when it joins and when a user joins or leaves.

## Python use

The constructor connects to the server. It raises an error after `handshake_max_retries` retries without a handshake. The default is 10. `run()` joins the channel and does not return.

To use a `HiveMessageBusClient` that is connected, give it as `bus`. The constructor then does not connect.

```python
from hackchat_bridge import JarbasHackChatBridge

bridge = JarbasHackChatBridge(
    username="Jarbas_BOT", channel="your_channel",
    access_key="<access key>", password="<password>",
    host="ws://192.168.1.100", port=5678,
)
bridge.run()
```

## Container image

The `Dockerfile` builds an image that installs the newest release of `HiveMind-HackChatBridge` from PyPI, prereleases included. Build it in a checkout:

```bash
docker build -t hackchat-bridge .
```

The container reads the access key and the password from the file `/creds/hackchat.env`:

```bash
HIVEMIND_ACCESS_KEY=<access key>
HIVEMIND_PASSWORD=<password>
```

Put that file in a directory `creds`, then start the container:

```bash
docker run -v "$PWD/creds:/creds" -v hackchat-config:/config \
  -e HIVEMIND_HOST=ws://192.168.1.100 -e HACKCHAT_CHANNEL=your_channel \
  hackchat-bridge
```

The `/config` volume keeps the key of the client. If you create the container again without the volume, it makes another key, and the server refuses it.

| Variable | Default | Use |
| :--- | :--- | :--- |
| `HIVEMIND_HOST` | a compose service name | Server address |
| `HIVEMIND_PORT` | `5678` | Server port |
| `HACKCHAT_CHANNEL` | `hivemind-selfhost` | Channel to join |
| `HACKCHAT_USERNAME` | `HiveMindBot` | Nickname of the bot |
| `CREDS_DIR` | `/creds` | Directory of `hackchat.env` |
| `CREDS_WAIT_TIMEOUT` | `120` | Seconds to wait for `hackchat.env` |

Set `HIVEMIND_HOST` to the address of your server. The default works only in a compose network that has a service of that name.

Always set `HACKCHAT_CHANNEL`. The default name is in the public source, so other persons can join that channel.

## Test against hack.chat

`tests/e2e/test_hackchat_live.py` joins a random channel on the public server. It needs no credentials, and it skips without network access. It needs a checkout and the `test` extra.

```bash
git clone https://github.com/JarbasHiveMind/HiveMind-HackChatBridge
cd HiveMind-HackChatBridge
uv venv && uv pip install --python .venv/bin/python --prerelease=allow -e ".[test]"
.venv/bin/python -m pytest tests/e2e/test_hackchat_live.py
```

---
[← Server setup](setup.md) · [Home](index.md) · [Troubleshooting →](troubleshooting.md)
