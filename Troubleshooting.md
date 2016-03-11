#### `Python3` doesn't exist

**Install it**

On Debian/Ubuntu:
```bash
$ sudo apt-get install python3
```
On Arch:
```bash
$ sudo pacman -S python
```
On Babun:
```bash
$ pact install python3
```
On Cygwin:
1. Run installer
2. Select Python3
3. Install
For any others, **google it**.

#### `Address already in use`
Check if something is not already using it
```bash
$ netstat -tulpn | grep :5000
```
If empty, try rebooting or changing the PORT number in `conf.py`