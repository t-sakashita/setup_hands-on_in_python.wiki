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

2025.7.23
```bash
sudo dnf install python3.12-3.12.11-2.amzn2023.0.1.x86_64
```


## Pythonをインストール

```bash
sudo dnf install python3.11-pip
```
注意：`python3-pip`ではなく、`python3.11-pip`を用いる。

2025.7.23
```bash
sudo dnf install python3.12-pip
```


```bash
sudo pip3.11 install jupyterhub jupyterlab notebook sudospawner
```

```bash
sudo dnf install nodejs
```


### configurable-http-proxyのインストール

```bash
sudo dnf install git
```

configurable-http-proxyのインストール
```sh
mkdir work
cd work
git clone https://github.com/creationix/nvm.git
source nvm.sh
nvm install 14.19.3
nvm use v14.19.3
sudo npm install -g configurable-http-proxy
```

参考：https://github.com/jupyterhub/configurable-http-proxy

https://qiita.com/yksantaro/items/8f683bc9a8f4bef1d051


## jupyter_adminアカウントの作成

```bash
sudo useradd jupyter_admin
```

```bash
sudo passwd jupyter_admin
```

```bash
sudo mkdir /home/jupyter_admin/notebooks
sudo chown jupyter_admin:jupyter_admin /home/jupyter_admin/notebooks
```


## 設定ファイルの用意

```bash
sudo mkdir /opt/jupyterhub
```

/opt/jupyterhub/jupyterhub_config.pyの内容
```python
# Configuration file for jupyterhub.

c = get_config()  #noqa

# SSLは使わない
#c.JupyterHub.confirm_no_ssl = True
c.JupyterHub.base_url = '/'

c.JupyterHub.hub_ip = '0.0.0.0'
c.JupyterHub.ssl_cert = '/opt/ssl/certificate.crt'
c.JupyterHub.ssl_key = '/opt/ssl/private.key'
c.JupyterHub.port = 443

c.ConfigurableHTTPProxy.command = ['configurable-http-proxy', '--redirect-port', '80']

c.Authenticator.allow_all = True

# 管理ユーザーの指定
c.Authenticator.admin_users = {'jupyter_admin'}

user_path = '/home/{username}/notebooks'
c.Spawner.notebook_dir = user_path
c.Spawner.default_url = 'lab'

# JupyterHubの管理画面でユーザー作成時にLinuxユーザーも作成する
c.LocalAuthenticator.create_system_users=True
# ユーザー作成時に実行するスクリプトを指定
c.LocalAuthenticator.add_user_cmd = ['/opt/jupyterhub/add_user.sh']

# Spawnerを指定
c.JupyterHub.spawner_class='sudospawner.SudoSpawner'
c.SudoSpawner.sudospawner_path = '/usr/local/bin/sudospawner'

# 自動終了設定
c.NotebookApp.shutdown_no_activity_timeout = 30 * 24 * 60 * 60
c.MappingKernelManager.cull_idle_timeout = 3 * 24 * 60 * 60

c.Spawner.args = ["--KernelSpecManager.ensure_native_kernel=False"]
c.MultiKernelManager.default_kernel_name = 'python3.12.4'
c.KernelSpecManager.whitelist = {'python3.12.4'}
c.LabServerApp.notebook_starts_kernel = False
```

注：Jupyterhub3.5.0では、以下の行がないと、Jupyterhubにログインできない。
```python
c.Authenticator.allow_all = True
```

注：以下は、http:をhttps:に転送する。
```python
c.ConfigurableHTTPProxy.command = ['configurable-http-proxy', '--redirect-port', '80']
```


/opt/jupyterhub/add_user.pyの内容：
```bash
#!/bin/bash

USERNAME="${1}"
PASSWORD="password"
# ユーザー追加、パスワード固定
useradd -s /bin/bash -m ${USERNAME} && echo -e "${PASSWORD}\n${PASSWORD}" | passwd ${USERNAME}
# jupyterグループに追加
gpasswd -a ${USERNAME} jupyter

mkdir /home/${USERNAME}/notebooks
sudo chown -R ${USERNAME}:${USERNAME} /home/${USERNAME}
```


## サーバ証明書


ZeroSSLのアカウントを作って、ログインする。
https://zerossl.com/


```bash
sudo dnf install httpd
sudo systemctl start httpd
```

ブラウザで、http://xx.xx.xxx.xx を開けるかを確認する。
（ポート80の開放が必要。AWSのセキュリティグループで設定できる）
テスページ"It works!"が表示されれば成功。


### ZeroSSLの画面への入力

「ドメイン」にパブリックIPv4アドレスを入力する。

File Uploadを選択する。
HTTPとHTTPSのうち、HTTPを選択

ZeroSSLの"Verify Domain"の項目では、"HTTP File Upload"をチェックして選ぶ。（デフォルトのチェックはDNS (CNAME)から変更する。）
ファイルをサーバに置く。
```sh
sudo mkdir /var/www/html/.well-known
sudo mkdir /var/www/html/.well-known/pki-validation
sudo cp yyyyyyyy.txt  /var/www/html/.well-known/pki-validation
```

Webブラウザから、http://xx.xx.xx.xx/.well-known/pki-validation/yyyyyyyy.txt にアクセスできるかを確かめる。
ZeroSSLのサイトで、"verify Domain"をクリックする。

使い終わったので、httpsを停止する。
```sh
sudo systemctl stop httpd
```

"Download Certificate"をクリックすると、zipファイルがダウンロードされる。
このzipファイルを解凍する。

サーバ証明書のファイルをコピー
```sh
sudo mkdir /opt/ssl
sudo cp certificate.crt /opt/ssl/
sudo cp private.key /opt/ssl/
```

"Check Installation"をクリックする。（この操作はしなくても良い。）


## 実行テスト：コマンドラインからJupyterhubを立ち上げる

```bash
sudo jupyterhub --ip 0.0.0.0 -f /opt/jupyterhub/jupyterhub_config.py
```

## Jupterhubのカスタマイズ

### Jupyterhubの日本語化

```bash
sudo pip3.11 install jupyterlab-language-pack-ja-JP
```

jupyterHubを起動し、SettingsメニューのSettings Editorを選択して、Languageを選択し、"locale"の項目に"ja_JP"と入力する。
reloadをするかダイアログボックスが現れるので、reloadする。


### Jupyterhub起動時のnewsのポップを出さない。

jupyterHubを起動し、SettingsメニューのSettings Editorを選択して、notificationを選択する。
「通知オフにする」にチェックを入れる。


### 上記のカスタマイズを全ユーザに適用

注：上記のGUIでの操作の代わりに、以下ではコマンドで設定する。

```bash
sudo mkdir /usr/local/share/jupyter/lab/settings
```

```bash
sudo emacs /usr/local/share/jupyter/lab/settings/overrides.json
```

/usr/local/share/jupyter/lab/settings/overrides.jsonの内容
```json
{
    "@jupyterlab/translation-extension:plugin" : {
        "locale": "ja_JP",
        "stringsPrefix": "!!",
        "displayStringsPrefix": false
    },

    "@jupyterlab/apputils-extension:notification" : {
        "checkForUpdates": false,
        "doNotDisturbMode": true,
        "fetchNews": "false"
    }
}
```

参考：https://jupyterlab.readthedocs.io/en/stable/user/directories.html


### Jupyterhubで、右クリックでフォルダを圧縮ファイルにしてダウンロード

```bash
sudo pip3.11 install jupyter-archive
```
設定は特に不要。（つまり、Settingsメニューでの設定やjsonファイルの書き換え等は不要。）

Jupyterhub（Webブラウザー上）の左側にあるファイルエクスプローラーにおいて、右クリックメニューから以下のメニューが現れることを確認：
* 「現在のフォルダーをアーカイブとしてダウンロード」
* 「アーカイブとしてダウンロード」

参考：https://github.com/jupyterlab-contrib/jupyter-archive?tab=readme-ov-file


## creater_user.pyに必要なコマンドのインストール

```bash
sudo dnf install expect
```

Amazon Linux 2023では、mkpasswdではなく、mkpasswd-expectという名前：
```sh
mkpasswd-expect -s 0
```


## 自動立ち上げ

```bash
sudo emacs /lib/systemd/system/jupyterhub.service
```

/lib/systemd/system/jupyterhub.serviceの内容
```
[Unit]
Description=Jupyterhub
After=syslog.target network.target

[Service]
User=root
Environment="PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/usr/bin/sudo:/usr/bin:/root/.nvm/versions/node/v14.21.1/bin"
ExecStart=/usr/local/bin/jupyterhub --ip 0.0.0.0 --port 443 -f /opt/jupyterhub/jupyterhub_config.py
WorkingDirectory=/opt/jupyterhub

[Install]
WantedBy=multi-user.target
```

jupyterhubを登録
```bash
sudo systemctl enable jupyterhub.service
sudo systemctl start jupyterhub.service
```


## httpからhttpsへの転送

AWSのロードバランサを用いて、80を443に転送する。
参考：https://note.com/nayutatech/n/nac7604a2b49c

configurable-http-proxyにより転送できるので、不要？


### ログローテーションの設定

```bash
sudo mkdir -p /var/log/jupyterhub
```

```bash
sudo emacs /etc/logrotate.d/jupyterhub
```

/etc/logrotate.d/jupyterhubの内容
```
/var/log/jupyterhub/jupyterhub.log {
  rotate 12
  monthly
  compress
  missingok
  notifempty
}
```



## 参考

最新
python3.12-3.12.11-2.amzn2023.0.1.x86_64 : Version 3.12 of the Python interpreter

python3.11-3.11.13-1.amzn2023.0.1.x86_64 : Version 3.11 of the Python interpreter


上記のような、最新のバージョンを探す。
```bash
sudo dnf --showduplicates search python3.11
```


# python3.12 2025.7.23


```bash
sudo pip3.12 install --upgrade pip
```

以下のパッケージは古いため、エラーとなった。
```bash
sudo pip3.12 install configurable-http-proxy
```
エラー
```
  File "/usr/local/lib/python3.12/site-packages/configurable_http_proxy/cli.py", line 185, in main
    raise NotImplementedError("--ssl-* is not supported yet")
```

参考：https://qiita.com/ffggss/items/94f1c4c5d311db2ec71a


```bash
nvm install stable --latest-npm
nvm alias default stable
```

以下のように表示された。
```
default -> stable (-> v24.4.1)
```

bash
```
nvm use stable
```

結果
```
Now using node v24.4.1 (npm v11.4.2)
```

```
sudo npm install -g configurable-http-proxy
```


## ライブラリのバージョン


pydantic_coreを最新版にアップデートすると、Jupyterhubの起動がエラーとなった。
そこで、以下を用いてダウングレードした。
```
sudo pip3.12 install -U pydantic_core==2.33.2
```

