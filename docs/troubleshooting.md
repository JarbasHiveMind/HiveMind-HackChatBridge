# Troubleshooting
<!-- agent-hint
covers: the errors that the bridge and the server show, and their repair
source: hackchat_bridge/__init__.py, hackchat_bridge/hackchat.py
generated: no
verify: for f in $(grep -ohE -- "--[a-z][a-z-]*" docs/troubleshooting.md | sort -u); do grep -qF -- "\"$f\"" hackchat_bridge/__main__.py || case $f in --app|--shared|--name|--allow|--allow-weak-password|--access-key|--prerelease|--key|--password|--host|--port|--publish) ;; *) exit 1;; esac; done
see: configuration.md
-->

Each section starts with what you see.

## `HiveMind refused this identity: invalid api key`

The access key is wrong, or the server does not know it. Give the bridge the access key that `add-client` printed for it. `hivemind-core list-clients` on the server lists the registered clients.

## `the password is wrong: the server rejected the Noise PSK derived from it`

Give the bridge the password that `add-client` printed for this access key.

## `timed out waiting for handshake`

The bridge did not complete the handshake with the server. Make sure that `hivemind-core listen` runs. Then check `--host` and `--port`. The bridge does not read them from the identity file.

## The bot does not appear in the channel

The bridge acts only on the chat, join, leave and user list messages of hack.chat. It ignores each other reply, such as a refusal of the join. To see the replies, start the bridge with debug logs, and read the `[Raw Hackchat]` lines:

```bash
OVOS_DEFAULT_LOG_LEVEL=DEBUG hivemind-hackchat-bridge \
  --channel your_channel \
  --access-key "<access key>" --password "<password>" \
  --host ws://192.168.1.100
```

Then select a different nickname or channel.

## The bot stops answering

A lost connection to hack.chat stops the listener, and the process continues to run ([issue 50](https://github.com/JarbasHiveMind/HiveMind-HackChatBridge/issues/50)). Stop the bridge and start it again.

## `NodeIdentity not set`

The bridge has no access key or password. Give `--access-key` and `--password`, or store them with `hivemind-client --app hackchat-bridge set-identity`.

## The bot joins but does not answer

- The server must allow `recognizer_loop:utterance` for the client: `hivemind-core allow-msg recognizer_loop:utterance "<node id>"`.
- The server must have an agent that answers with `speak`. For the default OVOS agent, make sure that `ovos-messagebus` and `ovos-core` run.
- An OVOS server sends no spoken reply when no skill matches, unless a fallback skill speaks.
- The bot and the user must be in the same channel.

## `Invalid Node ID!` from `allow-msg`

`allow-msg` and `reset-noise-pin` accept a node ID or an access key. They do not accept a client name. `hivemind-core list-clients` shows the node IDs.

## The server refuses the client key

The server records the key of a client on the first connection. The bridge shows a refusal that contains `client Noise static key contradicts the pinned key`. A client that lost its key file makes another key. A container that you create again without the `/config` volume is such a client. Remove the recorded key on the server, then start the bridge again. `hivemind-core list-clients` shows the node ID of the client:

```bash
hivemind-core reset-noise-pin "<node id>"
```

## The client refuses the server key

The client records the key of the server on the first connection. When that key changes, the bridge shows a message that contains `does not match the pinned key`. Another machine can answer at the address. If you installed the server again, remove the recorded key on the bridge machine. Give the host and the port of your server:

```bash
hivemind-client --app hackchat-bridge forget-server --host 192.168.1.100 --port 5678
```

Without `--host`, the command reads the host from the identity file, and fails when the file has none.

---
[← Configuration](configuration.md) · [Home](index.md)
