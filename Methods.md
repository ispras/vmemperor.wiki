<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# Table of Contents

- [VMEmperor REST API methods](#vmemperor-rest-api-methods)
  - [Login](#login)
    - [POST `/login`](#post-login)
      - [Arguments](#arguments)
      - [Normal response](#normal-response)
      - [Errors](#errors)
        - [Wrong username/password](#wrong-usernamepassword)
      - [POST `/adminauth`](#post-adminauth)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# VMEmperor REST API methods

VMEmperor API is powered by [GraphQL](./GraphQLAPI). See `/voyager` for API description. But you need to use REST API for login/logout.

## Login
These methods should be used for authentication. They set a cookie.

### POST `/login`

Performs authentication using external authentication source

#### Arguments
| Name       | Type   | Required |
| ---------- | ------ | -------- |
| `username` | string | Yes      |
| `password` | string | Yes      |

#### Normal response
```json
{"status": "success", "login": "provided username"}
```
 return code `200`

#### Errors

##### Wrong username/password
Return code `401`, response:
```json
{"status": "error", "message": "wrong credentials"}
```

#### POST `/adminauth`

Performs authentication using XenServer capabilities.
To be an administrator, one should use a XenServer account.


Arguments & response identical to `/login`
