# Server setup
<!-- agent-hint
covers: the steps from an empty server to the first reply in the channel
source: hackchat_bridge/__main__.py, hackchat_bridge/__init__.py
generated: no
verify: for f in $(grep -ohE -- "--[a-z][a-z-]*" docs/setup.md | sort -u); do grep -qF -- "\"$f\"" hackchat_bridge/__main__.py || case $f in --app|--shared|--name|--allow|--allow-weak-password|--access-key|--prerelease|--key|--password|--host|--port|--publish) ;; *) exit 1;; esac; done
see: configuration.md
-->

This page takes you from a server with no clients to a reply in a hack.chat channel.

## Example

This example needs a server that runs. The steps below start one.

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

## Steps

1. Install [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) on the server, then start it. It needs Python 3.11 or later.

   ```bash
   uv pip install --prerelease=allow hivemind-core
   hivemind-core listen
   ```

   The server needs an agent that answers. The default agent is OVOS: the server connects to an OVOS message bus at `127.0.0.1:8181`. Run `ovos-messagebus` and `ovos-core` on the server machine, or configure a different agent. OVOS answers a sentence only when an installed skill handles it. The `plugins` and `skills-essential` extras of `ovos-core` install the intent plugins and a set of skills, with the date and time skill. Without an agent, the channel gets no answer.

   `hivemind-core listen` stays in the foreground. Use a second terminal for the next commands.

2. Add the client with `add-client`, as in the example. A client can send only the message types that the server allows. The bridge sends one type, `recognizer_loop:utterance`.

   For a client that exists, give its node ID or its access key. `add-client` prints the node ID, and `hivemind-core list-clients` shows it. The server does not accept the client name here:

   ```bash
   hivemind-core allow-msg recognizer_loop:utterance "<node id>"
   ```

   If you give your own `--password` to `add-client`, make it long. The server refuses a password that is easy to guess.

3. Select the channel and the nickname. See [Channel and nickname](account.md).

4. Install the bridge.

   ```bash
   uv pip install --prerelease=allow HiveMind-HackChatBridge
   ```

5. Start the bridge.

   ```bash
   hivemind-hackchat-bridge \
     --channel your_channel --username Jarbas_BOT \
     --access-key "<access key>" --password "<password>" \
     --host ws://192.168.1.100
   ```

   Give `--host` and `--port` on each start. The bridge does not read them from the identity file. The default host is `ws://127.0.0.1`.

6. Open `https://hack.chat/?your_channel`, and write a sentence that your agent can answer.

To give the key and the password one time only, store them in the identity file of the bridge:

```bash
hivemind-client --app hackchat-bridge set-identity \
  --key "<access key>" --password "<password>" --host ws://192.168.1.100
```

Then start the bridge without `--access-key` and `--password`:

```bash
hivemind-hackchat-bridge --channel your_channel --host ws://192.168.1.100
```

If the bridge connected before with the shared `~/.config/hivemind/_identity.json`, its own identity file gives it another key, and the server refuses it. See [The server refuses the client key](troubleshooting.md#the-server-refuses-the-client-key).

---
[← Channel and nickname](account.md) · [Home](index.md) · [Configuration →](configuration.md)
