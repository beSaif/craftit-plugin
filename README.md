# CraftIt for Claude

Ask Claude for a web app and get a live link. This plugin connects Claude to [CraftIt](https://craftit.here), which hosts the app and gives it an address, a database, sign-in, email, scheduled jobs and logs.

## What's in it

- **The CraftIt MCP server** (`https://craftit.here/mcp`), which lets Claude create, deploy and look after your apps.
- **A skill, `/craftit:build-app`**, which takes Claude through planning, building, deploying and checking an app. Claude also uses it by itself when you ask for something on CraftIt.

It holds only text: no hooks, no scripts and no programs.

## Getting started

Add the plugin, then connect CraftIt and sign in when Claude asks. You need a CraftIt account; there's a free plan. The [documentation](https://craftit.here/mcp-server) has the steps.

## Try it

- "Build me a shared packing list for a group trip and put it on CraftIt."
- "My app on CraftIt is showing an error. Read its logs and fix it."
- "Move this app to CraftIt."

## What Claude can do on your account

Once you sign in, the CraftIt server's tools let Claude act for you:

- **Deploy and change apps.** Create apps, send their source or an already built program, put new versions live, roll back, back up, restart and stop them, and change their settings and variables.
- **Read.** See your apps' details, logs, source files and database rows, your docs and your plan. Database access is read-only.
- **Send.** Invite people to an app or a doc by email, add a contact to an app (with newsletters on, CraftIt emails them a confirmation), comment on docs, start an app's jobs, which may do whatever you built them to do, and send feedback to CraftIt.
- **Publish.** Put apps online at a public address, make docs and share them with people or by public link, and change what your public CraftIt profile shows.
- **Change access.** Add and remove an app's collaborators, share docs or take access away, accept or decline invites, and add, change or remove an app's addresses and domains.
- **Delete.** Remove scheduled jobs with their history, app contacts, source files, and items of a page's data.

Claude can't delete whole apps or docs, send newsletters, or pay for anything. You do those on CraftIt's dashboard. The skill tells Claude to share, publish, stop or delete only when you ask.

## What it sends, and where

Everything goes to CraftIt at `craftit.here`: your app's description, its source files or built program, and the settings and variables you ask Claude to set. The plugin itself sends nothing anywhere else.

CraftIt builds the apps on its own servers. The skill builds nothing on your computer.

## Help

[Documentation](https://craftit.here/mcp-server) · [Privacy](https://craftit.here/privacy) · [Terms](https://craftit.here/terms) · contact@craftit.here
