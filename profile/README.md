[![Gomnee, the marketing plugin for Claude](https://raw.githubusercontent.com/GOMNEE/.github/main/profile/gomnee.svg)](https://gomnee.com/)

**Gomnee is the marketing plugin for Claude that helps founders get seen.** It researches your market and publishes what you approve.

You talk to Claude. Gomnee brings it current data about your market, Claude does the writing, and the finished piece goes to your website, Instagram or X. You get the last word.

[**Add Gomnee to Claude**](https://claude.ai/directory/connectors/gomnee) · [What is Gomnee? The full story](https://gomnee.com/blog/what-is-gomnee) · [Support](mailto:support@gomnee.com)

Your first post is free. After that, plans start at US$19 a month for each company. The free Claude plan is enough.

### Connect your own website

Today Gomnee publishes to WordPress, Framer, Ghost or your own CMS. More to come. For your own CMS, give your coding agent [this guide](https://gomnee.com/.well-known/agent-skills/make-site-gomnee-ready/SKILL.md).

### How to get Gomnee’s skills

[Connect Gomnee to Claude](https://claude.ai/directory/connectors/gomnee). Gomnee delivers its skills directly through its MCP server, so there’s no separate plugin to install.

<details>
<summary>Already installed the old plugin in Claude Code?</summary>

The old plugin used tools that are no longer available. To remove it, run:

```sh
claude plugin uninstall gomnee@gomnee
claude plugin marketplace remove gomnee
```

Then add the current server to Claude Code:

```sh
claude mcp add --scope user --transport http gomnee https://app.gomnee.com/mcp
```

Open `/mcp`, choose Gomnee and sign in.

</details>

---

[Federico Jan](https://x.com/federicojan_) makes Gomnee. It's independent of Anthropic, the company that makes Claude.
