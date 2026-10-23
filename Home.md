# NtfyBar Plugins

The plugin marketplace for [NtfyBar](https://github.com/roypadina/NtfyBar), the macOS menu-bar client for [ntfy](https://ntfy.sh). Plugins are small sandboxed JavaScript packages that add conditions, actions and popups to NtfyBar's rules.

A plugin sees only the message that triggered it, with topic names and server addresses hidden (best-effort), and can only do what its declared permissions allow, after you agreed.

Install (needs NtfyBar 1.0.0 or later):

```sh
brew install --cask roypadina/tap/ntfybar
```

Then in NtfyBar: **Settings › Plugins › Available › Refresh**, and **Install…**.

## Plugins

| Plugin | What it does | Permissions |
|---|---|---|
| [ACK Button](https://github.com/roypadina/NtfyBar-Plugins/tree/main/plugins/com.ntfybar.ack-button) | Popup with an ACK button that sends an acknowledgement back to the topic the alert came from. | ui, publish, storage |
| [JSON Fields](https://github.com/roypadina/NtfyBar-Plugins/tree/main/plugins/com.ntfybar.json-fields) | Match JSON messages by a field's value; show a JSON message as a table with the field's previous value. | ui, history.read |

Both also ship inside NtfyBar, disabled until you enable them.

## Pages

| Page | What is in it |
|---|---|
| [Authoring](Authoring) | Manifest, JavaScript contract, trying a plugin locally, limits |
| [Permissions](Permissions) | Every permission and API method |
| [Popup Spec](Popup-Spec) | Declarative popups and buttons |
| [Publishing](Publishing) | Getting a plugin into this marketplace, your own marketplace |

User docs live in the [NtfyBar wiki](https://github.com/roypadina/NtfyBar/wiki/Plugins).

## Support

NtfyBar and these plugins are free and open source. If they save you time, a coffee on [Ko-fi](https://ko-fi.com/roypadina) keeps the next one coming. ☕
