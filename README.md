DL-Basic
========

本リポジトリは、ディープラーニングの基本モデルを Jupyter Notebook で学習・実装するためのサンプル集です。
練習のために実装
## 内容

- **`LSTM.ipynb`**  
  - LSTM (Long Short-Term Memory) による系列データ（時系列・文章など）のモデリング例
  - 基本的なネットワーク構成、学習手順、推論方法を解説

- **`ResNet.ipynb`**  
  - ResNet (Residual Network) を用いた画像分類モデルの実装例
  - 残差ブロックの考え方や、深いネットワークでの学習安定化について紹介

## 必要環境

- **Python**: 3.10 以降推奨  
- **主要ライブラリ（例）**:
  - numpy
  - pandas
  - matplotlib
  - torch / torchvision または tensorflow / keras（Notebook の実装に応じて）
  - jupyter / jupyterlab

※ まだ正式な`requirements.txt`は用意していません。環境構築が必要な場合は、使用している Notebook 内の`import`文を参考にライブラリをインストールしてください。

## 使い方

1. 仮想環境の作成・有効化（任意）
2. 必要ライブラリのインストール
3. 本ディレクトリで Jupyter を起動  
   ```bash
   cd DL-Basic
   jupyter lab
   ```
4. `LSTM.ipynb` または `ResNet.ipynb` を開き、上から順にセルを実行

## ライセンス

特に明示がない限り、個人学習用途での利用を想定しています。外部公開や再配布を行う場合は、著者の意図や利用規約に反しない範囲でご利用ください。

