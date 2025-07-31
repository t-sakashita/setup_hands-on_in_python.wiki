# ディレクトリを全ユーザにコピー


## ファイルをコピー

copy_file.py
```python
import subprocess


def copy_file(username : str, file_name : str, dir_name : str):
    dist_path = f"/home/{username}/notebooks/{dir_name}/{file_name}"

    proc = subprocess.run([f"sudo cp {file_name} {dist_path}"], capture_output=True, shell=True, check=True)#, text=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)
    proc = subprocess.run([f"sudo chown {username}:{username} {dist_path}"], capture_output=True, shell=True, check=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)

if __name__ == '__main__':
    import sys

    username = sys.argv[1]
    file_name = sys.argv[2]
    print("len=", len(sys.argv))
    dir_name = sys.argv[3] if len(sys.argv) > 3 else ""
    copy_file(username, file_name, dir_name)
```


## ディレクトリごとコピー

copy_dir.py
```python
import subprocess


def copy_file(username : str, dir_name : str):
    dist_path = f"/home/{username}/notebooks/{dir_name}"

    proc = subprocess.run([f"sudo cp -r {dir_name} {dist_path}"], capture_output=True, shell=True, check=True)#, text=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)
    proc = subprocess.run([f"sudo chown -R {username}:{username} {dist_path}"], capture_output=True, shell=True, check=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)


if __name__ == '__main__':
    import sys

    username = sys.argv[1]
    dir_name = sys.argv[2]
    copy_file(username, dir_name)
```

使用法：
```bash
python ~/copy_dir.py sakashita day1
```


## 複数アカウントに一斉にディレクトリをコピー

copy_dir_for_users.py
```python
import subprocess


def copy_file(username : str, dir_name : str):
    dist_path = f"/home/{username}/notebooks/{dir_name}"

    proc = subprocess.run([f"sudo cp -r {dir_name} {dist_path}"], capture_output=True, shell=True, check=True)#, text=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)
    proc = subprocess.run([f"sudo chown -R {username}:{username} {dist_path}"], capture_output=True, shell=True, check=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)


if __name__ == '__main__':
    import sys

    dir_name = sys.argv[3]

    n = int(sys.argv[2])

    with open("account_list.txt", mode='a') as f:
        for i in range(1, n+1):
            username = sys.argv[1] + str(i)
            print(f"username = {username}")
            copy_file(username, dir_name)
```

使用法：
```bash
python ~/copy_dir_for_users.py t 10 day1
```


## 複数アカウントに一斉にファイルをコピー

copy_file_for_users.py
```python
import subprocess


def copy_file(username : str, file_name : str, dir_name : str):
    dist_path = f"/home/{username}/notebooks/{dir_name}/{file_name}"

    proc = subprocess.run([f"sudo cp {file_name} {dist_path}"], capture_output=True, shell=True, check=True)#, text=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)
    proc = subprocess.run([f"sudo chown {username}:{username} {dist_path}"], capture_output=True, shell=True, check=True)
    print("Out=", proc.stdout.decode())
    print("Error=", proc.stderr)
    ##print("args=", proc.args)

if __name__ == '__main__':
    import sys

    for i in range(1, n+1):
         username = sys.argv[1] + str(i)
         print(f"username = {username}")
         copy_file(username, file_name, dir_name)

##    username = sys.argv[1]
##    file_name = sys.argv[2]
##    print("len=", len(sys.argv))
##    dir_name = sys.argv[3] if len(sys.argv) > 3 else ""
##    copy_file(username, file_name, dir_name)
```
