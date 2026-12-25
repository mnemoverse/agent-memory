# Security

Please report a vulnerability in this plugin, or in the Mnemoverse service it connects to, by email to **security@mnemoverse.com**. The same contact is published at <https://mnemoverse.com/.well-known/security.txt>.

Say what you found, how to reproduce it, and which part is affected: this repository, `mcp.mnemoverse.com` or the console. Please do not include another person's data, and do not open a public issue or pull request for a security problem.

## What this plugin can reach

The plugin contains skills written in Markdown, one icon, and one server entry in `.mcp.json` for `https://mcp.mnemoverse.com/mcp`. It has no scripts, no hooks and no local programs, and it holds no keys. Each user signs in with their own Mnemoverse account in the browser.
