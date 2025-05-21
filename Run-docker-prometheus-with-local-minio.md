```
global:
  scrape_interval: 15s
scrape_configs:
- job_name: minio-job-bucket
  bearer_token: eyJhb...
  metrics_path: /minio/v2/metrics/bucket
  scheme: http
  static_configs:
  - targets: ['host.containers.internal:9000']


docker stop prometheus
docker rm prometheus
docker run -itd \
    --name prometheus \
    -p 10091:9090 \
    -v ./prometheus.yml:/etc/prometheus/prometheus.yml \
    prom/prometheus &> /dev/null

docker stop grafana
docker rm grafana
docker run -itd \
    --name=grafana \
    -p 10030:3000 \
    grafana/grafana-enterprise:10.3.1-ubuntu &> /dev/null
```