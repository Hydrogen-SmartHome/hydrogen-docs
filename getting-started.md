# Getting started

[Documentation](README.md) · [Add-ons](addons.md) · [Operations](operations.md)

## Try a virtual home

Install Git, stable Rust with Cargo, Node.js 22 and pnpm. Run these commands from a terminal.

```sh
git clone https://github.com/Hydrogen-SmartHome/hydrogen-home.git
cd hydrogen-home
(cd web && pnpm install --frozen-lockfile && pnpm build)
cargo run --release -- --data ./demo-data --demo --bind 127.0.0.1:8123 --mqtt-bind 127.0.0.1:1883
```

Open [the dashboard](http://127.0.0.1:8123). Create the first administrator, set your location for sunrise and sunset calculations, and confirm the suggested rooms. Open a room, toggle a light and check the room summary. The demo has its own data directory. Press Ctrl+C to stop the server.

## Connect real devices

From the same checkout, start a separate home. Use a trusted network during first setup. The default HTTP and MQTT listeners accept connections on all interfaces.

```sh
./target/release/hydrogen --data ./data --integration mqtt-discovery --integration lan
```

Open port 8123 on the server in a browser and complete onboarding again. The LAN integration scans for supported local devices. The MQTT discovery bridge accepts compatible announcements from systems such as Zigbee2MQTT and ESPHome. See [broker access](reference/protocol.md#broker-access) for credentials.

In **Settings → Rooms**, create any missing rooms. In **Settings → Devices**, assign each device to a room. A device can expose multiple entities. For example, a smart plug may expose a switch and a power sensor.

## Docker alternative

With Docker available, run from the root of the Hydrogen Home checkout.

```sh
docker build -t hydrogen .
docker run -d --name hydrogen --restart unless-stopped \
  -p 8123:8123 -p 1883:1883 -v hydrogen:/data hydrogen
```

The volume preserves configuration and history across container replacement. On a bridge network, mDNS may miss devices. Pass `-e H2_LAN_HOSTS=192.168.1.42,192.168.1.43` before the image name with your device addresses. The stock minimal image lacks the Python and Node runtimes used by optional add-ons.
