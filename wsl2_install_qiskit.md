# WSL2でqiskitをインストール

## Ubuntuのaptのアップデート

```sh
sudo apt update
sudo apt upgrade
```
上記コマンドにより、（デフォルトでインストール済の）Python3も最新版にアップデートされる。

pipのインストール
```sh
sudo apt install python3-pip
```

pipを最新版にアップグレード
```sh
pip install --upgrade pip
```


## Python仮想環境の作成

```bash
sudo apt install python3-venv
```

```
mkdir test
cd test
```

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

検討事項：
* 毎回、Ubuntuを立ち上げる度に、cdとactivateを行うのは、受講者にとっては面倒。
* WSLのUbuntu環境は使い捨てにできるのだから、この作業を不要にしたい。と思ったが、venvを使わないと、デフォルトではエラーとなるので使う。
  * 方法
    * .bashrcに書き込む。
    * rootでインストールする。


## qiskitのインストール

```sh
pip install qiskit
pip install qiskit[visualization]
pip install qiskit-ibm-runtime
pip install qiskit_aer
pip install qiskit-nature
pip install graphviz
pip install pyscf
```

```sh
pip install jupyter
```

表示されるWebリンクをクリックすると、デフォルトのブラウザが立ち上がる。


## Notebookの実行

簡単なjupyter Notebookのファイルをいくつか作る。（うまくいかない場合の原因の切り分けのため。）
* PythonのCUIコマンドのみ
* matplotlibのみ
* qiskitの簡単な機能のみ


## 備考

WSL2は、（コマンドラインからではなく）、Windows StoreのGUIからインストールする方法を用いる方法を推奨した方が良さそう。
https://www.kkaneko.jp/tools/wsl/wsl2.html

このインストール方法であれば、Ubuntuのコマンドライン上から、X Windowアプリを実行できる。（アプリは別ウインドウで開く）
（Jupyter Notebookを用いるのが前提だから、この機能は不要かも。）

簡単なX Windowアプリのインストール・実行方法：
```sh
sudo apt install x11-apps
xeyes
```


## 既にWSL2を使っている方向けの注意

同じバージョンのUbuntuを複数インストールして使い分けることは可能。
https://qiita.com/souyakuchan/items/9f95043cf9c4eda2e1cc

WSL2でUbuntuを既に使用している方も、それまで用いていた環境を壊すことなく、今回の実習専用のUbuntu環境を構築できる。


## インストール自動実行スクリプトの作成

検討事項
* 仮想環境を使わずにrootにpipでインストールするには、sudoをつけて実行する。この方法による害はあるか？
* スクリプトはGithubの公開リポジトリのReleasesに置く。
* スクリプトに実行属性を加える必要がある？　そのためのchmodコマンドを実行するのは、受講者にとって敷居が高そう。
* teeコマンドで、エラー情報などを、画面表示するとともにファイルにも保存しておく。


事前に説明スライドを配布して、可能な方にはインストールをしてもらっておく。


## Visual Studio Codeのインストール

Microsoft Storeよりインストール

カーネルを使えるようにするには、jupyterのインストールが必要。
```bash
pip install jupyter
pip install ipykernel
```
（Visual Studio Codeの時の初回利用時にもインストールできる。）

Visual Studio Codeのインストールは、Windows側で行う。
Linux側で`code`コマンドを実行した時に自動的にサーバプログラムがインスールされる。
```sh
code .
```

Visual Studio Codeでは、Python extensionをインストールする。

カーネルは、.venv (Python 3.12.3)を選択する。


## WSL2のUbuntuからのフォルダの開き方

以下を実行して、カレントディレクトリをファイルエクスプローラで表示する。
```sh
explorer.exe .
```


## そのほかの検討事項

Jupyterにおいて、指定（意図）したPythonカーネルが使われているかを調べる。


## 参考サイト

WSL2のインストール
https://zenn.dev/ak_yoshimatsu/articles/69457d3f44fe55

qiskitのインストール
https://docs.quantum.ibm.com/start/install
