# Telegraf configuration for MQTT to HEC

This directory contains configuration files for Telegraf to bridge data from MQTT to HEC.

Telegraf runs on ubuntu docker container configured with Docker Compose version v2.40.3. We are running 1.34.4 version of Telegraf image.

Any configuration files that usually go in `/etc/telegraf/` are stored here for easy reference and version control and shall be mounted into the container at runtime.

An .env file is used to store environment variables such as hec ip and port, credentials and MQTT server address, port, username, password and topic.

## Configuration Files

- `telegraf.conf`: Main Telegraf agent configuration (intervals, buffering).
- `conf.d/mqtt.conf`: Configuration for MQTT input plugin (`inputs.mqtt_consumer`).
- `conf.d/hec.conf`: Configuration for Splunk HEC metrics output (`outputs.splunkmetric`).

## Quickstart

```bash
cd telegraf-mqtt2hec
cp .env.example .env
# Edit .env to set MQTT broker and Splunk HEC values
docker compose up -d
docker compose logs -f telegraf-mqtt2hec
```

## Testing

Publish a test JSON metric to MQTT (example with mosquitto_pub):

```bash
mosquitto_pub -h $MQTT_HOST -p $MQTT_PORT -t "${MQTT_TOPIC}" -m '{"time": 1732588800, "cpu": 0.42, "mem": 512}'
```

Telegraf should consume it and forward to Splunk via HEC. 

## Environment Variables (.env)

See `.env.example` for all available variables including `HOST_BIND_IP` to restrict host interface binding and `SPLUNK_HEC_INSECURE_SKIP_VERIFY` for TLS certificate validation behavior.

## Networking Notes

Container runs on a custom bridge network `mqtt2hec_net`. Adjust `HOST_BIND_IP` in `.env` (default `0.0.0.0`) if you need to limit exposed interface binding.