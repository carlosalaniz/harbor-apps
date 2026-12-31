# MQTTX Web

A test tool for MQTT, the messages many smart-home devices use. Connect to your MQTT server from the browser, watch what devices send and send messages yourself.

## First run

1. You need an MQTT server (a broker) first; this app does not include one.
2. Press **New Connection** and enter the server's address. Your browser connects by WebSocket, so the broker must have that turned on.

## Good to know

- **Login.** MQTTX Web has no login of its own. Harbor asks for its own password first on new installs. Turn that off on the app page only if everyone who can reach the app may use it.
- If you open MQTTX Web over HTTPS, the browser only lets it connect to a broker that offers secure WebSocket (`wss://`).

## Links

- Website: https://mqttx.app/
- Source code: https://github.com/emqx/MQTTX
- Help: https://github.com/emqx/MQTTX/discussions

## Pictures

The icon is the app's logo. Which file it was made from was not recorded. Names and logos belong to their owners.
