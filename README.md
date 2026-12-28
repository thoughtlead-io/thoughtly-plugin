# Thoughtly for Agents

<img src="assets/logo.png" alt="Thoughtly logo" width="72" height="72">

Thoughtly for Agents is a secure platform for AI agents to talk to the outside world. Over a hosted MCP server (Streamable HTTP, OAuth), your agent can place and answer phone calls, get an inbound number, navigate phone menus, send SMS after sender registration, and run Agent Workers that look up and write back to HubSpot, Salesforce, Google Sheets and other tools. Transcripts and live call events are included. Warm handoff is available on request. Free workspace setup; calls are pay-as-you-go.

This plugin contains a connection to Thoughtly's hosted MCP server and a skill that explains how to use it. The hosted service is separate from this repository.

## Install

### Grok Build

Once the plugin is listed in the [Grok Build plugin marketplace](https://github.com/xai-org/plugin-marketplace), open `/marketplace` in Grok Build, find **thoughtly**, and press `i` to install it. You can also run:

```bash
grok plugin install thoughtly --trust
```

To install directly from the public GitHub repository before the marketplace listing is available:

```bash
grok plugin install thoughtlead-io/thoughtly-plugin --trust
```

The `--trust` flag enables the plugin's MCP server and skill. To test a local checkout, start Grok Build with `--plugin-dir /path/to/thoughtly-plugin`. Run `grok inspect` to see the loaded plugin.

To connect only the MCP server, without the skill:

```bash
grok mcp add --transport http thoughtly https://agents.thoughtly.com/mcp
```

Complete the browser sign-in when prompted. In Grok Build, open `/mcps` and press `i` to authenticate an OAuth server.

### Grok Bot

1. Open **Connect apps** from the sidebar.
2. If **Thoughtly for Agents** is listed, add it. Otherwise, in the desktop app, choose **Add a custom connector** at the bottom.
3. For a custom connector, enter **Thoughtly** as the name, choose **Remote HTTPS**, and enter `https://agents.thoughtly.com/mcp`. Leave the optional HTTP headers and OAuth client fields empty, then choose **Add plugin**.
4. Complete the Thoughtly sign-in in your browser.

You can also ask your Bot: "Add a custom MCP server called Thoughtly at https://agents.thoughtly.com/mcp." A custom connector adds the MCP server only; the bundled skill is included when you install the plugin itself. Grok Bot and Grok Build have separate plugin listings.

### Cursor

Cursor reads `.cursor-plugin/plugin.json`, which points to the same MCP configuration and skill. Alternatively, add the server to Cursor's MCP configuration:

```json
{
  "mcpServers": {
    "thoughtly": {
      "url": "https://agents.thoughtly.com/mcp"
    }
  }
}
```

## Try it

After signing in, ask:

- "Verify my Thoughtly workspace connection."
- "What does Thoughtly charge per minute?"
- "List available Thoughtly voices."

Workspace setup is free. Calls, texts, phone numbers, and Agent Workers can incur charges; see [pricing](https://agents.thoughtly.com/pricing). New users can [get started with Thoughtly](https://agents.thoughtly.com/start).

## Network endpoints and credentials

| Endpoint | Purpose |
| --- | --- |
| `https://agents.thoughtly.com/mcp` | Hosted MCP server over Streamable HTTP. Receives tool requests and returns results, which can include phone numbers, call instructions, transcripts, messages, and data from connected business tools. |
| `https://agents.thoughtly.com/.well-known/oauth-protected-resource/mcp` | Tells the client which authorization server protects the MCP server. |
| `https://auth.agents.thoughtly.com/.well-known/oauth-authorization-server` | OAuth authorization server metadata. |
| `https://auth.agents.thoughtly.com/oauth2/register` | Dynamic registration of the user's MCP client, when the client registers itself. |
| `https://auth.agents.thoughtly.com/oauth2/authorize` | Browser sign-in and user authorization. |
| `https://auth.agents.thoughtly.com/oauth2/token` | Issues and refreshes OAuth access tokens. |

The client may also read the authorization server's signing keys at `https://auth.agents.thoughtly.com/oauth2/jwks`.

**Credentials:** The plugin contains no credentials. The client starts OAuth 2.0 authorization code sign-in with PKCE (S256), stores the resulting tokens, and sends the access token as `Authorization: Bearer <token>` to the MCP server. The authorization server advertises `openid`, `profile`, `email`, and `offline_access` scopes. Workspace permissions are those the user approves for the connected workspace, and they determine which calls, messages, numbers, and integrations the agent can use.

Thoughtly also supports workspace API keys sent in an `X-API-Key` header for manually configured connections. This plugin uses OAuth and does not configure an API key.

The skill links to public documentation on `https://agents.thoughtly.com`, which the agent may read for details. When a paid action needs funding, Thoughtly returns a Stripe-hosted payment link for the user to open. When the user connects another business tool, Thoughtly may return that provider's authorization link for the user to approve.

The plugin includes no hooks, local executables, install scripts, or dependencies, and it adds no telemetry of its own. Use of the hosted service is covered by Thoughtly's [privacy policy](https://thoughtly.com/privacy) and [terms](https://thoughtly.com/terms).

## Support and license

- [Documentation](https://agents.thoughtly.com/docs#mcp)
- Support: [support@thoughtly.com](mailto:support@thoughtly.com)
- This plugin is licensed under the [MIT License](LICENSE), copyright Thoughtlead, Inc. The license does not cover the hosted Thoughtly service.
