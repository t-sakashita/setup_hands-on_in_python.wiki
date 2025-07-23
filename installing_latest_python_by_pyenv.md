# pyenvによる最新版Pythonのインストール

## 参考

Pythonの各メジャーバージョンに対するマイナーバージョンを確認：
https://www.python.org/downloads/


## 準備

pyenvが使うパッケージのインストール
```bash
sudo dnf install  gcc zlib-devel bzip2-devel readline-devel sqlite sqlite-devel openssl-devel tk-devel libffi-devel xz-devel
```


## 共通ディレクトリにpyenvをインストール

```bash
sudo mkdir /opt/kankyo
cd /opt/kankyo
sudo git clone https://github.com/pyenv/pyenv.git
cd pyenv
sudo git checkout v2.6.4
sudo src/configure
sudo make -C src
```
注意：
* masterブランチは開発中のコードかもしれないので、最新のtagにcheckoutする。上記ではv2.6.4を用いている。
* 上記のconfigureは成功しても、何も表示されない。


## Python3.12.4（最新版）のインストール

```bash
export PYENV_ROOT=/opt/kankyo/pyenv
```

```bash
cd /opt/kankyo/pyenv/bin
sudo -E ./pyenv install 3.12.11
sudo -E ./pyenv global 3.12.11
```


## Pythonパッケージのインストール

pip自体のアップデート
```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install --upgrade pip
```

2025年6月20日の変更点：
```bash
sudo /root/.pyenv/versions/3.12.11/bin/pip3.12 install --upgrade pip
```

```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit[visualization]
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit-ibm-runtime
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit_aer
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit-nature
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install graphviz
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install --prefer-binary pyscf
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install python-sat
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install networkx
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install qiskit_addon_sqd
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install ffsim
```
パッケージは、/opt/kankyo/pyenv配下にインストールされる。

機械学習のパッケージをインストール：
```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install scikit-learn
```

`--root-user-action=ignore`を付ければ、警告は出なくなる。
```
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager, possibly rendering your system unusable.It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv. Use the --root-user-action option if you know what you are doing and want to suppress this warning.
```


## python3.12.4をipykernelに登録

```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install ipykernel
```

python3.12.4をipykernelに登録する。（一度の実行で良い。全ユーザに適用される。）
```bash
sudo -E /opt/kankyo/pyenv/shims/python3.12 -m ipykernel install --name=python3.12.11 --display-name=python3.12.11
```
注：　ipykernelを呼び出したPythonインタプリタ/opt/kankyo/pyenv/shims/python3.12が登録されるようだ。


## Juptyerhubのカーネルについての設定

ユーザがファイルを開くたびにカーネルを選択する手間を省くために、jupyterのカーネルで、python3.12.11のみを有効としたい。

python3.11をjupyterのカーネルのリストから外す。
```bash
sudo /usr/local/bin/jupyter kernelspec remove python3.11
```

元々OSに入っていたpythonインタプリタpython3を、カーネルのリストから外す。
```bash
sudo /usr/local/bin/jupyter kernelspec remove python3
```

登録されているカーネルの一覧の表示：
```bash
sudo jupyter kernelspec list
```

指定したインタプリタを正しく指しているかを確認
```bash
cat /usr/local/share/jupyter/kernels/python3.12.11/kernel.json
```
表示
```
{
 "argv": [
 "/opt/kankyo/pyenv/versions/3.12.11/bin/python3.12",
 "-Xfrozen_modules=off",
 "-m",
 "ipykernel_launcher",
 "-f",
 "{connection_file}"
 ],
 "display_name": "python3.12.11",
 "language": "python",
 "metadata": {
 "debugger": true
 }
```

## ユーザにローカルな環境変数の設定

Jupyterhubの最初に表示される画面において、「その他」にある「ターミナル」上で、sshでログインした場合と同じターミナルが現れる。
このターミナルで、python3.12.11を使うには、以下のユーザローカルな環境変数の設定は要る。
```bash
export PYENV_ROOT=/opt/kankyo/pyenv
export PATH="$PYENV_ROOT/bin:$PATH"
export PATH="/opt/kankyo/pyenv/shims:${PATH}"
```


## 疑問

既に既存のバージョンのPythonでインストールした以下のパッケージを、最新のPythonでインストールする必要はあるか？
```bash
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install jupyter
sudo -E /opt/kankyo/pyenv/shims/pip3.12 install jupyterlab
```


## 2025.7.23

```bash
sudo -E python3.12 -m ipykernel install --name=python3.12 --display-name=python3.12
```

