# pyenvによる最新版Pythonのインストール

## 準備

pyenvが使うパッケージのインストール
```bash
sudo yum install  gcc zlib-devel bzip2-devel readline-devel sqlite sqlite-devel openssl-devel tk-devel libffi-devel xz-devel
```

## 共通ディレクトリにpyenvをインストール

```bash
sudo mkdir /opt/kankyo
cd /opt/kankyo
sudo git clone https://github.com/pyenv/pyenv.git
sudo src/configure
sudo make -C src
```
注意：上記のconfigureは成功しても、何も表示されない。

```bash
export PYENV_ROOT=/opt/kankyo/pyenv
```

```bash
cd /opt/kankyo/pyenv/bin
sudo -E ./pyenv install 3.12.4
sudo -E ./pyenv global 3.12.4
```

pip自体のアップデート
```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install --upgrade pip
```

```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install --upgrade pip
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit[visualization]
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit-ibm-runtime
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit_aer
```
パッケージは、/opt/kankyo/pyenv配下にインストールされる。
