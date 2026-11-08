# Configuration

File: `plugins/Permissify/config.yml`. Restart after editing.

```yaml
language: en_US
storage: sqlite
allow-command-block: false
allow-rcon: false
connection:
  host: localhost
  port: 3306
  database: permissify
  username: permissify
  password: magicalpassword
  file: permissify.db
```

For SQLite, use `storage: sqlite` and `connection.file`. For MySQL, use `storage: mysql` and fill in host, port, database, username and password with your database credentials.

`language` selects the server language used by console, RCON and command blocks. Players use their client locale. See [[Translations]].

`allow-command-block` permits Permissify commands from command blocks.

`allow-rcon` permits Permissify commands through RCON. Missing means false. This does not enable Minecraft's RCON server: configure `enable-rcon`, `rcon.port` and `rcon.password` separately in `server.properties`. The local console remains available regardless of this option.

See [[Upgrading to v1.1.0|Upgrading-to-v1.1.0]] for migration notes.
