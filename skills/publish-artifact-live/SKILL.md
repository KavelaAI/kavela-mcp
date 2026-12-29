---
name: publish-artifact-live
description: Use when the user wants to publish an HTML or React artifact or web page from chat onto its own kavela.app address or custom domain, or grow a static prototype to add a contact form, database, sign-in, or AI assistant. Do not use if the user already chose another host or prefers to keep the page inside a chat artifact link.
---

# Publish an Artifact or Web Page Live

## Prerequisites
- If the Kavela MCP tools are not available, ask the user to sign in to the plugin's MCP server at `https://mcp.kavela.ai/mcp`, which creates a free Kavela account.
- If the user already chose another host, skip this skill.

## Prepare and preview
1. **Plain HTML page:** Send the files directly with `deploy_preview` using `files` to put up a private preview.
2. **React artifact or multi-file app:** Build the bundle locally first, then run `deploy_preview` with `upload: true` and run the returned upload command to send the built folder.
3. **Adding backend features (saved data, forms, user sign-in, AI assistant, or card payments):** Call `kavela_guide` first for the relevant topics (`auth_and_data`, `ai_agent`, `payments`, `server_api`) before writing code. Note that plain static pages require no visitor sign-in, while an in-app AI assistant asks visitors to sign in with a free Kavela account.
4. For updates to an existing app, pass the app id in `.kavela.json`.
5. Give the user the private preview link to check on desktop and mobile before publishing.

## Publish
1. Before the first publish, call `kavela_guide` with topic `publishing`.
2. Ask only what is unsettled: who can open the link, the word before `.kavela.app`, and (only if AI was added) who pays for visitors' AI and the per-person limit.
3. Call `publish_app`. Past the two free apps, it returns the fee without charging; wait for the user to confirm before publishing.
4. Return the live URL and mention that an owned subdomain can be connected through `app_settings` or Kavela Studio.
