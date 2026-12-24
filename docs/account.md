# Channel and nickname
<!-- agent-hint
covers: which channel and nickname the bot uses and who can reach the server
source: hackchat_bridge/hackchat.py
generated: no
verify: for f in $(grep -ohE -- "--[a-z][a-z-]*" docs/account.md | sort -u); do grep -qF -- "\"$f\"" hackchat_bridge/__main__.py || case $f in --app|--shared|--name|--allow|--allow-weak-password|--access-key|--prerelease|--key|--password|--host|--port|--publish) ;; *) exit 1;; esac; done
see: setup.md
-->

hack.chat has no accounts and no tokens. You select a channel name and a nickname for the bot.

## Select them

- `--channel` is the channel name. A user opens `https://hack.chat/?<channel>` to join it.
- `--username` is the nickname of the bot. The default is `Jarbas_BOT`.

The bridge connects to `wss://hack.chat/chat-ws`. It has no option for a different hack.chat server.

The bridge shows no error when hack.chat refuses the join. See [Troubleshooting](troubleshooting.md#the-bot-does-not-appear-in-the-channel).

## Test the channel without a HiveMind server

```python
from hackchat_bridge.hackchat import HackChat

chat = HackChat("EchoBot", channel="your_channel")

def echo(connector, message, sender):
    connector.send_message("@{} {}".format(sender, message))

chat.on_message += [echo]
chat.run()
```

## Who can reach the server

The channel is public. Each person who knows its name can send utterances to your server. Select a name that is hard to guess. The server limits the message types that the bridge can send, but it does not limit the persons in the channel.

---
[Home](index.md) · [Server setup →](setup.md)
