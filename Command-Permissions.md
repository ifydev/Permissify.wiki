# Command permissions

Commands below start with `/permissify`; `/perm` is an alias. Players need `permissify.basic` plus the listed permission, unless they are superadmins. Console senders can administer the plugin; RCON and command blocks also require their configuration opt-in.

Help and tab completion apply these same access checks.

| Command | Permission |
| --- | --- |
| `help [page]` | `permissify.basic` |
| `group create` | `permissify.group.create` |
| `group remove` | `permissify.group.remove` |
| `group list` | `permissify.group.list` |
| `group addpermission` | `permissify.group.permission.add` |
| `group setpermission` | `permissify.group.permission.set` |
| `group unsetpermission / removepermission` | `permissify.group.permission.remove` |
| `group listpermissions` | `permissify.group.permission.list` |
| `group default` | `permissify.group.default` |
| `group weight` | `permissify.group.weight` |
| `group inherit` | `permissify.group.inherit` |
| `group uninherit` | `permissify.group.uninherit` |
| `player addgroup` | `permissify.player.group.add` |
| `player removegroup` | `permissify.player.group.remove` |
| `player listgroups` | `permissify.player.group.list` |
| `player addpermission` | `permissify.player.permission.add` |
| `player setpermission` | `permissify.player.permission.set` |
| `player unsetpermission / removepermission` | `permissify.player.permission.remove` |
| `player listpermissions` | `permissify.player.permission.list` |
| `player check` | `permissify.player.check` |
| `player promote` | `permissify.player.promote` |
| `player demote` | `permissify.player.demote` |
| `track create` | `permissify.track.create` |
| `track delete` | `permissify.track.delete` |
| `track append` | `permissify.track.append` |
| `track remove` | `permissify.track.remove` |
| `track info` | `permissify.track.info` |
| `track list` | `permissify.track.list` |
| `profile save / load` | `permissify.profile` |
| `cache [purge]` | `permissify.cache` |
| `log [page] / log search` | `permissify.log` |

`superadmin grant <player>` and `superadmin remove <player>` are console-only, including RCON when enabled.

Group aliases `add` and `delete` use create/remove permissions. `listgroup` uses the same permission as `listgroups`.

See [[Group Management|Group-Management]], [[Player Management|Player-Management]] and [[Rank Tracks|Rank-Tracks]] for arguments and examples.