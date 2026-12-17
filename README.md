<div align="center">
<img src="https://raw.githubusercontent.com/Hydrogen-SmartHome/hydrogen-home/main/web/static/assets/hydrogen-180.png" width="72" alt="Hydrogen">
<h1>Hydrogen documentation</h1>

Run Hydrogen on your hardware, connect devices and build automations.

[First launch](getting-started.md) &nbsp; | &nbsp; [Server help](operations.md) &nbsp; | &nbsp; [Developer guide](development.md)

</div>

## Choose a task

[Hydrogen Home](https://github.com/Hydrogen-SmartHome/hydrogen-home) runs your smart home on your own hardware. A browser connects to the server for control. Integrations discover devices, report changes and handle commands.

| Goal | Start here |
| --- | --- |
| Try a virtual home or install on your network | [Getting started](getting-started.md) |
| Connect a printer, media server or Apple Home | [Add-ons](addons.md) |
| Build a motion light or timed action | [Automations](reference/automations.md) |
| Back up or troubleshoot a server | [Operations](operations.md) |
| Write a script or publish an add-on | [Developer guide](development.md) |
| Implement device discovery and state updates | [MQTT protocol](reference/protocol.md) |
| Subscribe to live state changes | [WebSocket API](reference/websocket.md) |

## Repositories

- [Hydrogen Home](https://github.com/Hydrogen-SmartHome/hydrogen-home) contains the server, web app, SDKs and [OpenAPI specification](https://github.com/Hydrogen-SmartHome/hydrogen-home/blob/main/docs/openapi.json).
- [Official add-ons](https://github.com/Hydrogen-SmartHome/hydrogen-addons) contains the installable packages and catalog.
- [Add-on template](https://github.com/Hydrogen-SmartHome/hydrogen-addon-template) is a starting point for your own package.

## Reference versions

The guides target the current source tree. The [reference](reference/) pages are a snapshot of the [core documentation](https://github.com/Hydrogen-SmartHome/hydrogen-home/tree/d7b2dab8569e303d5b3aa8269bc284da8020672a/docs). For the exact HTTP endpoints available on your server, open `/api/openapi.json` on that server.
