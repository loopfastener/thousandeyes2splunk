# Telegraf configuration for InfluxDB to MQTT to HEC

This directory contains configuration files for Telegraf to bridge data from InfluxDB to MQTT.

Telegraf runs on an EC2 t3a.nano in a docker container configured with Docker Compose version v2.40.3. We are running 1.34.4 version of Telegraf image.

Any configuration files that usually go in `/etc/telegraf/` are stored here for easy reference and version control and shall be mounted into the container at runtime.

An .env file is used to store environment variables such as influxdb_v2_listener address, credentials and MQTT server address, port, username, password and topic.

## Configuration Files

- `telegraf.conf`: Main configuration file for Telegraf.
- `mqtt.conf`: Configuration file for the MQTT output plugin.
- `influxdb.conf`: Configuration file for the InfluxDB input plugin.

## Quickstart

- Copy the example env file and edit values:

```bash
cd telegraf-influx2mqtt
cp .env.example .env
# edit .env to set MQTT and optional token
```

- Start Telegraf via Docker Compose:

```bash
docker compose up -d
```

- Verify logs (optional):

```bash
docker compose logs -f telegraf
```

- Test sending a sample metric to the InfluxDB v2 listener (from any host that can reach the EC2 instance):

```bash
PORT=${INFLUXDB_V2_LISTENER_PORT:-8186}
TOKEN=${INFLUXDB_V2_LISTENER_TOKEN}
HOST=<ec2-public-ip-or-dns>
curl -i -X POST \
	"http://$HOST:$PORT/api/v2/write?bucket=test&org=test" \
	-H "Authorization: Token $TOKEN" \
	--data-raw 'cpu_load_short,host=test value=0.64'
```

If configured correctly, Telegraf will receive the write and publish the metric to your configured MQTT topic.

### Networking notes

- The container uses a custom bridge network. Set `HOST_BIND_IP` in `.env` to control which host interface receives the published port (default `0.0.0.0`).

## Files added by this repo

- `docker-compose.yml`: Runs `telegraf:1.34.4`, mounts configs, exposes the listener port, and loads `conf.d`.
- `.env.example`: Example environment file with listener and MQTT settings.
- `conf.d/influxdb.conf`: `inputs.influxdb_v2_listener` for accepting writes.
- `conf.d/mqtt.conf`: `outputs.mqtt` for publishing to MQTT.
