<p align="center">
  <img src="assets/cover.png" alt="primitive paper" width="600">
</p>

<p align="center">
  <a href="#install"><img src="assets/buttons/install.png" alt="Install" width="140" height="39"></a>
  <a href="https://primitivepaper.com"><img src="assets/buttons/website.png" alt="Website" width="140" height="39"></a>
  <a href="#your-data"><img src="assets/buttons/data.png" alt="Your data" width="140" height="39"></a>
  <a href="#help"><img src="assets/buttons/help.png" alt="Help" width="140" height="39"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-Apache--2.0-1d1d1b?style=flat-square&amp;labelColor=f1f3f4" alt="Licence: Apache-2.0"></a>
  <a href="https://registry.modelcontextprotocol.io/?q=au.com.primitiveai%2Fpaper"><img src="https://img.shields.io/badge/MCP_Registry-au.com.primitiveai%2Fpaper-1d1d1b?style=flat-square&amp;labelColor=f1f3f4" alt="Official MCP Registry: au.com.primitiveai/paper"></a>
  <a href="#connect-with-mcp"><img src="https://img.shields.io/badge/streamable_HTTP-OAuth_2.1-1d1d1b?style=flat-square&amp;labelColor=f1f3f4" alt="streamable HTTP with OAuth 2.1"></a>
</p>

**One sheet of paper. Endless things it can become.**

Start with a blank page and watch it turn into whatever you need: a doc, a budget, a slide deck, a canvas for messy ideas, a website you can publish, an RSVP form, or the floor plan for your dream house build. Make your homepage yours, then get to work.

And you're not working alone. paper is made for you and your agent to build things side by side. Your agent can work with Markdown in docs and with structured content in sheets, slides, sites and other kinds of paper. Review changes that need your approval, and undo eligible saved changes from their receipts.

Bring your own model. Sign in once. A highlighter like butter. Made by primitive ai, a boutique AI lab in Perth.

This plugin connects your agent to your paper, so it can find things, read them, and help out right on the page.

## How your agent behaves in paper

You choose what your agent can access and how it works with your paper.

- **Reads only what you grant.** Choose which kinds of paper it can access, whether it can read or edit, and for how long. Revoke access any time.
- **Follows your approval settings.** Changes that require approval wait for your decision. You can opt into automatic document edits for a connection.
- **Checks before it writes.** If the page changed under it, it reads again instead of guessing.
- **Records saved changes.** Keep the receipt for a saved change. You can undo eligible changes with your approval.

Bring your own model. paper doesn't lock you into one.

## What you can do

- Write and tidy docs, briefs and plans, in markdown.
- Build a sheet of numbers that adds itself up.
- Turn notes into slides, or a doc into a canvas, and back again.
- Put a one-page site together on a fine grid.
- Make a form that feels like paper, and read the answers (if you allow it).
- Sketch a floor plan for a house build, in millimetres, with every room's area worked out.
- Search across everything you've written.
- Bring in lots of document formats, and arrange your paper homepage the way you like it.

A few things to try once you're connected:

> What's in my paper this week?
>
> Find the opening plan and tell me what's left to do.
>
> Tidy up my notes doc. Keep my first line and make the rest warmer.
>
> Turn this doc into five slides.
>
> Make a feedback form for the cafe: the coffee, the food, and "back again?"

## Install

You'll need a paper account. Open one at [paper.primitiveai.com.au](https://paper.primitiveai.com.au).

### Install or connect

paper is listed on the Official MCP Registry as **`au.com.primitiveai/paper`**. You can connect from a client that supports remote MCP over streamable HTTP with Paper's OAuth sign-in. Setup and compatibility vary by client.

| Your agent | How to connect |
| --- | --- |
| **Claude (desktop or web)** | Settings → Connectors → Add custom connector, then paste `https://paper.primitiveai.com.au/mcp`. |
| **Claude Code** | `claude mcp add --transport http --scope user paper https://paper.primitiveai.com.au/mcp` |
| **Cursor** | [Connect with MCP](#connect-with-mcp). |
| **Grok Build** | The plugin manifest is in `.grok-plugin/`. |
| **Gemini CLI** | `gemini extensions install https://github.com/Primitivelabai/paper-plugin` |
| **Cline** | Add the [JSON below](#connect-with-mcp) to your MCP settings. |
| **Compatible MCP clients** | Find `au.com.primitiveai/paper` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/?q=au.com.primitiveai%2Fpaper), or [connect directly](#connect-with-mcp). |
| **Kimi** | The plugin manifest is `kimi.plugin.json`. |

Gemini CLI opens your browser to sign in. If it doesn't, run `/mcp auth paper`.

### Cursor

To connect through the client's MCP settings:

1. Add **primitive paper** following [Connect with MCP](#connect-with-mcp).
2. The first time your agent uses paper, Cursor opens a sign-in page. Sign in to paper and choose what this connection can see and do.
3. That's it. No keys to paste, nothing to store in the repo.

The MCP server is hosted at `https://paper.primitiveai.com.au/mcp` (streamable HTTP, OAuth with dynamic client registration). Permissions are `paper:read`, `paper:write` and `paper:responses` (form answers), and the standard sign-in grants access by kind of paper. Form answers need a separate grant.

### Connect with MCP

For clients that support Paper's streamable HTTP transport and OAuth sign-in, use these settings and sign in when prompted.

```json
{
  "mcpServers": {
    "primitive-paper": {
      "type": "streamableHttp",
      "url": "https://paper.primitiveai.com.au/mcp"
    }
  }
}
```

Agents can follow [llms-install.md](llms-install.md) for step-by-step setup.

## What's in this plugin

| Part | What it does |
| --- | --- |
| `mcp.json` / `.mcp.json` | Connect to paper's hosted MCP server. |
| `.claude-plugin/` / `.cursor-plugin/` / `.grok-plugin/` | Plugin manifests for Claude, Cursor and Grok Build. |
| `gemini-extension.json` / `GEMINI.md` | Gemini CLI extension and agent context. |
| `kimi.plugin.json` / `locales/` | Kimi plugin manifest and Chinese locale. |
| `server.json` | Official MCP Registry metadata. |
| `skills/getting-started` | What paper is, what it can do, and good first things to ask. |
| `skills/work-together` | Read first, follow the approval settings and keep the receipt. |
| `assets/` | The paper logo, icons, listing cover and custom README artwork. |

## Your data

Your account and papers are stored by the hosted paper service. Outside mail, calendar connections and your own AI keys stay on your device. Read the details in the [privacy policy](https://paper.primitiveai.com.au/privacy.html) and the [terms](https://paper.primitiveai.com.au/terms.html).

This plugin runs no code on your computer. It adds two written guides and one connection, to paper's hosted server at `https://paper.primitiveai.com.au/mcp`. When your agent uses a paper tool, what it asks for and what it writes go to that server, and paper's answer goes back to the AI app you chose. Nothing connects until you sign in and choose the access.

## Help

- Connecting, access and disconnecting: [primitivepaper.com/connect](https://primitivepaper.com/connect)
- Website: [primitivepaper.com](https://primitivepaper.com)
- Email: [hello@primitiveai.com.au](mailto:hello@primitiveai.com.au)

## Licence

The plugin files in this repository are licensed under [Apache 2.0](LICENSE). paper itself is a hosted service covered by its [terms](https://paper.primitiveai.com.au/terms.html).

---

<p align="center">
  <img src="assets/logo.svg" alt="paper" width="28" height="28"><br>
  Made by <a href="https://primitiveai.com.au">primitive ai</a> in Perth.<br>
  For people who love what tech brings and still keep a notepad.
</p>

---

<p align="center"><a href="https://github.com/Primitivelabai">primitive ai labs</a> · <a href="https://primitiveai.com.au/showcase">Project showcase</a> · <a href="https://primitiveai.com.au/science">Science</a></p>
