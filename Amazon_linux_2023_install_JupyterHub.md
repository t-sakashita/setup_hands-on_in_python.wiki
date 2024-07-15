# Amazon Linux 2023にJupyterHubをインストール

## 準備

```bash
sudo dnf update
```
updateでされることはなかった。

```bash
sudo dnf install emacs
```

システムのPythonのバージョンアップ
```bash
sudo dnf install -y python3.11-3.11.6-1.amzn2023.0.3.x86_64
```
https://techblog.ap-com.co.jp/entry/2024/04/26/083000


## Pythonをインストール

```bash
sudo dnf install python3-pip
```

```bash
sudo python3 -m pip install jupyterhub jupyterlab notebook sudospawner
```

```bash
sudo dnf install python3.11-pip
```
