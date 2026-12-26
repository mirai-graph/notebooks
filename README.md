# Mirai Graph みらいグラフ — Notebooks

YouTube チャンネル「Mirai Graph」（@MiraiGraph・日本語版と英語版）の、各話の後半（実践編）のコードです。
リンクを押すと Google Colab が開き、インストールなしで動かせます。

Code from the second half (practice part) of each episode on the YouTube channel "Mirai Graph" (@MiraiGraph, in English and Japanese).
Click a link to open it in Google Colab and run it with no install.

| 話 / Episode | 日本語 | English |
| :-- | :-- | :-- |
| 第1話 時系列予測ってなに？ / Ep. 1 What Is Time Series Forecasting? | [Colab で開く](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep01_ja.ipynb) | [Open in Colab](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep01_en.ipynb) |
| 第2話 いちばんカンタンな予測 / Ep. 2 The Simplest Forecast | [Colab で開く](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep02_ja.ipynb) | [Open in Colab](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep02_en.ipynb) |
| 第3話 予測に点数をつける / Ep. 3 Scoring a Forecast | [Colab で開く](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep03_ja.ipynb) | [Open in Colab](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep03_en.ipynb) |
| 第4話 株価はなぜ当てにくい？（ランダムウォーク） / Ep. 4 Random Walk | [Colab で開く](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep04_ja.ipynb) | [Open in Colab](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep04_en.ipynb) |
| 第5話 平均とばらつき（平均・標準偏差） / Ep. 5 Mean and Spread | [Colab で開く](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep05_ja.ipynb) | [Open in Colab](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep05_en.ipynb) |
| 第6話 「ふらふらしない」データ（定常性・差分） / Ep. 6 Stationarity and Differencing | [Colab で開く](https://colab.research.google.com/github/mirai-graph/notebooks/blob/main/ep06_ja.ipynb) | （英語版は準備中 / coming later） |

## 動かし方 / How to run

- 上のセルから順番に ▶ を押します。最初に「このノートブックは Google が作成したものではありません」と出たら「このまま実行」を押してください
- Press ▶ on each cell from the top. If you see "This notebook was not authored by Google", click "Run anyway"
- 自分で書き換えて試すときは「ファイル → ドライブにコピーを保存」/ To keep your changes, use "File → Save a copy in Drive"

## 出典とライセンス / Credits and license

- コード: 本『Time Series Forecasting in Python』（Marco Peixeiro, Manning）の著者のリポジトリ [marcopeix/TimeSeriesForecastingInPython](https://github.com/marcopeix/TimeSeriesForecastingInPython) のコードを元に、みらいグラフが改変しました（2026）
- Code: adapted by Mirai Graph (2026) from [marcopeix/TimeSeriesForecastingInPython](https://github.com/marcopeix/TimeSeriesForecastingInPython) by Marco Peixeiro, author of *Time Series Forecasting in Python* (Manning)
- 第5話のコードは本のコードを使わず、みらいグラフが独自に書きました（データだけ上のリポジトリから読み込み） / The Ep. 5 code is Mirai Graph's own; only the data is loaded from the repository above
- ライセンス / License: このリポジトリの中身（コードと説明文）はすべて Apache License 2.0 です / Everything in this repository (code and text) is under the Apache License 2.0（[LICENSE](LICENSE)）
- Original code by Marco Peixeiro / Modifications © 2026 Mirai Graph
- データはノートブックの中で、上のリポジトリから読み込みます。出典は各ノートブックの最後のセルに書いています / The data is loaded from the repository above inside each notebook; see the last cell of each notebook for data credits
- 動画とこのリポジトリは、本の転載ではなく独自に作成した解説です / The videos and this repository are our own explanations, not copies of the book
