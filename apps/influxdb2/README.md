# InfluxDB 2

InfluxDB 2 keeps numbers with a time: sensor values, power use, machine load. Programs such as Home Assistant or Grafana can write to it and read from it.

## First start

1. Press **Get Started**. Choose a user name, a password, an organization name and a first bucket (the place your data goes).
2. Copy the operator token it shows and keep it in your password manager. You see it only once.
3. Under **Load Data**, **API Tokens**, make a smaller token for each program that writes or reads.

## What is kept

- `data`: The measurements, users and dashboards.
- `config`: Settings of the command-line tool.

Harbor keeps this when you update the app, and when you remove it unless you choose **Delete everything**. It never deletes a folder of your own.

## Links

- Website: https://www.influxdata.com/
- Source code: https://github.com/influxdata/influxdb
- Help: https://community.influxdata.com

## Pictures

- The icon is the same picture as `influxdb.png` in [dashboard-icons](https://github.com/homarr-labs/dashboard-icons) (Apache-2.0).
- Names and logos belong to their owners. This package is not made or endorsed by the project.
