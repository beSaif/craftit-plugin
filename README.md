# CraftIt for Claude

Ask Claude for a web app and get a live link. This plugin connects Claude to [CraftIt](https://craftit.here), which hosts the app and gives it an address, a database, sign-in, email, scheduled jobs and logs.

## What's in it

- **The CraftIt MCP server** (`https://craftit.here/mcp`), which lets Claude create, deploy and look after your apps.
- **A skill, `/craftit:build-app`**, which takes Claude through planning, building, deploying and checking an app. Claude also uses it by itself when you ask for something on CraftIt.

The plugin has no hooks or scripts.

## Install in Claude Code

```
claude plugin marketplace add beSaif/craftit-plugin
claude plugin install craftit@craftit
```

Then type `/mcp` in Claude Code, pick `craftit` and sign in. You need a CraftIt account; there's a free plan.

## Try it

- "Build me a shared packing list for a group trip and put it on CraftIt."
- "My app on CraftIt is showing an error. Read its logs and fix it."
- "Move this Express app to CraftIt."

## What it sends, and where

Claude sends CraftIt what each tool needs: your app's description, its source files or its built binary, and the settings and variables you ask it to set. CraftIt sends back your apps' details, including logs and database rows when Claude asks for them. When Claude builds on your computer, it runs your project's own npm and Go, which download the packages your app uses.

Claude can't delete apps through this connection. You do that on CraftIt's dashboard.

## Help

[Documentation](https://craftit.here/mcp-server) · [Privacy](https://craftit.here/privacy) · [Terms](https://craftit.here/terms) · contact@craftit.here
