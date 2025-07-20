# ユーザアカウント作成を行うPythonプログラム

https://genzouw.com/entry/2021/07/04/083700/2695/

ついでに行う操作
* notebooksディレクトリを作成し、その所有権をそのユーザとする。 

## 準備

`mkpasswd-expect`コマンドのインストール
```sh
sudo dnf install expect
```

## 一つのユーザアカウントを作成

コマンドラインでユーザ名を指定する。

create_user.py
```python
import subprocess


def make_password():
    proc = subprocess.run(["mkpasswd-expect -s 0"], capture_output=True, shell=True, check=True)#, text=True)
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


def make_directory(username : str, dir_name : str):
    dir_name = f"/home/{username}/{dir_name}"
    proc = subprocess.run([f"sudo mkdir {dir_name}"], capture_output=True, shell=True, check=True)#, text=True)
    proc = subprocess.run([f"sudo chown {username}:{username} {dir_name}"], capture_output=True, shell=True, check=True)#, text=True)


def set_password(username : str, password : str):
    #print("password=", password)
    input_text = f'{password}\n{password}'.encode('ascii', 'replace')
    #print("input_text=", input_text)
    command_str = f'sudo passwd {username}'
    proc = subprocess.run([command_str], capture_output=True, shell=True, check=True, input = input_text)
    #print("Out=", proc.stdout.decode())
    #print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def register_ipykernel(username : str, password : str):
    input_text = f'{password}\n'.encode('ascii', 'replace')
    sub_command = "python -m ipykernel install --user --name=python3.12.4 --display-name=python3.12.4"
    command_str = f"""sudo -S -u {username} sh -c '{sub_command}' """
    proc = subprocess.run([command_str], capture_output=True, shell=True, input = input_text, check=True)
    if proc.stdout.decode():  print("Out=", proc.stdout.decode())
    if proc.stderr.decode():  print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def append_bashrc(username : str):
    bashrc_path = f"/home/{username}/.bashrc"
    proc = subprocess.run([f"""sudo sh -c "echo 'export PYENV_ROOT=/opt/kankyo/pyenv' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)
    proc = subprocess.run([f"""sudo sh -c "echo 'export PATH=\\$PYENV_ROOT/bin:\\$PATH' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)
    proc = subprocess.run([f"""sudo sh -c "echo 'export PYENV_VERSION=3.12.4' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)
    proc = subprocess.run([f"""sudo sh -c "echo 'export PATH=/opt/kankyo/pyenv/shims:\\${{PATH}}' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)


def create_user(username : str):
    password = make_password()
    add_user(username)
    make_directory(username, "notebooks")
    append_bashrc(username)
    set_password(username, password)
    ##register_ipykernel(username, password)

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

使い方：　引数はアカウント名
```python
python create_users.py sakashita
```


## 複数のアカウントを作成

create_users.py
```python
import subprocess


def make_password():
    proc = subprocess.run(["mkpasswd-expect -s 0"], capture_output=True, shell=True, check=True)#, text=True)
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


def make_directory(username : str, dir_name : str):
    dir_name = f"/home/{username}/{dir_name}"
    proc = subprocess.run([f"sudo mkdir {dir_name}"], capture_output=True, shell=True, check=True)#, text=True)
    proc = subprocess.run([f"sudo chown {username}:{username} {dir_name}"], capture_output=True, shell=True, check=True)#, text=True)


def set_password(username : str, password : str):
    #print("password=", password)
    input_text = f'{password}\n{password}'.encode('ascii', 'replace')
    #print("input_text=", input_text)
    command_str = f'sudo passwd {username}'
    proc = subprocess.run([command_str], capture_output=True, shell=True, check=True, input = input_text)
    #print("Out=", proc.stdout.decode())
    #print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def register_ipykernel(username : str, password : str):
    input_text = f'{password}\n'.encode('ascii', 'replace')
    sub_command = "python -m ipykernel install --user --name=python3.12.4 --display-name=python3.12.4"
    command_str = f"""sudo -S -u {username} sh -c '{sub_command}' """
    proc = subprocess.run([command_str], capture_output=True, shell=True, input = input_text, check=True)
    if proc.stdout.decode():  print("Out=", proc.stdout.decode())
    if proc.stderr.decode():  print("Error=", proc.stderr.decode())
    #print("args=", proc.args)


def append_bashrc(username : str):
    bashrc_path = f"/home/{username}/.bashrc"
    proc = subprocess.run([f"""sudo sh -c "echo 'export PYENV_ROOT=/opt/kankyo/pyenv' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)
    proc = subprocess.run([f"""sudo sh -c "echo 'export PATH=\\$PYENV_ROOT/bin:\\$PATH' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)
    proc = subprocess.run([f"""sudo sh -c "echo 'export PYENV_VERSION=3.12.4' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)
    proc = subprocess.run([f"""sudo sh -c "echo 'export PATH=/opt/kankyo/pyenv/shims:\\${{PATH}}' >> {bashrc_path}" """], capture_output=True, shell=True, check=True)


def create_user(username : str):
    password = make_password()
    add_user(username)
    make_directory(username, "notebooks")
    append_bashrc(username)
    set_password(username, password)
    ##register_ipykernel(username, password)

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

    n = int(sys.argv[2])

    with open("account_list.txt", mode='a') as f:
        for i in range(1, n+1):
            username = sys.argv[1] + str(i)
            create_user_with_recording_in_file(username)
```

使い方
```python
python create_users.py k 5
```
