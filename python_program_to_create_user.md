# ユーザ作成を行うPythonプログラム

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


if __name__ == '__main__':
    username = 'qa'
    create_user(username)
```

