---
name: setup
description: "Connects Agent Memory, the Mnemoverse MCP server, and checks that it works. Use when the user asks to connect, sign in to or check memory, when the memory tools are missing, or when a memory call fails with a sign-in error."
license: MIT
---

# Connect Agent Memory

Agent Memory is run by Mnemoverse. The plugin connects to one remote server, named `mnemoverse` and run by Mnemoverse. The user signs in to it in the browser with a Mnemoverse account, once for the Claude apps and once for Claude Code. A free account is enough and needs no card. No API key is involved: never ask for a key or a password.

## Check first

Call `memory_stats` with `{}`. A successful answer means that memory is connected, even when it holds no notes yet. Say that it is connected and how many notes of their own there are (notes in rooms are not counted), then go on with what the user asked for. Do not save a test note.

## Connect

**Claude on the web, desktop and mobile, and Cowork.** Open **Customize > Plugins > Agent Memory · AI Second Brain** (**Settings > Plugins** if there is no **Customize** in the sidebar), go to **Connectors**, connect `mnemoverse` and finish the sign-in in the browser. On Team and Enterprise plans an Owner first adds the connector for the organization, then each member connects with their own account.

**Claude Code.** Ask the user to open the list of MCP servers in Claude Code, choose the `mnemoverse` entry of this plugin, or the entry they added earlier for the same server, then **Authenticate**, and finish the sign-in in the browser.

Give only the steps for the app the user is in. If you cannot tell which one it is, ask.

**If Mnemoverse is already connected another way** (the earlier plugin Mnemoverse Memory, a connector the user added by hand, the local package), a second connection is not needed. Sign in everywhere with the same account: every account has its own memory.

## If it does not work

- **A sign-in error (401):** sign in again in the same place. This is normal after about 30 days without use, and the notes are not affected.
- **The sign-in page refuses the right password:** close it, start the connection again from the app, and sign in the same way as the first time (Google, GitHub, or email and password). The account is still there.
- **Access denied (403):** report it as it is. A new sign-in may not help.
- **A timeout or another error:** report what the answer says and stop. Do not retry in a loop.

After a sign-in, call `memory_stats` once more before you say that it works. Guides: https://mnemoverse.com/docs/api/claude-apps for the Claude apps and https://mnemoverse.com/docs/api/claude for Claude Code.
