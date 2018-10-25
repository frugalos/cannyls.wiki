CannyLSは、内部状態をモニタリングするための様々なメトリクスを[Prometheus]に対応した形で公開している。

例えば[Grafana]で[cannyls-dashboard.json]をインポートすることで、以下のようなダッシュボードが利用可能となる。

![Summary Dashboard](https://user-images.githubusercontent.com/181413/47477638-35bff500-d861-11e8-92d6-2832cecfa70f.png)
![Journal Region DashBoard](https://user-images.githubusercontent.com/181413/47477640-3789b880-d861-11e8-9eed-1b33a6e7bd84.png)

収集されているメトリクスの一覧に関しては[metricsモジュール]以下のドキュメントが詳しい。

[Prometheus]: https://prometheus.io/
[Grafana]: https://grafana.com/
[metricsモジュール]: https://docs.rs/cannyls/0.9/cannyls/metrics/index.html
[cannyls-dashboard.json]: ../blob/master/grafana/cannyls-dashboard.json
