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

```sh
pip install qiskit
pip install qiskit[visualization]
pip install qiskit-ibm-runtime
pip install jupyter
```

```sh
sudo apt install x11-apps
xeyes
```


## Amazon Linux編
