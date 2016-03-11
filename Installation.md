### Requirements:
- Python 3
- Nginx

### Optional:
- Gunicorn or uWSGI
- Virtualenv

***

#### Installing Pip
On Debian-based:
```bash
$ sudo apt-get install python3-pip
```
On Arch-based:
```bash
$ sudo pacman -S python-pip
```
On Fedora-based:
```bash
$ sudo dnf install python3 python3-wheel
```
On openSUSE-based:
```bash
$ sudo zypper install python3-pip python3-setuptools python3-wheel
```

***

#### Linux
```bash
$ git clone https://github.com/Upflask/Upflask.git
$ pip3 install -r requirements.txt
```
Configure the `conf.py` file. Create **two** folders, `f/` and `file/`
```bash
$ chmod +x server.py
$ ./server.py
```

#### Cygwin/Babun
Install [python3](http://cygwin.com/packages/x86_64/python3/) and pip3
```bash
$ git clone https://github.com/Upflask/Upflask
$ pip3 install -r requirements.txt
```
If any errno11 errors occur, rebase and try again
Configure the `conf.py` file. Create `f/` and `file/`
```bash
$ chmod +x server.py
$ ./server.py
```

### Mac (unknown results)
```bash
$ brew install python3
```
Download [this script](https://bootstrap.pypa.io/get-pip.py)
```bash
$ python3 get-pip.py
```
Install requirements
```bash
$ pip3 install -r requirements.txt
```
Configure 'conf.py' and create `f/` and `file/`
```bash
$ chmod +x server.py
$ ./server.py
```