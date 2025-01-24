There are various configuration files that Retrom uses to store/persist certain preferences.

These configuration files can be modified directly **if needed**, but the intention is for preferences to be modified
via the client UI. The client will do its best to validate any changes to prevent any errors. Human readability of
all values in the file are _not guaranteed_.

Some values are only used internally, and will not necessarily be documented here.

# Server Config

Server config files will be found in `/app/config/` in your docker container -- or on your host machine as defined in your bind mount, if using one ( see [installation docs](https://github.com/JMBeresford/retrom/wiki/Installation#docker) for more info on this )

Description of the fields in the server config file:

- `connection`
  - `port`: The port the **server** will listen on. Optional, and defaults to `5101` if not set.
  - `dbUrl`: The URL to a pre-existing PostgreSQL database. This is optional, for those
    who want to bring their own database.
- `contentDirectories`: An array of library sources ( on disk ) that the server will scan for game and platforms
  - `path`: The path to the directory for this source
  - `storageType`: An identifier that marks which [Library Structure](./Library-Structure) the source follows
- `igdb`: The configuration for using the [IGDB Metadata Provider](./Metadata-Providers#igdb)
- `steam`: The configuration for using the [Steam integration](./Third-Party-Integrations#steam)

Here is an example server config file:

```json
{
  "connection": {
    "port": 5101,
    "dbUrl": "postgres://username:password@database-ip-or-domain/database-name"
  },
  "contentDirectories": [
    { "path": "/app/library1/", "storageType": "MultiFileGame" },
    { "path": "/app/library2/", "storageType": "SingleFileGame" }
  ],
  "igdb": {
    "clientId": "1234",
    "clientSecret": "my_super_secret_secret_in_plain_text"
  },
  "steam": {
    "apiKey": "4321",
    "userId": "1337"
  }
}
```

# Client Config

Client config files will be in OS-dependant locations:

- Windows: `$APP_DATA/roaming/com.retrom.app`
- MacOS: `$HOME/Library/Application Support/com.retrom.app`
- Linux: `$XDG_CONFIG_HOME/com.retrom.app` or `$HOME/.config/com.retrom.app`

In particular, there should be **no reason** to directly modify this file.
All client preferences should be managed via the menus therein.

Description of the fields in the client config file:

- `server`: information on the Retrom server that this client is connected to
  - `hostname`: the hostname of the server address, either an ip or domain,
    prefixed by a valid protocol ( e.g. `http://` or `https://`)
  - `port`: the ( optional ) port the server is accepting connections on
    ( e.g. `80` for http connections, `443` for https and `5101` for local connections ).
    Defaults to `5101`
  - `standalone`: a boolean value representing whether or not [standalone mode](./Installation#standalone-mode) is active
- `config`:
  - `clientInfo`
    - `id`: client identifier for the active client, defaults to `-1` for anonymous usage ( such as via the web client )
    - `name`: friendly name for this client
  - `interface`
    - `fullscreenByDefault`: boolean value marking whether or not Retrom starts in fullscreen
    - `fullscreenConfig`: various configuration options for how things are rendered in full-screen mode

Here is an example client config file:

```json
{
  "server": {
    "hostname": "http://192.168.1.100",
    "port": 5101,
    "standalone": false
  },
  "config": {
    "clientInfo": {
      "id": 1,
      "name": "minecraft steve's PC"
    },
    "interface": {
      "fullscreenByDefault": false
    }
  }
}
```
