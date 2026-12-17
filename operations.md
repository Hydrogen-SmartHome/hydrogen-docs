# Operations

[Documentation](README.md) · [Getting started](getting-started.md) · [Add-ons](addons.md)

## Backup and recovery

1. As an administrator, choose **Settings → Backup → Download backup**. Store the `.h2backup` file privately. It contains the database, including user and add-on settings, and MQTT credentials.
2. Keep a separate copy of installed add-on source, pairing identities and external runtime data. The database snapshot does not contain these files.
3. Before restoring, take another backup of the current home. Select the restore option under **Settings → Backup**, choose the backup and confirm. Changes made after the snapshot are replaced.
4. After Hydrogen restarts, sign in with an account from the restored snapshot. Check rooms, automation states and device connectivity. The previous database remains in the data directory as `hydrogen.before-restore-<time>.db`.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| The web app is unreachable | Run `curl -fsS http://127.0.0.1:8123/api/health` on the server. Check the bind address and port mappings. |
| A new setup screen appears unexpectedly | Check the data directory or Docker volume before creating another account. Relative data paths depend on the working directory. |
| LAN devices are missing | Check the [LAN discovery settings](reference/protocol.md#lan-discovery) and whether multicast reaches the server. |
| MQTT devices are missing | Check broker credentials, discovery prefix and whether the discovery integration is running. |
| An add-on says Retrying | Look at the server logs for missing runtimes, dependency failures and connection errors. Redact credentials before sharing logs. |
| A sensor stays unavailable | Confirm that the upstream device reports the reading and that Hydrogen's broker is enabled. |
