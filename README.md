# HCCI SEM の画素分類と逐次取得

配布の 1024 × 1024 の登録済み中央クロップで共晶炭化物を分類し、面積の割合と取得の判断を試料単位の外部検証で評価する。設定は Git の最初のコミットに固定した。実行時に作業ツリーの設定を凍結コミットとバイト単位で照合する。[config_frozen.json](config_frozen.json)

## データと帰属

- HCCI SEM v1、Zenodo 21931379、2026 年。著者は Björn-Ivo Bachmann、Marie Stiefel、Martin Müller、Frank Thomas Mücklich。データキュレーターは Darius Weidner。配布 starter が選定した 48 像と 12 領域を使い、登録済み中央クロップ上で共晶炭化物を二値化した第 1 段の処理済みデータを読み取る。データのライセンスは CC BY 4.0。 [Zenodo](https://doi.org/10.5281/zenodo.21931379) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- MicHack3 challenge contributors の **Know when to stop: reliable SEM measurement challenge starter** を使用。コミットは `9521d94c5ecef9b7bf823643dae11a317b577593`。データの読み込み、Replay、閾値、品質の門、費用一致の無作為対照に starter の実装を再利用した。スターターのライセンスは MIT。 [配布リポジトリ](https://github.com/DL4EM/michack3-reliable-sem/tree/9521d94c5ecef9b7bf823643dae11a317b577593) · [LICENSE](LICENSE)

## 実行

リポジトリのルートから実行する。再現時の Python とライブラリ版は `results/run_metadata.json` で確認できる。

```sh
python -m pip install -e '.[test]'
DATA=/home/kichi/codexq/out/x267_rsem_01_repro.files/data/processed
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 python -m rf_sem.evaluate --data "$DATA" --output ../results --jobs 4
OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 SEM_TEST_DATA="$DATA" python -m pytest -q
```

`SEM_TEST_DATA` を指定すると、実データでも外した試料の参照をメモリ上で乱数に置き換え、全 3 折を再学習・再実行する。各組の盲検 CSV をバイト単位、二値マスクを画素単位で照合する。大きな計算を伴うため、日常の試験では環境変数の指定を省略できる。

## 実験と出力

- 一つの RF を低 BSE・高 BSE・高 SE で共有する。像ごとに 1・99 パーセンタイルで正規化し、4 尺度のフィルタと像の種類の特徴で画素を分類する。訓練は像ごとに 4,096 画素を一様に抜き取り、推論は全画素で行う。
- 試料を外すたび、学習側の 2 試料を交互に外して受け入れ線を決める。許容誤差は 5 ポイント。低像には木ごとの面積率の標準偏差を使い、取り足し後は各高像の木の標準偏差と高像間の面積率差の最大値を使う。学習側の検証で誤った受け入れが一件もない範囲で、最も広く受け入れられる線を選ぶ。
- 逐次方策は領域 ID 順に低 BSE を取得し、その場で受け入れるか、残り枠があれば高 BSE と高 SE を取得する。高 2 像の画素確率を平均して二値化し、更新した信頼の印で受け入れか保留を決める。一つの領域の判断が済んでから次に進む。
- 配布の品質の門は低像を全領域で先に取得し、高 BSE を優先順に割り当てる。RF の無作為対照は逐次方策の実際の高 2 像支出に、配布の無作為対照は配布の門の高 BSE 支出に一致させる。無作為対照は比較用に全体から追加取得対象を選ぶ。高 2 像の取得と高 BSE だけの取得は同じ枠割合でも費用が異なる。
- `blind_decisions.csv` は評価用参照を開く前に書き出す。方策、領域、面積率、マスクのハッシュ、判断、取得順、費用を記録する。`cost_proxy_prefix_roi_order` は領域順の帳簿上の累計で、配布のバッチ方式では時系列と異なる。`roi_scores.csv` は参照との比較を追記した表。
- `per_seed_metrics.csv` は折・種ごとの結果、`metric_summary.csv` は全方策の要約。無作為対照は種 0–19 の中央値と最小・最大を記録する。試料平均は試料を等重みにする。受け入れ件数が 0 の条件付き指標と学習平均の IoU は空欄。
- 費用は `dwell (µs) × 登録クロップの画素数` を取得ごとに足す。実際の撮像時間や線量とは別の代理指標。低 BSE の 0.3/0.5 µs、高像の 10 µs をメタデータから使う。 [配布の評価仕様](https://github.com/DL4EM/michack3-reliable-sem/blob/9521d94c5ecef9b7bf823643dae11a317b577593/docs/evaluation.md)
