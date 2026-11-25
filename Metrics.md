Prometheus scrapes the API at `http://api:3001/metrics` inside the Compose network. The production stack keeps both the exporter and Prometheus internal. From the production checkout, run this to inspect the exporter.

```sh
docker compose exec -T api wget -qO- http://127.0.0.1:3001/metrics
```

The development stack exposes the Prometheus UI at `http://localhost:9090`. See the [metrics reference](https://github.com/ZitaneLabs/hdrop/blob/development/docs/metrics.md) for metric names and the [scrape configuration](https://github.com/ZitaneLabs/hdrop/blob/development/prometheus/prometheus.yml) for the intervals and targets.
