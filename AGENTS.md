# AGENTS.md

`HiveMind-HackChatBridge` is a HiveMind satellite whose input and output are a hack.chat channel. It sends each message to `hivemind-core` as `recognizer_loop:utterance` and posts each `speak` in the channel.

## Map

| Path | Content |
| :--- | :--- |
| `hackchat_bridge/__init__.py` | `JarbasHackChatBridge`: connection and message flow |
| `hackchat_bridge/__main__.py` | `hivemind-hackchat-bridge` command |
| `hackchat_bridge/hackchat.py` | `HackChat`: websocket client of hack.chat |
| `tests/` | Unit tests; `tests/e2e/` has a real `hivemind-core` test and a live hack.chat test |
| `Dockerfile`, `wait-for-creds.sh` | Container image |
| `docs/index.md` | Reading order of the user docs |

## Setup and test

```bash
uv venv && uv pip install --python .venv/bin/python --prerelease=allow -e ".[test,e2e]"
.venv/bin/python -m pytest tests/ -q
```

## Rules

- `__init__` connects the client that it builds. A caller that gives `bus` owns that connection.
- `connect()` passes `handshake_max_retries`. Without a limit, a bad server blocks the call with no end.
- `run()` starts the hack.chat thread and sleeps. Do not call `run_forever()` on the bus: the client has its own reconnect thread.
- The hack.chat thread and the bus thread run at the same time. Do not share mutable state, such as `online_users`, between them without a lock.
- The identity uses the application name `hackchat-bridge`.
- The server controls which message types the client can send. The bridge sends only `recognizer_loop:utterance`.
- Post the server answer with only the `@user , ` prefix.

## Pull requests

- Open a draft pull request against `dev`. Do not push to `dev` or `master`.
- Use conventional commits. Use `feat:` only for a change that a user can see.
- Keep floor pins only, with no lockfile. Do not add a GPL or AGPL dependency.
- Put an AI disclosure at the top of each pull request and issue that an agent writes.
- Do not edit `CHANGELOG.md` or `version.py`.
