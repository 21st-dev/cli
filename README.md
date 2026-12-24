<p align="center">
  <a href="https://21st.dev"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg"><img src=".github/assets/logo-light.svg" height="32" alt="21st"></picture></a>
</p>

<p align="center">
  <a href="https://21st.dev"><img src=".github/assets/marks.png" width="152" alt=""></a>
</p>

<h1 align="center">21st CLI</h1>

<p align="center"><strong>Give your agent taste</strong></p>

<p align="center">
  Find real interfaces, keep a Taste for your project, draw on a canvas
  and check what you built.
</p>

<p align="center">
  <a href="https://21st.dev">Open 21st</a> ·
  <a href="https://help.21st.dev/cli">Guides</a> ·
  <a href="https://www.npmjs.com/package/@21st-dev/cli">npm</a> ·
  <a href="https://21st.dev/docs/cli">Every command</a> ·
  <a href="https://x.com/i/chat/group_join/g2131617220790821258/8G9mRT8ILp">Community on X</a>
</p>

```bash
npx -y @21st-dev/cli@latest setup
```

One command, run by you or your agent. It connects Claude Code, Codex, Cursor and VS Code, adds `21st` to your terminal, brings what it needs with it, and signs you in once in the browser. Run it again to update or repair. It needs Node 18 or newer.

<p>
  <a href="https://21st.dev/docs/connect">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/terminal-phone.webp">
      <img src=".github/assets/terminal.webp" width="100%" alt="Claude Code recalls the project's Taste and publishes two pricing directions to a 21st canvas.">
    </picture>
  </a>
</p>

Restart your agent, then ask in your own words:

- "Find a pricing section with a yearly switch"
- "Recall my Taste and draw two directions for pricing"
- "Check my last commit for UI bugs"

Your agent runs the commands below by itself. You can run them too.

### <a href="https://21st.dev/docs/inspiration"><img src=".github/assets/icon-inspiration.png" height="22" align="top" alt=""></a> Find

```bash
21st find "pricing table"         # components, themes, templates and more
21st find 1234                    # the code of one result
21st show "hero section"          # numbered options to pick from
21st add shadcn/accordion         # into your project, with its dependencies
```

<p>
  <a href="https://21st.dev/docs/inspiration">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/inspiration-phone.webp">
      <img src=".github/assets/inspiration.webp" width="100%" alt="Searching 21st for the moment “Send invitations”. One result is picked and saved to Personal Taste.">
    </picture>
  </a>
</p>

### <a href="https://21st.dev/docs/taste"><img src=".github/assets/icon-taste.png" height="22" align="top" alt=""></a> Taste

```bash
21st init                                       # link this folder to a project
21st taste add first.png --note "Calm spacing"  # keep a picture and say why
21st taste remember "prefer short headings"     # keep a preference in words
21st taste recall                               # what your agent will read
```

<p>
  <a href="https://21st.dev/docs/taste">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/taste-phone.webp">
      <img src=".github/assets/taste.webp" width="100%" alt="A landing page saved to Taste with the note “Keep this calm spacing” and the reason “it reads well on a phone”.">
    </picture>
  </a>
</p>

### <a href="https://21st.dev/docs/canvas"><img src=".github/assets/icon-iteration.png" height="22" align="top" alt=""></a> Canvas

```bash
21st create list                          # canvases and pages your agent made
21st create open <id>                     # a link to view one on this computer
21st create share <id> --version 2 --yes  # put one version on 21st.dev
```

<p>
  <a href="https://21st.dev/docs/canvas">
    <picture>
      <source media="(max-width: 600px)" srcset=".github/assets/iteration-phone.webp">
      <source media="(prefers-reduced-motion: reduce)" srcset=".github/assets/iteration.webp">
      <img src=".github/assets/iteration-loop.webp" width="100%" alt="Two directions of a launch page side by side on a canvas. A comment on the second one asks for a smaller headline, and version 2 follows.">
    </picture>
  </a>
</p>

### <a href="https://21st.dev/docs/design-bug-bot"><img src=".github/assets/icon-design-bug-bot.png" height="22" align="top" alt=""></a> Check

```bash
21st check src/                   # offline, line by line
21st check src/ --fix             # fix what is safe to change by itself
21st check --commit HEAD          # only the lines of one commit
21st bot setup                    # reviews on your pull requests
```

It names the file, the line and the problem:

```text
src/invite.tsx:4:38 warning motion-transition-all transition-all can animate unintended layout properties.
src/invite.tsx:5:7 error a11y-img-alt Image is missing an alt attribute.
```

## If something does not work

```bash
21st doctor                       # what is wrong and how to fix it
21st login --paste                # sign in on a machine without a browser
21st help all                     # every command
```

Set `DO_NOT_TRACK=1` to turn usage reports off.

## Links

- MCP server: `https://21st.dev/api/mcp`
- Plugins: [Claude Code](https://github.com/21st-dev/claude-code-plugin), [Codex](https://github.com/21st-dev/codex-plugin), [OpenCode](https://github.com/21st-dev/opencode-21st), [Cursor and others](https://github.com/21st-dev/magic-mcp)
- Something is broken: open an issue here or write to [support](https://21st.dev/mcp/support)

## About the code in this repository

It is the first version from 2025, which only installed the Magic MCP. The CLI on npm is a new program under the same name and is not built from this code. Old `@21st-dev/magic` configs keep working.
