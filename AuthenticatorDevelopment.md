# How to make a pluggable authenticator

1. Create a class derived from `BasicAuthenticator` from file `backend/authentication.py`
2. Implement the following methods:
  * classmethod `get_all_groups`
  * classmethod `get_all_users`
  * classmethod `get_group_name_by_id`
  * method `check_credentials`

  * method `get_id`
  * method `is_admin`

  The connection to the authentication source is expected to be established via metaclass. An instance of a class is created when authentication is being performed (the instance is created and then `check_credentials` is called)

For method details see class Authentication in `backend/authentication.py`, and its docstrings

## Where to put an authenticator
Put it into the `backend/auth` directory, one authenticator per one .py file.

To load an authenticator, in config file named `config.ini` set `authenticator` field to your desirable authenticator's Python file name without .py extension

## Minimal working example
Look at file named `sqlalchemyauthenticator.py` in `auth` directory. (Enable it by setting `'authenticator'='sqlalchemyauthenticator'` in `configs/config.ini`)
