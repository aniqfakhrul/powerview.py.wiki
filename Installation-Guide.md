### Installation

Since powerview.py now supports Channel Binding, [gssapi](https://github.com/sigmaris/python-gssapi) is part of the dependencies which requires `libkrb5-dev` apt package.

**[EASY] Run install.sh**

```c
curl -L poweview.sh | sh
```

_or_

**Manual (pip3)**

```c
git clone https://github.com/aniqfakhrul/powerview.py
cd powerview.py
sudo apt install libkrb5-dev
sudo pip3 install .
```