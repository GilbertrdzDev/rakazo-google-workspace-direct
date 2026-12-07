# Google Workspace Direct for Rakazo

Connect **Google Sheets, Docs, Drive, Gmail, and Google Calendar** to Rakazo using Google's official MCP endpoints. No Composio, API key, custom service, or Rakazo patch is required.

## Install and authorize

1. In Rakazo, open **Connect apps → Add custom → From GitHub** and preview the published plugin folder. Check that exactly five servers are listed and none are skipped.
2. From **Manage MCP servers**, open each server's **Advanced** settings. Enter the registered Google Web OAuth client ID and secret there only. The registration needs **Use this client for an AI-powered agent** and the exact redirect URI shown by Rakazo. Do not add credentials or private URLs to this repository.
3. Limit bot assignments before authenticating. Select **Sign in** for each server and approve only the scopes needed. Start with a disposable, app-authorized file and use file-level access where supported. Do not grant full Drive access just to test.
4. Verify a read and a deliberate write on the disposable file, confirm token refresh, and check that unassigned bots cannot access the tools. Do not migrate an existing workflow until the checks pass.

See [Rakazo plugin format](https://github.com/elie222/rakazo/blob/v0.20.0/docs/build-a-plugin.md) and [Google Workspace MCP configuration](https://developers.google.com/workspace/guides/configure-mcp-servers).

## Gmail and Google Calendar

Version 1.1.0 includes both services in the main plugin. For an existing 1.0.0 installation that should remain untouched, use the optional [Mail & Calendar companion](https://github.com/GilbertrdzDev/rakazo-google-workspace-direct/tree/main/mail-calendar) as a separate plugin folder, without reinstalling the existing Sheets, Docs, and Drive connectors. Rakazo pins installed plugins to a commit.

Enable the Gmail API, Google Calendar API, and their MCP services in the registered Google Cloud project. Configure Google OAuth in Rakazo for each new connector and authorize from the web app using the exact callback Rakazo displays. Keep the client secret out of Git.

Start with read-only access where available. Leave bot assignments off until explicitly needed. Validate with a read-only test; do not send email, change an event, or invite anyone as part of setup.
