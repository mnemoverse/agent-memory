# Agent Memory · AI Second Brain

Cross-app memory for Claude, ChatGPT and your other AI agents. Save notes, decisions and project context once, then recall them across chats or in a room shared with a teammate.

Agent Memory is made and run by [Mnemoverse](https://mnemoverse.com). Its publisher in the Claude directory is UINSIDE Inc., the company behind Mnemoverse. Sign-in happens in the browser with a Mnemoverse account: once for the Claude apps and once for Claude Code. After about 30 days without use you sign in again. The free plan is enough to start and needs no card. There is no key to copy.

## Try it

- "Remember in Agent Memory that we chose the Lisbon venue because it has a step-free entrance."
- "Why did we choose the Lisbon venue? Check Agent Memory."
- "Catch me up on what was added to my Agent Memory since Monday."
- "Create a memory room called Spring launch and invite a teammate who may only read."

Claude also has a memory of its own. Naming Agent Memory tells it where the note goes.

## Connect

**Claude on the web, desktop and mobile, and Cowork.** Add the plugin, open **Customize > Plugins > Agent Memory · AI Second Brain** (**Settings > Plugins** if there is no **Customize** in the sidebar), go to **Connectors**, connect `mnemoverse`, and finish the sign-in in the browser. On Team and Enterprise plans an Owner first adds the connector for the organization. Then each member signs in with their own account.

**Claude Code** (2.1.275 or later). Install the plugin in a session:

```
/plugin install mnemoverse-agent-memory --marketplace mnemoverse/agent-memory
```

Then run `/mcp`, choose `plugin:mnemoverse-agent-memory:mnemoverse` and **Authenticate**. If nothing new is listed, run `/reload-plugins` first. If the same server was set up before under another name, for example `mnemoverse`, choose that entry. The permission page may call Claude Code "An application" and say that you return to `localhost`: that is Claude Code on your own computer.

If you already use Mnemoverse in another app, sign in with the same account: every account has its own memory. If you have our earlier plugin, Mnemoverse Memory, you need only one of the two: both use the same server and the same account, so your notes are the same in both. Guides: [Claude apps](https://mnemoverse.com/docs/api/claude-apps), [Claude Code](https://mnemoverse.com/docs/api/claude).

## What is inside

- **One remote server**, `https://mcp.mnemoverse.com/mcp`, run by Mnemoverse. Eleven of its tools are for notes and rooms. One, `vault_list`, shows the names and descriptions of secrets you keep in the separate Mnemoverse Vault, never their values.
- **Five skills:** `recall` finds a saved note, `remember` saves or corrects one, `catch-up` lists what was added lately, `share` creates and joins rooms, `setup` connects the account and checks it.

The plugin has no scripts, hooks or local programs. It runs nothing on your computer.

## What is sent, and when

Claude sends data only to Mnemoverse, and only when it calls one of the memory tools:

- **A search** sends the search text. The text itself is not stored, but words from it can be kept as links between topics, which affects how later results are ranked. After a search in a room, its members can see these words as linked topics, but not the search itself.
- **Saving** sends the text of the note with its labels. The skills tell Claude to save only what you asked to keep.
- **Rating** sends which note helped or misled. The skills tell Claude to do this only when you say so.
- **Creating a room or an invite** sends the room's name, the access level and the terms of the invite. **Joining** sends the invite code. Everyone in a room can read all notes in it, including earlier ones.

To make notes searchable, Mnemoverse passes the text of notes and searches to an embedding provider: OpenAI or NVIDIA, one of the two at a time. The [privacy policy](https://mnemoverse.com/docs/legal/privacy-policy) lists every provider and what it does.

The plugin does not read your files, your earlier chats or Claude's own memory. The skills tell Claude never to save passwords, API keys, one-time codes, payment data, government IDs or health records.

## Your data

Your own notes stay in your Mnemoverse account until you delete them.

- **Correct a note:** ask Claude. The earlier version is marked as outdated and kept, and an ordinary search can still return it until you turn on **Hide replaced memories** in the [console](https://console.mnemoverse.com) under **Settings**.
- **Erase one note:** Claude cannot do this. You can, through the REST API: [steps](https://mnemoverse.com/docs/api/claude-apps#delete-a-memory). If the note was corrected, each version is erased separately, so you can keep the ones you still want. If you get stuck, write to support@mnemoverse.com.
- **Erase all personal memory:** clear it, or delete the account, in the console under **Settings**.

A note saved to a shared room stays there for its members while the room exists, also after you are removed from the room or delete your account. When you delete your account, each room you own passes to another member who can write in it. There are two exceptions: a room you had archived, and a room of yours where nobody else can write. These are normally deleted with your account. To ask for a note to be removed from a room, write to support@mnemoverse.com.

[Privacy policy](https://mnemoverse.com/docs/legal/privacy-policy) · [Terms](https://mnemoverse.com/docs/legal/terms-of-service) · [Support](https://mnemoverse.com/support)

## License

MIT. See [LICENSE](LICENSE).
