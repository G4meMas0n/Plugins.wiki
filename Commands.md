_**Note:** Arguments enclosed in `[ ]` are optional, those enclosed in `< >` are required._

***

```
/plugin
```

* **Description:** The main command to manage all plugins.
* **Permissions:** `plugins.use`
* **Usage:** `/plugin (disable|enable|info|load|reload|version) [<arguments>]`

***

```
/plugin disable
```

* **Description:** Disables a running plugin.
* **Permissions:** `plugins.use`, `plugins.disable`
* **Usage:** `/plugin disable <plugin>`

***

```
/plugin enable
```

* **Description:** Enables a loaded plugin.
* **Permissions:** `plugins.use`, `plugins.enable`
* **Usage:** `/plugin enable <plugin>`

***

```
/plugin info
```

* **Description:** Shows information's of a loaded plugin.
* **Permissions:** `plugins.use`, `plugins.info`
* **Usage:** `/plugin info <plugin>`

***

```
/plugin load
```

* **Description:** Loads a new plugin from an archive in the plugins folder.
* **Permissions:** `plugins.use`, `plugins.load`
* **Usage:** `/plugin load <archive>`

***

```
/plugin reload
```

* **Description:** Reloads this plugin.
* **Permissions:** `plugins.use`, `plugins.reload`
* **Usage:** `/plugin reload`

***

```
/plugin version
```

* **Description:** Shows the version of this or an another plugin.
* **Permissions:** `plugins.use`, `plugins.version`
* **Usage:** `/plugin version [<plugin>]`
