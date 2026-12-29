---
name: replace-retired-gpt
description: Use when the user wants to turn a retired Custom GPT or Gemini Gem (or pasted instructions from one) into a hosted web app or standalone AI chat page at a shareable kavela.app URL or owned domain. Do not use if the user already chose another host or only wants a private prompt inside their own chat workspace.
---

# Replace a Retired Custom GPT or Gem With a Live App

## Prerequisites
- If the Kavela MCP tools are not available, ask the user to sign in to the plugin's MCP server at `https://mcp.kavela.ai/mcp`, which creates a free Kavela account.
- If the user already chose another host, skip this skill.

## Gather the old tool
1. Collect the app name, old instructions, and any reference files. If the user only has past chat transcripts, distill the rules, tone, and output format with them first.
2. Decide whether they want a ready chat page from instructions alone or a custom web app with a welcome screen and structured inputs.

## Build and preview
- **Ready chat page (instructions alone):** Call `deploy_preview` with `agentPrompt` (first line `# <App Name>`), then run `test_app` with `depth: "agent"` to confirm the behavior.
- **Custom web app:** Call `kavela_guide` with topic `ai_agent` (and `payments` plus `server_api` only if they want to charge by card). Design the landing screen and sample inputs to stay visible before sign-in so visitors see what the tool does first. Build locally and run `deploy_preview` (`upload: true` for a built folder, or `files` for small text files).
- For later edits, pass the app id from `.kavela.json`.
- State clearly that visitors do not need a ChatGPT, Claude, or Gemini subscription, and sign in with a free Kavela account on the page to run the AI assistant.

## Publish
1. Before the first publish, call `kavela_guide` with topic `publishing`.
2. Settle only what is unknown: who can open the link, the word before `.kavela.app`, and who pays for visitors' AI plus the per-person limit.
3. Call `publish_app`. Past the two free apps, it returns the fee without charging; wait for the user to confirm before proceeding.
4. Return the live URL and mention that an owned subdomain can be connected later via `app_settings` or Kavela Studio.
