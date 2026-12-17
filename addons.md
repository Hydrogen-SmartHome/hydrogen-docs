# Add-ons

[Documentation](README.md) · [Official packages](https://github.com/Hydrogen-SmartHome/hydrogen-addons) · [Developer guide](development.md)

## Install from Settings

1. Sign in as an administrator. Open **Settings → Add-ons**. If the add-on is already installed, skip to step 3.
2. Open **Add-on marketplace → Browse**, check the catalog source, then search and select **Install**. Packages run with the server process's operating system permissions. Only install code you trust.
3. Check the package README for runtime dependencies on the server. Installation copies the package files. For Python bridges using Hydrogen's SDK, run the following once from the Hydrogen Home repository root.

   ```sh
   python3 -m venv .venv
   .venv/bin/pip install ./sdk/python
   ```

4. Under **Add-ons**, choose **Set up**, fill in the fields and select **Save and enable**. For packages without fields, choose **Enable**.
5. Check **Settings → Devices** and assign new devices to rooms. **Running** confirms that the process started. Verify a live reading or a playback action to confirm the connection.

## Connection details

| Package | What to provide | What to expect |
| --- | --- | --- |
| Bambu Lab | Printer address, serial number, LAN access code and optional name | Read-only progress and temperatures. Verify the address before the first connection, which pins the printer certificate. |
| Home Assistant | Server URL, long-lived access token and optional entity filter | Import rooms and devices and control supported entities. |
| Jellyfin | Server URL and API key | Start playback on a remote-controllable client to see a player. |
| Audiobookshelf | Server URL and listener's token | Most recently updated unfinished book and progress percentage. |
| Apple Home & Siri | A dedicated token from **Settings → Account**, optionally a comma-separated list of entity IDs | Install Node.js 22 and run `npm ci` in the installed HomeKit folder. Follow the [package instructions](https://github.com/Hydrogen-SmartHome/hydrogen-addons) to pair. |
| Uptime log | Python 3 on the server | A simple example process for testing supervision. |

For media servers, use a URL reachable from the Hydrogen machine. Include any base path and avoid redirects. A phone's localhost address refers to the phone itself.

## Change a connection

Choose **Edit**. Leave a saved password field blank to reuse the existing value. Re-enter the credential when changing the destination address or printer serial number. Saving restarts the bridge. **Disable** stops it and preserves settings.

Hydrogen can use a bundled catalog when the official release is unavailable. Check the source in the marketplace before installing. If installation fails, verify that the server can write to the add-on directory and that no folder already exists with the same ID.
