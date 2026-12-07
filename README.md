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

The six SVG logos in `assets/` appear in this README. In Rakazo 0.20.0, **Connect apps** shows no custom logos for plugins imported from GitHub.

Connect **Google Sheets, Docs, Drive, Gmail, and Google Calendar** to Rakazo using Google's official MCP endpoints. No Composio, API key, custom service, or Rakazo patch is required.

## Install and authorize in Rakazo 0.20.0

1. In Rakazo, open **Connect apps → Add custom → From GitHub** and preview the published plugin folder. Check that exactly five servers are listed and none are skipped.
2. From **Manage MCP servers**, open each server's **Advanced** settings. Enter the registered Google Web OAuth client ID and secret there only. The registration needs **Use this client for an AI-powered agent** and the exact redirect URI shown by Rakazo. Do not add credentials or private URLs to this repository.
3. Limit bot assignments before authenticating. Select **Sign in** for each server and approve only the scopes needed. Start with a disposable, app-authorized file and use file-level access where supported. Do not grant full Drive access just to test.
4. Verify a read and a deliberate write on the disposable file, confirm token refresh, and check that unassigned bots cannot access the tools. Do not migrate an existing workflow until the checks pass.

See [Rakazo plugin format](https://github.com/elie222/rakazo/blob/v0.20.0/docs/build-a-plugin.md) and [Google Workspace MCP configuration](https://developers.google.com/workspace/guides/configure-mcp-servers).

## Shared OAuth client in the next Rakazo release

The next Rakazo release is expected to include deployment-wide OAuth defaults from [Rakazo PR #6365](https://github.com/elie222/rakazo/pull/6365). Once you upgrade to a release that includes it, open **Admin → Server defaults → MCP OAuth clients** and add one Google OAuth client. Enter `https://accounts.google.com` as the issuer, enter the client credentials, and allow the five HTTPS origins shown below. Register the Rakazo web callback (`<your Rakazo web origin>/mcp/oauth/callback`) on the Google OAuth client.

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

The shared client is a server setting and survives plugin reinstallation. Select **Sign in** for each connector you want to use. Google may still ask for consent per service.

## Windows desktop sign-in workaround

Open the same Rakazo deployment in your browser and select **Sign in** for the connector there. Complete Google consent in Rakazo web so Rakazo stores the token on the server. The Windows desktop app can then use that connection when signed in to the same Rakazo account.

## Gmail and Google Calendar

Rakazo pins installed plugins to a commit. To upgrade from an older version, uninstall and reinstall from the repository root, then restore bot assignments and any per-connector OAuth settings.

Enable the Gmail API, Google Calendar API, and their MCP services in the registered Google Cloud project. Use the exact web callback Rakazo displays when registering Google OAuth.

Use read-only scopes where available and leave bot assignments off until explicitly needed. Validate Gmail by listing messages and Google Calendar by listing upcoming events. Keep those tests read-only.
