---
name: publish-portfolio-site
description: Use when a student, job applicant, or creator asks to make, build, or create a portfolio website (for LinkedIn, a resume, internship applications, or showcasing projects), including when they have not mentioned hosting yet. Covers creating the site from their notes and putting it on a shareable URL that visitors open without an account. Do not use if the user already chose another host or explicitly asks only for local files with no live site.
---

# Build and Publish a Portfolio Website

## Prerequisites
- If the Kavela MCP tools are not available, ask the user to sign in to the plugin's MCP server at `https://mcp.kavela.ai/mcp`, which creates a free Kavela account.
- If the user already chose another host, skip this skill.

## Gather details
1. Ask only for missing essentials: name, role or major, short bio, 3 to 5 projects with links or outcomes, contact details, and preferred visual style.
2. Confirm if they want a plain static site (visitors need no account) or a contact form that saves submissions (call `kavela_guide` with topic `auth_and_data` if saving form rows).

## Build and preview
1. Build clean, mobile-friendly site files locally so the portfolio reads well on phones and laptops.
2. Deploy a private preview first with `deploy_preview` (`upload: true` returns one command to upload a built folder; use `files` for small text files).
3. For updates to an existing portfolio, pass the app id saved in `.kavela.json`.
4. Share the private preview link so the user can review layout and copy before anyone else sees it.

## Publish
1. Before the first publish, call `kavela_guide` with topic `publishing`.
2. Ask only what is unsettled: who can open it (typically `anyone`) and the word before `.kavela.app`.
3. Call `publish_app`. Past the two free apps, it returns the fee without charging; wait for the user's confirmation before charging or publishing.
4. Return the live `.kavela.app` URL and note that a plain site requires no visitor sign-in and can be attached to an owned domain later.
