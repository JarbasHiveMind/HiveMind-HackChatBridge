# HiveMind HackChat Bridge documentation
<!-- agent-hint
covers: the reading order of the docs and one line for each page
source: docs/
generated: no
verify: diff <(ls docs/*.md | grep -v index.md | xargs -n1 basename | sort) <(grep -o "([a-z0-9-]*\.md)" docs/index.md | tr -d "()" | sort -u)
see: ../readme.md
-->

With this bridge, the users of a hack.chat channel talk to a HiveMind server.

The bridge takes each message of the channel, with or without the name of the bot.

## Quickstart

```bash
uv pip install --prerelease=allow HiveMind-HackChatBridge
```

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

## Pages

| Page | What you get there |
| :--- | :--- |
| [Channel and nickname](account.md) | The channel, the nickname and who can reach the server |
| [Server setup](setup.md) | The full path from the server to the first reply |
| [Configuration](configuration.md) | Options, identity file, message flow |
| [Troubleshooting](troubleshooting.md) | Errors and their repair |
