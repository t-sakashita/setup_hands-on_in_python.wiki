# AWSにJupyterHubをインストール

## Ubuntu編

```sh
sudo apt update
sudo apt upgrade
```

```sh
sudo apt install python3-pip
sudo apt install python3-venv
```

Pythonの仮想環境
```sh
python3 -m venv .venv
soruce .venv/bin/activate
```

qiskitをインストール
```sh
pip install qiskit
pip install qiskit[visualization]
pip install qiskit-ibm-runtime
pip install jupyter
```

X Window環境をインストール（念のため）
```sh
sudo apt install x11-apps
xeyes
```

EmacsのCUI版をインストール
```sh
snap install emacs --classic
```

Jupyterlabの日本語化
```sh
pip install jupyterlab-language-pack-ja-JP
```

```sh
pip install configurable-http-proxy
```

## Amazon Linux編
