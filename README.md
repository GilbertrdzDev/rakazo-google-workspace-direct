# Google Workspace Direct for Rakazo

<img src="./assets/workspace.svg" alt="Google Workspace" width="220">

| Service | Google product icon |
| --- | --- |
| Google Sheets | <img src="./assets/sheets.svg" alt="Sheets" width="24"> |
| Google Docs | <img src="./assets/docs.svg" alt="Docs" width="24"> |
| Google Drive | <img src="./assets/drive.svg" alt="Drive" width="24"> |
| Gmail | <img src="./assets/gmail.svg" alt="Gmail" width="24"> |
| Google Calendar | <img src="./assets/calendar.svg" alt="Calendar" width="24"> |

Independent plugin, not endorsed by Google. The unmodified product artwork identifies the connected Google services and is sourced from the [Google Workspace brand guide](https://knowledge.workspace.google.com/admin/getting-started/brand-your-internal-communications-with-google-workspace).

The six SVG logos in `assets/` appear in this README. In Rakazo 0.20.0 and 0.21.0, **Connect apps** does not load custom SVG logos for plugins imported from GitHub.

Connect **Google Sheets, Docs, Drive, Gmail, and Google Calendar** to Rakazo using Google's official MCP endpoints. No Composio, API key, custom service, or Rakazo patch is required.

## Install and authorize

### Rakazo v0.21.0+ (recommended)

#### 1. Set up the shared OAuth client once

Shared MCP OAuth clients are available starting in Rakazo v0.21.0. See [Rakazo PR #6365](https://github.com/elie222/rakazo/pull/6365).

In Rakazo 0.21.0, open the Admin panel directly in your browser at `<your Rakazo web origin>/admin/defaults`. Under **Admin → Server defaults → MCP OAuth clients**, add one Google OAuth client with these values.

- **Authorization server / issuer** — `https://accounts.google.com`
- **MCP servers that use it** — `https://sheetsmcp.googleapis.com`, `https://docsmcp.googleapis.com`, `https://drivemcp.googleapis.com`, `https://gmailmcp.googleapis.com`, and `https://calendarmcp.googleapis.com`
- **Client ID** and **Client secret** — Use the Web OAuth client registered in Google Cloud with **Use this client for an AI-powered agent** enabled and `<your Rakazo web origin>/mcp/oauth/callback` as the redirect URI. Keep credentials and private URLs out of this repository.

Rakazo stores the shared client as a server setting, so it survives plugin reinstallation.

For self-hosted Rakazo, set `MCP_OAUTH_DEFAULT_CLIENTS` on the API and worker as a fallback when no clients are saved in Admin settings. Use the following JSON as its value.

```json
{
  "https://accounts.google.com": {
    "client_id": "YOUR_GOOGLE_CLIENT_ID",
    "client_secret": "YOUR_GOOGLE_CLIENT_SECRET",
    "servers": [
      "https://sheetsmcp.googleapis.com",
      "https://docsmcp.googleapis.com",
      "https://drivemcp.googleapis.com",
      "https://gmailmcp.googleapis.com",
      "https://calendarmcp.googleapis.com"
    ]
  }
}
```

#### 2. Install the plugin from GitHub

Open **Connect apps → Add custom → From GitHub** and preview the repository root. Confirm that all five servers appear and none are skipped, then install the plugin.

#### 3. Authorize and verify with least privilege

1. Limit bot assignments before authenticating. Use **Tool permissions** (`Default`, `Allow`, `Ask`, `Block`) when you need per-tool restrictions.
2. Select **Sign in** on each connector. Rakazo uses the shared client credentials for all five connectors. Google may still ask for consent per service. Approve only the scopes you need.
3. Start with read-only checks. List Gmail messages, upcoming Calendar events, and Drive files you own. Read one Google Doc and one Google Sheet you own before expanding permissions or migrating workflows.

### Rakazo 0.20.0 (legacy per-connector OAuth)

After importing the plugin, open **Manage MCP servers → Advanced** for each server and enter the registered Google Web OAuth client ID and secret. Register the client with **Use this client for an AI-powered agent** enabled and the exact redirect URI shown by Rakazo. Re-enter these settings for each connector if you reinstall the plugin.

See [Rakazo plugin format](https://github.com/elie222/rakazo/blob/v0.21.0/docs/build-a-plugin.md) and [Google Workspace MCP configuration](https://developers.google.com/workspace/guides/configure-mcp-servers).

## Windows desktop sign-in workaround

If sign-in stalls in the Windows desktop app, open the same Rakazo deployment in your browser and select **Sign in** for the connector there. Complete Google consent in Rakazo web so Rakazo stores the token on the server. The Windows desktop app can then use that connection when signed in to the same Rakazo account.

## Gmail and Google Calendar

Rakazo pins installed plugins to a commit. To upgrade an older plugin installation, uninstall and reinstall from the repository root, then restore bot assignments and any applicable per-connector OAuth settings from Rakazo 0.20.0. In Rakazo v0.21.0+, the shared OAuth client saved in Admin survives reinstallation.

Enable the Gmail API, Google Calendar API, and their MCP services in the registered Google Cloud project. Use the exact web callback Rakazo displays when registering Google OAuth.

Use read-only scopes where available and leave bot assignments off until explicitly needed. Validate Gmail by listing messages and Google Calendar by listing upcoming events. Keep those tests read-only.
