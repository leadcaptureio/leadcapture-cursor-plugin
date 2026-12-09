# LeadCapture for Cursor

Capture and qualify leads with verified data.

This plugin connects Cursor to the LeadCapture MCP server, so your agent can build and run your own branded lead funnels, forms, quizzes and landing pages. Describe what you want, review the draft, and publish when you are ready.

## What your agent can do
- Build a draft funnel from a brief, with a form, a thank-you step and a clearly marked test lead plus a preview link (`create_first_funnel`).
- Edit steps, fields, conditional routing, lead scoring, calculators and styling.
- Set up and test lead delivery to your buyers and CRMs, and audit the account for anything quietly broken.
- Read funnel and step-level analytics, find where visitors drop off, and run A/B experiments.

Every agent change is snapshotted and restorable. Anything a visitor would notice, such as publishing or changing where leads go, asks for your confirmation first. Integration credentials are never shown to the agent.

## What is in this repository
- `.cursor-plugin/plugin.json`: the plugin manifest.
- `mcp.json`: the connection to the LeadCapture MCP server at `https://my.leadcapture.io/api/mcp`.
- `skills/connect-leadcapture/SKILL.md`: a skill that helps you connect an existing account or get a sandbox key if you have none yet.
- `assets/logo.png`: the plugin icon.

## Install
1. Install this plugin from the Cursor Marketplace, or add this repository as a plugin.
2. Set `LEADCAPTURE_API_KEY` (Plugins, Configure). Get a key from LeadCapture under Agent Access, or ask your agent to run the `connect-leadcapture` skill.
3. Ask Cursor: "Call whoami, tell me which account I'm in, and build a draft first funnel I can preview."

To connect without the plugin, add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "leadcapture": {
      "url": "https://my.leadcapture.io/api/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

Keep your key out of git.

## No account yet?
The `connect-leadcapture` skill asks for your work email and your agreement to the terms, then requests a sandbox key for you. The key can build draft funnels right away. LeadCapture emails you a confirmation link. Until you click it, the key cannot publish, read leads or set up lead delivery. A business email is required.

Prefer the web? https://my.leadcapture.io/signup?ref=cursor_mcp

## Privacy and support
- Privacy policy: https://leadcapture.io/privacy-policy/. This plugin contains no code that collects data. It only configures the MCP connection and a skill.
- Terms: https://leadcapture.io/terms-of-use/
- Support: support@leadcapture.io
- Setup guide: https://leadcapture.io/mcp/

## License
MIT. See [LICENSE](LICENSE).
