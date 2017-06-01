# Per bundle
Every bundle can specify a custom user-table addition. 
To do so a `user_table` file needs to be created in the bundle meta data at `/var/lib/colibri/bundle/<bundle-name>/user_table`.
The `user_table` file specifies what new users will be added to the system during boot.

# Per package
If you are adding a custom `user_table` from within a package you will use the following set of commands in the package makefile (ex: avahi).

```
define AVAHI_USERS
    avahi 70 avahi 70 * /run.avahi-daemon - - Avahi mDNS/DNS-SD Stack
endef
```

# User_table format
| username | uid | group | gid | password | home | shell | groups | comment |

Where:

* **username** is the desired user name (aka login name) for the user. It can not be root, and must be unique. If set to -, then just a group will be created.

* **uid** is the desired UID for the user. It must be unique, and not 0. If set to -1, then a unique UID will be computed by Buildroot in the range [1000…1999]
group is the desired name for the user’s main group. It can not be root. If the group does not exist, it will be created.

* **gid** is the desired GID for the user’s main group. It must be unique, and not 0. If set to -1, and the group does not already exist, then a unique GID will be computed by Buildroot in the range [1000..1999]

* **password** is the crypt(3)-encoded password. If prefixed with !, then login is disabled. If prefixed with =, then it is interpreted as clear-text, and will be crypt-encoded (using MD5). If prefixed with !=, then the password will be crypt-encoded (using MD5) and login will be disabled. If set to *, then login is not allowed. If set to -, then no password value will be set.

* **home** is the desired home directory for the user. If set to -, no home directory will be created, and the user’s home will be /. Explicitly setting home to / is not allowed.

* **shell** is the desired shell for the user. If set to -, then /bin/false is set as the user’s shell.

* **groups** is the comma-separated list of additional groups the user should be part of. If set to -, then the user will be a member of no additional group. Missing groups will be created with an arbitrary gid.

* **comment** (aka GECOS field) is an almost-free-form text.
There are a few restrictions on the content of each field:

except for **comment**, all fields are mandatory.

except for **comment**, fields may not contain spaces.

no field may contain a colon (:).

If **home** is not -, then the home directory, and all files below, will belong to the user and its main group.


