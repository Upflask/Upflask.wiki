### Requirements:
- Python 3  
- Everything in requirements.txt 
- Nginx  

### Optional:
- Gunicorn or uWSGI  
- Virtualenv  

***

#### Linux
```bash
$ git clone https://github.com/Upflask/Upflask.git
$ pip3 install -r requirements.txt
```
Configure the `conf.py` file. Create **two** folders, `f/` and `file/`.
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
If any errno11 errors occur, rebase and try again.
Configure the `conf.py` file. Create `f/` and `file/`.
```bash
$ chmod +x server.py
$ ./server.py
```

### Mac (in theory, this SHOULD work, as I do not own a Mac)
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

#### You didn't make a Mac tutorial
I don't own a Mac therefore, will not.

### Do I have to use Python3?
Yes, Python2 is outdated and buggy, **USE PYTHON3**.

### I don't use Debian, so just `python` is `python3` and the same with pip.
Go ahead and use just `python`, this was created on a Debian-based machine so I had to write this.

***

## Troubleshooting

#### Any other errors:  
Check to make sure you are using Python 3 and not any older version

#### Flask module not found:
```bash
$ pip3 install flask
```
#### Import module flask.ext.cache not found:  
```bash
$ pip3 install Flask-Cache
```
### `pip` or `pip3` don't exist?
On Debian-based (with root):
```bash
$ apt-get install python3-setuptools
```
For other distros, find `python3-setuptools` in your package manager.
After `setuptools` for `python3` has installed (with root):
```bash
$ easy_install3 pip
```
And pip3 has been installed.
