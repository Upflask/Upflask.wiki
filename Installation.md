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

***

## FAQ

#### Why did you make this?
I used to have a PHP file uploader just called `Upload!`, but it was PHP.
I wanted to create a clone of that uploader's functions, but in Python.  

#### This looks like...Quadfile
Yeah, I stole all the Jinja2 template files.

However, the actual Python uploader is completely different from Quadfile, since <a
href="https://twitter.com/QuadPiece">QuadPiece</a> hadn't submitted the source code at the time of Upflask's inception.

#### Why doesn't X work?
No idea, but you can either sumbit an issue here or try asking me on my Twitter.  

***