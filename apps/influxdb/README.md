# InfluxDB

InfluxDB keeps numbers with a time: sensor values, power use, machine load. Chronograf, the page you open, shows them as charts.

## First start

1. Open the app. Chronograf is already connected to the database.
2. Under **Explore** you can look at data and build a chart.

## Good to know

- **Chronograf has no login of its own**, and it can read and delete everything in the database. Harbor puts its own password in front of new installs: keep it on.
- **Harbor publishes only the Chronograf page.** Devices and programs outside this app cannot write to the database directly. If you need that, choose InfluxDB 2.
- Harbor shows a password for the user `admin` after install. It belongs to the database, and Chronograf already uses it.
- The version number on the app's page is Chronograf's.

## What is kept

- `influxdb`: The measurements.
- `chronograf`: Dashboards and page settings.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://www.influxdata.com/
- Source code: https://github.com/influxdata/influxdb
- Help: https://community.influxdata.com

## Pictures

- The icon is the same picture as `influxdb.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
