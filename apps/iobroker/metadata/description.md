# ioBroker

ioBroker is one of the largest open-source smart home platforms. It acts as a central hub that connects devices and services from many different vendors (Zigbee, MQTT, Homematic, Sonos, PV inverters, cloud services and many more) through hundreds of adapters, implements rules and logic via JavaScript/TypeScript or Blockly, and is operated through the built-in admin (port 8081) and vis (port 8082) web interfaces.

This app package uses the well-maintained [buanet/iobroker](https://github.com/buanet/iobroker-docker) Docker image.

## Getting started

1. Install the app and open it via the Runtipi domain or port 8081.
2. On first launch the setup wizard appears (create the admin account).
3. Use the icon-based "Adapters" menu to install the adapters you need.

## Notes

- Data is stored persistently in `app-data/iobroker/data/iobroker`.
- For Zigbee/Bluetooth adapters, expose devices in the compose file later, e.g. `devices: - /dev/ttyUSB0:/dev/ttyUSB0` and if needed `privileged: true` or `cap_add: [NET_ADMIN]`.
- Updates: enter the new version in `config.json` and `docker-compose.yml`, then update the app in Runtipi. Alternatively use `buanet/iobroker:latest` (less controllable within Runtipi, hence a pinned version here).
