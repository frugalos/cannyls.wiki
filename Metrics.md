CannyLSは、内部状態をモニタリングするための様々なメトリクスを[Prometheus]に対応した形で公開している。

例えば[Grafana]で[cannyls-dashboard.json]をインポートすることで、以下のようなダッシュボードが利用可能となる。

![summary](https://media.github.o-in.dwango.co.jp/user/50/files/fd2c3d48-c1c2-11e8-97b9-4ec598875a18)

![Journal Region](https://media.github.o-in.dwango.co.jp/user/50/files/2cafbe82-c1c3-11e8-801b-114c0ab5ff70)

収集されているメトリクスの一覧に関しては[metricsモジュール]以下のドキュメントが詳しい。

[Prometheus]: https://prometheus.io/
[Grafana]: https://grafana.com/
[metricsモジュール]: https://docs.rs/cannyls/0.9/cannyls/metrics/index.html
[cannyls-dashboard.json]: ../blob/master/grafana/cannyls-dashboard.json
