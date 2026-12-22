# Server setup
<!-- agent-hint
covers: the steps from a new server to the first reply in the channel
source: hackchat_bridge/__main__.py, hackchat_bridge/__init__.py
generated: no
verify: for f in $(grep -ohE -- "--[a-z][a-z-]*" docs/setup.md | sort -u); do grep -qF -- "\"$f\"" hackchat_bridge/__main__.py || case $f in --app|--shared|--name|--allow|--allow-weak-password|--access-key|--prerelease|--key|--password|--host|--port|--publish) ;; *) exit 1;; esac; done
see: configuration.md
-->

This page takes you from a server with no clients to a reply in a hack.chat channel.

## Example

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

## Steps

1. Install [hivemind-core](https://github.com/JarbasHiveMind/HiveMind-core) on the server, then start it. Its documentation tells you how to select the agent that answers.

   ```bash
   uv pip install --prerelease=allow hivemind-core
   hivemind-core listen
   ```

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

6. Open `https://hack.chat/?your_channel`, and write a message.

To keep the key and the password off the command line, store them one time. Then start the bridge without `--access-key` and `--password`:

```bash
hivemind-client --app hackchat-bridge set-identity \
  --key "<access key>" --password "<password>" --host ws://192.168.1.100
```

---
[← Channel and nickname](account.md) · [Home](index.md) · [Configuration →](configuration.md)
