# Developer guide

[Documentation](README.md) · [Automation JSON](reference/automations.md) · [WebSocket](reference/websocket.md) · [MQTT](reference/protocol.md)

## Read the state of a home

Create a dedicated API token under **Settings → Account**. Set `H2_TOKEN` in your shell using your preferred secret manager. Replace the server address as needed.

```sh
H2_URL=http://127.0.0.1:8123
curl -fsS -H "Authorization: Bearer $H2_TOKEN" "$H2_URL/api/entities"
curl -fsS -H "Authorization: Bearer $H2_TOKEN" "$H2_URL/api/states"
```

Entities describe capabilities. States contain current values and attributes, keyed by entity ID. For a live dashboard, connect to `/api/ws`, replace local state on each snapshot and merge subsequent changes as described in the [WebSocket reference](reference/websocket.md).

## Call a service

In a demo home, pick a light ID from the entity list and substitute it below. This sends a real command to the selected server.

```sh
curl -fsS -H "Authorization: Bearer $H2_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"entity_id":"light.hallway","data":{"brightness_pct":40}}' \
  "$H2_URL/api/services/light/turn_on"
```

Check each entry in `results`. HTTP 207 means at least one target failed. Inspect `/api/services` for available services and `/api/openapi.json` for the installed server's API schema.

## Create an add-on

1. Start from the [add-on template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template). Choose a stable lowercase ID using letters, digits, hyphens and underscores.
2. Declare the foreground command and any Settings inputs in `addon.json`. Hydrogen passes saved fields as environment variables. Avoid logging credentials.
3. Put the package in its own folder under the server's add-on directory. This defaults to `integrations` under the server working directory. Restart Hydrogen to discover manually installed packages.
4. Test setup, restart and disable in **Settings → Add-ons**. For device integrations, test discovery, state updates and disconnection using the [MQTT protocol](reference/protocol.md).
5. To share the package, follow the [official catalog's contribution instructions](https://github.com/Hydrogen-SmartHome/hydrogen-addons). Include only public source and required manifests. Leave out local credentials, runtime data and pairing files.
