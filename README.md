# AIで動かすPython ― 社会経済問題の分析

『AIで動かすPython ― 社会経済問題の分析――Google Colab で、日本経済・女性・国際関係・国会のデータを読み解く』（秋元健治 著、歴史データ研究社、2027年）のサポートページです。

本の各章の答え合わせ用のノートブックと、分析に使うデータを置いています。

- サポートページ（見やすい一覧）：https://rekishi-data.github.io/ai-python-social-economy/

## 使い方

1. 下の表で、読んでいる章のノートブックのリンクをクリックすると、Google Colab で開きます。
2. メニューの「ランタイム」から「すべてのセルを実行」を選びます。
3. データは、このリポジトリから自動で読み込まれます。自分でダウンロードしたり、アップロードしたりする必要はありません。

書きかえて使うときは、メニューの「ファイル」から「ドライブにコピーを保存」を選んでください。

## ノートブック

| 章 | 内容 | Colab で開く |
|---|---|---|
| 第1章 | Colabで社会のデータを開く（1-1、1-2、1-3、1-4、1-5、1-6節） | [ch01_colab_data.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch01_colab_data.ipynb) |
| 第2章 | 都道府県のちがいを数字で見る（2-1、2-2、2-3、2-4節） | [ch02_prefectures.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch02_prefectures.ipynb) |
| 第3章 | 38か国と比べる（3-1、3-2、3-3、3-4節） | [ch03_oecd.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch03_oecd.ipynb) |
| 第4章 | 時系列を読む（4-1、4-2、4-3、4-4節） | [ch04_timeseries.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch04_timeseries.ipynb) |
| 第5章 | データを整える（5-1、5-2、5-3、5-4節） | [ch05_tidy_data.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch05_tidy_data.ipynb) |
| 第6章 | 2つの関係を見る（6-1、6-2、6-3、6-4節） | [ch06_relation.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch06_relation.ipynb) |
| 第7章 | 回帰で説明する（7-1、7-2、7-3、7-4節） | [ch07_regression.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch07_regression.ipynb) |
| 第8章 | 選挙と国会をデータで見る（8-1、8-2、8-3、8-4節） | [ch08_elections_diet.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch08_elections_diet.ipynb) |
| 第9章 | 地図で見る（9-1、9-2、9-3、9-4節） | [ch09_maps.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch09_maps.ipynb) |
| 第10章 | グループに分ける（10-1、10-2、10-3、10-4節） | [ch10_clustering.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch10_clustering.ipynb) |
| 第11章 | ことばを数える（11-1、11-2、11-3、11-4節） | [ch11_text.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch11_text.ipynb) |
| 第12章 | できごとの前後を比べる（12-1、12-2、12-3、12-4節） | [ch12_events.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch12_events.ipynb) |
| 第13章 | 総合演習①　空き家の多い県を調べる（13-1、13-2、13-3、13-4、13-5節） | [ch13_capstone_vacancy.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch13_capstone_vacancy.ipynb) |
| 第14章 | 総合演習②　投票率の高い県と低い県（14-1、14-2、14-3、14-4、14-5節） | [ch14_capstone_turnout.ipynb](https://colab.research.google.com/github/rekishi-data/ai-python-social-economy/blob/main/notebooks/ch14_capstone_turnout.ipynb) |

ノートブックは、本に出てくるコードを、節の順に並べたものです。Google ドライブを使う手順など、Colab の画面で操作が必要なところは、説明だけにしています。

## データ

| フォルダ | 中身 |
|---|---|
| data/economy/ | 日本経済（47都道府県） |
| data/gender/ | 女性の社会環境（OECD 38か国など） |
| data/japan_china/ | 日中関係 |
| data/diet/ | 国会と選挙 |
| data/map/ | 地図 |

ファイルごとの中身と列は [data/README.md](data/README.md) を見てください。文字コードはすべて UTF-8 です。

## ライセンス

- プログラム（ノートブックのコード）は MIT ライセンスです（[LICENSE](LICENSE)）。
- データは、もとのデータの利用条件に従います。著者が加工したデータは CC BY 4.0 で公開します。出典と利用条件は [DATA_LICENSE.md](DATA_LICENSE.md) にまとめています。

## お問い合わせ

まちがいを見つけたときや、ノートブックが動かないときは、[Issues](https://github.com/rekishi-data/ai-python-social-economy/issues) に書いてください。
