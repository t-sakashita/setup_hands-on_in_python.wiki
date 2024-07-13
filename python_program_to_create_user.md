# ユーザアカウント作成を行うPythonプログラム

https://genzouw.com/entry/2021/07/04/083700/2695/

ついでに行う操作
* notebooksディレクトリを作成し、その所有権をそのユーザとする。 

## 準備

`mkpasswd`コマンドのインストール
```sh
sudo yum install expect
```

## 一つのユーザアカウントを作成

コマンドラインでユーザ名を指定する。

create_user.py
```python
import subprocess


def make_password():
    proc = subprocess.run(["mkpasswd -s 0"], capture_output=True, shell=True, check=True)#, text=True)
    ##print("Out=", proc.stdout.decode())
    ##print("Error=", proc.stderr)
    ##print("args=", proc.args)

    return proc.stdout.decode('unicode_escape').strip('\n')


def add_user(username : str):
    command_str = f'sudo useradd -s /bin/bash -m {username}'
    #print("command_str=", command_str)
    proc = subprocess.run([command_str], capture_output=True, shell=True, check=True)#, text=True)                                            
    #print("Out=", proc.stdout.decode())
    #print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def set_password(username : str, password : str):
    #print("password=", password)
    input_text = f'{password}\n{password}'.encode('ascii', 'replace')
    #print("input_text=", input_text)
    command_str = f'sudo passwd {username}'
    proc = subprocess.run([command_str], capture_output=True, shell=True, check=True, input = input_text)
    #print("Out=", proc.stdout.decode())
    #print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def create_user(username : str):
    password = make_password()
    add_user(username)
    set_password(username, password)

    return password


def get_day_time():
    import datetime
    dt_now = datetime.datetime.now()
    return dt_now


def create_user_with_recording_in_file(username : str):
    password = create_user(username)
    day_time = get_day_time()
    str_line = f"{username}  {password}  {day_time}"
    print(str_line)
    f.write(str_line + '\n')


if __name__ == '__main__':
    import sys

    with open("account_list.txt", mode='a') as f:
        username = sys.argv[1]
        create_user_with_recording_in_file(username)
```


## 複数のアカウントを作成

create_users.py
```python
import subprocess


def make_password():
    proc = subprocess.run(["mkpasswd -s 0"], capture_output=True, shell=True, check=True)#, text=True)
    ##print("Out=", proc.stdout.decode())
    ##print("Error=", proc.stderr)
    ##print("args=", proc.args)

    return proc.stdout.decode('unicode_escape').strip('\n')


def add_user(username : str):
    command_str = f'sudo useradd -s /bin/bash -m {username}'
    #print("command_str=", command_str)
    proc = subprocess.run([command_str], capture_output=True, shell=True, check=True)#, text=True)                                            
    #print("Out=", proc.stdout.decode())
    #print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def set_password(username : str, password : str):
    #print("password=", password)
    input_text = f'{password}\n{password}'.encode('ascii', 'replace')
    #print("input_text=", input_text)
    command_str = f'sudo passwd {username}'
    proc = subprocess.run([command_str], capture_output=True, shell=True, check=True, input = input_text)
    #print("Out=", proc.stdout.decode())
    #print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def create_user(username : str):
    password = make_password()
    add_user(username)
    set_password(username, password)

    return password


def get_day_time():
    import datetime
    dt_now = datetime.datetime.now()
    return dt_now


def create_user_with_recording_in_file(username : str):
    password = create_user(username)
    day_time = get_day_time()
    str_line = f"{username}  {password}  {day_time}"
    print(str_line)
    f.write(str_line + '\n')


if __name__ == '__main__':
    with open("account_list.txt", mode='a') as f:
        for i in range(1, 10+1):
            username = 'u' + str(i)
            create_user_with_recording_in_file(username)
```
