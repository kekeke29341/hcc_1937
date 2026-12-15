# HCC1937 の遺伝子ネットワーク

2015 年の実験スクリプトです。細胞株 HCC1937 と混合サンプルの遺伝子ネットワークについて、次数、エントロピー、中心性、可視化を計算します。発現データ本体は同梱していません。保守していません。

## 構成（`src/`）

- `hcc_luc_mix_*_network.py` ネットワーク構築
- `graph.py` `degree.py` `entropy.py` `immune_entropy.py` `raw_entropy.py` 指標
- `calc.py` Gompertz と次数中心性の分布
- `compare_rank.py` `statistic_test.py` `regression.py` `optimize.py` 比較と検定
- `draw.py` `visualize_network.py` 図

NetworkX、NumPy、SciPy、Matplotlib を使います。Python 2 の `print` 文が残っています。
