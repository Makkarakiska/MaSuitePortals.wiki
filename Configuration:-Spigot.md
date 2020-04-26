**Configuration files on Spigot side**

These files are used to configure MaSuitePortals.

| File contents  | Location |
| ------------- | ------------- |
| Messages | [`plugins/MaSuite/portals/messages.yml`](https://github.com/masagameplay/MaSuitePortals/blob/master/src/main/resources/bukkit/messages.yml) |

# Index
### `messages.yml`
* [`no-selected-area`](https://github.com/masagameplay/MaSuitePortals/wiki/Configuration:-Spigot#no-selected-area)
* [`invalid-material`](https://github.com/masagameplay/MaSuitePortals/wiki/Configuration:-Spigot#invalid-material)
***

### `no-selected-area`
This message is used to inform when player has not selected an area for the portal with WorldEdit

###### Example
```YAML
no-selected-area: "&cYou don't have selected area to create portal (//pos1 and //pos2)"
```

***

### `invalid-material`
This message is used to inform when the portal's fill type is invalid

###### Example
```YAML
invalid-material: "&cThe fill type material is invalid"
```