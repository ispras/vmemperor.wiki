# Tests

## test_vmemperor.py

### VMEmperorTest
Base class for all VMEmperor tests

This class ensures that VMEmperor app object uses `SqlAlchemyAuthenticator` authenticator for testing purposes

### VMEmperorNoLoginTest

These are public api methods tests, i.e. tests that are working without prior login

#### test_admin_login
Tests admin login route at `/adminauth`

Requires correct Xen server settings in `login.ini`, including `username` and `password`

#### test_failed_admin_login
Tests that `/adminauth` fails with code 401 if incorrect authentication data is provided

#### test_list_pools
tests that `/list_pools` prints correct pool data

### VmEmperorAfterAdminLoginTest
Methods of this class test API methods from an admin's perspective
`setUp` sets admin cookie, so you need to use HTTPRequest's `self.headers`



#### test_vmlist
tests that `websocket_connect` opens a connection via `/vmlist`

Just prints all messages coming to socket

This test is incomplete and you should kill it yourself
Uses [genTest](http://www.tornadoweb.org/en/stable/testing.html#tornado.testing.gen_test)

*See also: [tornado coroutine](http://www.tornadoweb.org/en/stable/gen.html#tornado.gen.coroutine) and [python coroutine](https://docs.python.org/3/library/asyncio-task.html#coroutine)*

### VmEmperorAfterLoginTest

These are private API methods tests, require login

`setUp` logins with username `john` and password `john`
