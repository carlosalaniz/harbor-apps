# Grafana

Grafana draws charts from data that other programs collect, and warns you when a number goes too high or too low.

## First start

1. Sign in as `admin` with the password `admin`, and set a new password when it asks.
2. Under **Connections**, add a data source, for example InfluxDB.
3. Make a dashboard and add your first chart.

## Good to know

- Grafana collects nothing by itself. You need something that does, such as InfluxDB.

## What is kept

- `data`: Dashboards, users, alerts and settings.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://grafana.com
- Source code: https://github.com/grafana/grafana
- Help: https://community.grafana.com

## Pictures

- The icon is the same picture as `grafana.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
