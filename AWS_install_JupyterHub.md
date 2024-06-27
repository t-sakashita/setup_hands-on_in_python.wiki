# AWSにJupyterHubをインストール

## Ubuntu編

aptのアップデート
```sh
sudo apt update
sudo apt upgrade
```

Pythonのインストール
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

### Jupyterlabの日本語化
```sh
pip install jupyterlab-language-pack-ja-JP
```
jupyterlabを起動し、メニューの`Settings>Settings Editor>JSON Settings Editor`を開いて、Languageを以下に設定すると、メニューが日本語になった。
```json
    "locale": "ja_JP"
```

参考：https://qiita.com/gomi1994/items/b6cdca6e76e58c51b9a1

以下は不要
```sh
pip install configurable-http-proxy
```

```sh
pip install jupyterhub-sudospawner
```

https://zenn.dev/ymd65536/articles/b9962cbd86687f

### サーバ証明書の発行

URLではなく、IPアドレスをhttpsで認証させたい。
そのため、ZeroSSLを用いる。
https://asnokaze.hatenablog.com/entry/2021/01/18/232358

ZeroSSLのアカウントを作成する。
90 daysが無料なので、選択する。
HTTP file uploadを選択する。

verify用のテキスト.txtのアップロードのため、Webサーバを構築する。
Webサーバには、apache2やnginxなどがある。

apache2のインストール
```sh
apt install apache2
```

verify用のテキスト.txtをダウンロードして、Webサーバ上の指定された場所に置く。
```
sudo mkdir /var/www/html/.well-known
sudo mkdir /var/www/html/.well-known/pki-validation
sudo cp ~/086C09D8DF790E334DF443E0877AACCD.txt /var/www/html/.well-known/pki-validation/
```

元の設定ファイルのバックアップ
```sh
sudo cp /etc/apache2/sites-available/default-ssl.conf  /etc/apache2/sites-available/default-ssl.conf.backup 
```

apache2の起動
```sh
systemctl start apache2
```

（必要に応じて）apache2の再起動
```sh
systemctl restart apache2
```

Webブラウザ上で、以下が表示できるかを確認する。
http://xx.xxx.xxx.xx/.well-known/pki-validation/086C09D8DF790E334DF443E0877AACCD.txt

テキストファイルをZeroSSLのアカウントからverifyする。


証明書と秘密鍵の一式をダウンロードして解凍し、サーバへコピー
```sh
sudo mkdir /var/www/cert
sudo cp ~/13.239.176.61/ca_bundle.crt  /var/www/cert/
sudo cp ~/13.239.176.61/certificate.crt  /var/www/cert/
sudo cp ~/13.239.176.61/private.key  /var/www/cert/
```

（必要はないが、）apache2でもhttpsでアクセスできるかを試してみる。
```sh
sudo a2enmod ssl
```

/etc/apache2/sites-available/default-ssl.confを書き換える。
```
<VirtualHost *:443>
	ServerAdmin webmaster@localhost

	DocumentRoot /var/www/html

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf

	#   SSL Engine Switch:
	#   Enable/Disable SSL for this virtual host.
	SSLEngine on

fSSLCertificateFile /var/www/cert/certificate.crt
SSLCertificateKeyFile /var/www/cert/private.key
SSLCertificateChainFile /var/www/cert/ca_bundle.crt
```

以降は不要なので、apache2を停止する。
```sh
sudo  apachectl stop
```


## JupyterHubの設定ファイルの作成

jupyterhub_config.pyの内容
```python
# Configuration file for jupyterhub.

c = get_config()  #noqa

# SSLは使わない
#c.JupyterHub.confirm_no_ssl = True
c.JupyterHub.base_url = '/'

c.JupyterHub.ssl_cert = '/var/www/cert/certificate.crt'
c.JupyterHub.ssl_key = '/var/www/cert/private.key'

#c.JupyterHub.bind_url = 'http://0.0.0.0:8000'

#c.ConfigurableHTTPProxy.command = ['configurable-http-proxy', '–redirect-port', '8000', '–redirect-to', '443']

# 管理ユーザーの指定
c.Authenticator.admin_users = {'jupyter_admin'}
c.Authenticator.allowed_users = {'user00', 'user01'}
# ログイン => ログアウト実行後、再度ログイン時認証失敗する現象を回避
c.PAMAuthenticator.open_sessions = False

# ノートブックディレクトリの指定
c.Spawner.notebook_dir = '/opt/notebooks'
# JupyterLabがベースなので/labで固定
c.Spawner.default_url = '/lab'

# JupyterHubの管理画面でユーザー作成時にLinuxユーザーも作成する
c.LocalAuthenticator.create_system_users=True
# ユーザー作成時に実行するスクリプトを指定
c.LocalAuthenticator.add_user_cmd = ['/opt/jupyterhub/add_user.sh']

# Spawnerを指定
c.JupyterHub.spawner_class='sudospawner.SudoSpawner'
c.SudoSpawner.sudospawner_path = '/home/ubuntu/test/.venv/bin/sudospawner'
#c.Spawner.cmd = '/home/ubuntu/test/.venv/bin/sudospawner'
#c.Spawner.cmd = ['/home/ubuntu/test/.venv/bin/jupyterhub-singleuser']

# 自動終了設定
c.NotebookApp.shutdown_no_activity_timeout = 30 * 24 * 60 * 60
c.MappingKernelManager.cull_idle_timeout = 3 * 24 * 60 * 60
```

なお、以下は、httpからhttpsへの転送の指示であるが、機能しなかった。
```python
c.ConfigurableHTTPProxy.command = ['configurable-http-proxy', '–redirect-port', '8000', '–redirect-to', '443']
```


### sudoersの設定

アカウントの想定：
* sudospawnerを代表して実行するアカウント名: ubuntu
* 一般ユーザのアカウント名：user01

/etc/sudoers.d/sud
```
# comma-separated list of users that can spawn single-user servers
# this should include all of your Hub users
Runas_Alias JUPYTER_USERS = ubuntu, user01

# the command(s) the Hub can run on behalf of the above users without needing a password
# the exact path may differ, depending on how sudospawner was installed
Cmnd_Alias JUPYTER_CMD = /home/ubuntu/test/.venv/bin/sudospawner

# actually give the Hub user permission to run the above command on behalf
# of the above users without prompting for a password
ubuntu ALL=(JUPYTER_USERS) NOPASSWD:JUPYTER_CMD
```

ユーザuser01をグループsudoへ追加
```sh
sudo usermod -aG sudo user01
```


実行テスト
```sh
sudo -u ubuntu sudo -n -u $USER .venv/bin/sudospawner --help
```


### AWSのWebページからの設定

セキュリティグループを作成し、以下のインバウンドルールを設定
* IPバージョン：IPv4、タイプ：カスタムTCP、プロトコル：TCP、ポート番号8000、ソース：0.0.0.0/0
* IPバージョン：IPv4、タイプ：HTTP、プロトコル：TCP、ポート番号80、ソース：0.0.0.0/0
* IPバージョン：IPv4、タイプ：SSH、プロトコル：TCP、ポート番号22、ソース：0.0.0.0/0
* IPバージョン：IPv4、タイプ：HTTPS、プロトコル：TCP、ポート番号443、ソース：0.0.0.0/0
アウトバウンドルールも設定したが、意味ある？
セキュリティグループをインスタンスへ適用する。

ロードバランサーの設定
* リスナー： HTTP ポート8080番
* ルール：
  * デフォルトの優先度： ターゲットグループへ転送
* ターゲットグループ：　インスタンス１つ
  * ターゲット：　そのインスタンス、ポート番号8000
http（ポート番号8000）をターゲットグループ（UbuntuのEC2インスタンス、httpsのポート番号443）に転送するように設定した。
ターゲットグループのインスタンスは、ALBのヘルスチェックに合格してるかを確認する。
ヘルスチェックに不合格でも、正常に動作している。


### 実行テスト

起動コマンド
```sh
sudo .venv/bin/jupyterhub --ip='0.0.0.0' -f jupyterhub_config.py
```

Webブラウザからhttps://xx.xxx.xxx.xx:8000/にアクセスすると、JupyterHubが見れる。
http://xx.xxx.xxx.xx:8000/にアクセスすると、https://xx.xxx.xxx.xx:8000/に転送される。
ここで、xx.xxx.xxx.xxは、インスタンスのパブリックIPv4アドレスである。


add_user.shを作成


## Amazon Linux編

yumのアップデート
```sh
sudo yum -y update
```

```sh
sudo python3 -m pip install --upgrade pip 
```

```sh
sudo python3 -m pip install jupyterhub jupyterlab notebook sudospawner
```

python3のバージョンは古いかも。

```
sudo pip install urllib3==1.26.6
```

npmインストール用
```sh
sudo yum -y install gcc-c++
sudo yum -y install git
```

nodejsのインストール
```sh
curl -sL https://rpm.nodesource.com/setup_22.x | sudo -E bash -
sudo yum install nodejs -y
```

configurable-http-proxyのインストール
```sh
git clone https://github.com/creationix/nvm.git ~/.nvm
source ~/.nvm/nvm.sh
nvm install 14.19.3
nvm use v14.19.3
npm install -g configurable-http-proxy
```

yumでインストールしたパッケージの実行ファイルは/usr/local/binに格納される。これを、sudoで実行したjupyterhubから見えるようにする。
```sh
sudo visudo
```
Defaultsに/usr/local/binを追記する。
```
Defaults    secure_path = /sbin:/bin:/usr/sbin:/usr/bin:/usr/local/bin
```

### ユーザjupyter_adminの作成

```sh
sudo useradd jupyter_admin
sudo usermod -aG wheel jupyter_admin
sudo passwd jupyter_admin
Changing password for user jupyter_admin.
New password: 
BAD PASSWORD: The password is a palindrome
Retype new password: 
```

```sh
sudo mkdir /opt/notebooks/
sudo mkdir /opt/notebooks/jupyter_admin
sudo chown jupyter_admin. /opt/notebooks/jupyter_admin/
sudo chmod 750 /opt/notebooks/jupyter_admin
sudo mkdir /opt/notebooks/shared
sudo groupadd jupyter
sudo chown -R jupyter_admin:jupyter /opt/notebooks/
sudo mkdir /opt/jupyterhub
```

### 設定ファイルの作成

```sh
sudo yum install emacs
```

```sh
sudo emacs /opt/jupyterhub/jupyterhub_config.py
```

jupyterhub_config.pyの内容
```python
# Configuration file for jupyterhub.

c = get_config()  #noqa

# SSLは使わない
c.JupyterHub.confirm_no_ssl = True
c.JupyterHub.base_url = '/'

# 管理ユーザーの指定
c.Authenticator.admin_users = {'jupyter_admin'}
# ノートブックディレクトリの指定
c.Spawner.notebook_dir = '/opt/notebooks'
# JupyterLabがベースなので/labで固定
c.Spawner.default_url = '/lab'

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

#c.ConfigurableHTTPProxy.command = '/usr/local/bin/configurable-http-proxy'
```

```sh
sudo chmod 777 /opt/jupyterhub/add_user.sh
```

https://dev.classmethod.jp/articles/al2-jupyterhub/


### ユーザの作成

```sh
sudo emacs /opt/jupyterhub/add_user.sh
```
add_user.shの内容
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

### JupyterHubの自動起動

```sh
sudo emacs /lib/systemd/system/jupyterhub.service
```
jupyterhub.serviceの内容
```
[Unit]
Description=Jupyterhub

[Service]
User=root
Environment="PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin:/usr/bin/sudo:/usr/bin:/root/.nvm/versions/node/v14.21.1/bin"
ExecStart=/usr/local/bin/jupyterhub --url 0.0.0.0 -f /opt/jupyterhub/jupyterhub_config.py
WorkingDirectory=/opt/jupyterhub

[Install]
WantedBy=multi-user.target
```

```sh
sudo systemctl enable jupyterhub.service
sudo systemctl start jupyterhub.service
sudo systemctl status jupyterhub.service
```
statusの実行で、エラーが出ていないかを確認する。

サービスのログを見る。
```sh
journalctl -u jupyterhub.service
```

### サーバ証明書

```sh
sudo yum install httpd
```

```sh
sudo systemctl start httpd
```
Webブラウザからhttp://xxx.xxx.xxx/にアクセスして、httpのテストページが表示されるかを確かめる。

ファイルをサーバに置く。
```sh
sudo mkdir /var/www/html/.well-known
sudo mkdir /var/www/html/.well-known/pki-validation
sudo cp yyyyyyyy.txt  /var/www/html/.well-known/pki-validation
```

Webブラウザから、http://3.27.4.20/.well-known/pki-validation/yyyyyyyy.txtにアクセスできるかを確かめる。
ZeroSSLのサイトで、"verify Domain"をクリックkする。

証明書の置き場
```sh
sudo mkdir /opt/ssl
```

圧縮ファイルを解凍し、そのディレクトリの中身をコピー
```sh
sudo cp x.xx.x.xx/* /opt/ssl
```

https://qiita.com/miriwo/items/f08b63e40e31b0dcd73c
https://w.atwiki.jp/sanosoft/pages/107.html

### 実習で必要なPythonパッケージのインストール

qiskitをインストール
```sh
sudo pip install qiskit
sudo pip install qiskit[visualization]
sudo pip install qiskit-ibm-runtime
sudo pip install jupyter
```
ここで、sudoでインストールした。

Jupyterlabの日本語化
```sh
sudo pip install jupyterlab-language-pack-ja-JP
```


## 環境構築の自動化

AWS CLIのインストール
MacBookProにGUIでインストールした。
https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html

## 疑問

* HTTPはver.1が良いのか？
HTTPSではHTTPのver.2が使われるらしい。
* ディスクのスワップ領域は確保した方が良いか？
