# ディレクトリを全ユーザにコピー


## ファイルをコピー

copy_file.py
```python
import subprocess


def copy_file(username : str, file_name : str, dir_name : str):
    ##dist_path = f"/home/{username}/notebooks/{dir_name}"
    dist_path = f"/Users/{username}/notebooks/{dir_name}"

    proc = subprocess.run([f"sudo cp {file_name} {dist_path}"], capture_output=True, shell=True, check=True)#, text=True)
    proc = subprocess.run([f"sudo chown {username}:{username} {dist_path}"], capture_output=True, shell=True, check=True)


if __name__ == '__main__':
    import sys

    username = sys.argv[1]
    file_name = sys.argv[2]
    dir_name = sys.argv[3]
    copy_file(username, file_name, dir_name)
```

