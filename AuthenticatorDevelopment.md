# How to make a pluggable authenticator

1. Create a class derived from `BasicAuthenticator` from file `authentication.py`
2. Implement the following methods:

## Methods to be implemented:
See class Authentication in `authentication.py`, and its docstrings

## Where to put an authenticator
Put it into `auth` directory, one authenticator per one .py file.

To load an authenticator, in config file named `login.ini` set `authenticator` field to your desirable authenticator's Python file name without .py extension

## Minimal working example.
Look at file named `sqlalchemyauthenticator.py` in `auth` directory. (Enable it by setting `'authenticator'='sqlalchemyauthenticator'` in `login.ini`)
