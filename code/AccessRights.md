# Access rights (capabilities)
Each XenServer infrastructure object is associated with a set of "access rights" that determine if an user of a system can perform a certain mutation with it.
They are located in the `other_config field` under `vmemperor` key. The structure is as follows:

```json
{"access":
  {"AUTHENTICATOR_NAME":
     {"USER_ID1": ["action1", "action2", "action3"],
      "USER_ID2": ["ALL"],
      ...
     }
  }
}    
```

Here, `AUTHENTICATOR_NAME` is taken from current authenticator's class name,
`USER_ID1` and `USER_ID2` are user identifiers.

A user identifier starts with `users/` if it's an user, and with `groups/` if it's a group. (This is done for compatibility with authentication systems where a collision between user name and group name is possible). After that, an ID retrieved from an external authentication system is located.

`action1`, `action2`, `action3`, are actions that describe mutations possible for user to execute on this object.
`ALL` is a special action that allows a user to execute every mutation on an object.
## Types of Users on Possessing Resources

| Type             | Description                                                                |
|:---------------- |:-------------------------------------------------------------------------- |
| **regular user** | Has been granted a limited number of actions ("USER_ID1" in example above) |
| **owner**        | Can perform any action, set **main owner**, can't *reset* **main_owner**   |
| **main owner**   | One of owners against whom the quota is calculated                         |
| **administrator**                 |                  Owner of everything, can reset **main owner** (i.e. strip the resource of any quotes by setting it to **None**)                                                          |

## See also
`ACLXenObject.check_access` (Python code) on access checking
