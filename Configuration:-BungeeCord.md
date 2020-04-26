**Configuration files on BungeeCord side**

These files are used to configure MaSuitePortals.

| File contents  | Location |
| ------------- | ------------- |
| Messages | [`plugins/MaSuite/portals/messages.yml`](https://github.com/masagameplay/MaSuitePortals/blob/master/src/main/resources/bungee/messages.yml) |

# Index
### `messages.yml`
* [`server-not-found`](https://github.com/masagameplay/MaSuitePortals/wiki/Configuration%3A-BungeeCord#server-not-found)
* [`portal`](https://github.com/masagameplay/MaSuitePortals/wiki/Configuration%3A-BungeeCord#portal)

***

### `server-not-found`
This message is used to inform when player is creating a portal and the destination server does not exist.

###### Example
```YAML
server-not-found: "&cCannot find server with that name"
```

***

### `portal`
This section is used to inform about portal status (created, updated, deleted, listed)
* **`set`** - the message when portal  is created
* **`deleted`** - the message when portal is deleted
* **`not-found`** - the message when the portal could not be found
* **`list`**
    * `title` is the title of the list
    * `name` field is used to show how the name of the portal is showed in the list
    * `splitter` is used to split the portal names in the list

###### Example
```YAML
portal:
  set: "&aCreated portal with name %name% and destination %destination%"
  deleted: "&aDeleted portal with name %name%"
  not-found: "&cPortal not found"
  list:
    title: "&7List of Portals: "
    name: "&b%portal%"
    splitter: "&7,"
```
