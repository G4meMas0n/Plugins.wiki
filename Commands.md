_**Note:** Arguments enclosed in `[ ]` are optional, those enclosed in `< >` are required._

***

```
/plugin
```

* **Description:** The main command to manage all plugins.
* **Permissions:** `plugins.manage`
* **Usage:** `/plugin (disable|enable|info|load|lookup|reload|version) [<arguments>]`

***

```
/plugin disable
```

* **Description:** Disables a running plugin.
* **Permissions:** `plugins.manage`, `plugins.disable`
* **Usage:** `/plugin disable <plugin>`

***

```
/plugin enable
```

* **Description:** Enables a loaded plugin.
* **Permissions:** `plugins.manage`, `plugins.enable`
* **Usage:** `/plugin enable <plugin>`

***

```
/plugin info
```

* **Description:** Shows information's of a loaded plugin.
* **Permissions:** `plugins.manage`, `plugins.info`
* **Usage:** `/plugin info <plugin>`

***

```
/plugin load
```

* **Description:** Loads a new plugin from an archive in the plugins folder.
* **Permissions:** `plugins.manage`, `plugins.load`
* **Usage:** `/plugin load <archive>`

***

```
/plugin lookup
```

* **Description:** Lookups for plugins that has registered a specified alias or command.
* **Permissions:** `plugins.manage`, `plugins.lookup`
* **Usage:** `/plugin lookup <alias|command>`

***

```
/plugin reload
```

* **Description:** Reloads this plugin.
* **Permissions:** `plugins.manage`, `plugins.reload`
* **Usage:** `/plugin reload`

***

```
/plugin version
```

* **Description:** Shows the version of this or an another plugin.
* **Permissions:** `plugins.manage`, `plugins.version`
* **Usage:** `/plugin version [<plugin>]`
