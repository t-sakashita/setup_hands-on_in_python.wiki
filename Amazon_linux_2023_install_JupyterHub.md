# Amazon Linux 2023にJupyterHubをインストール

## 準備

```bash
sudo dnf update
```
updateでされることはなかった。

```bash
sudo dnf install emacs
```

## Pythonをインストール

```bash
sudo dnf install python3-pip
```

```bash
sudo python3 -m pip install jupyterhub jupyterlab notebook sudospawner
```
