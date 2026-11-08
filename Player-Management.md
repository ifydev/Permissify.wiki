# Player management

Player names come first and match exactly, ignoring case. Targets must be online or known to the server.

| Command | Purpose |
| --- | --- |
| `/permissify player addgroup <player> <group> [seconds]` | Permanent or temporary membership |
| `/permissify player removegroup <player> <group>` | Remove membership |
| `/permissify player listgroups <player>` | List active memberships |
| `/permissify player addpermission <player> <permission> [seconds]` | Add an allow rule |
| `/permissify player setpermission <player> <permission> <true\|false> [seconds]` | Set or replace an allow/deny rule |
| `/permissify player unsetpermission <player> <permission>` | Remove a direct rule |
| `/permissify player listpermissions <player>` | List resolved explicit rules |
| `/permissify player check <player> <permission>` | Explain a rule and show main group |
| `/permissify player promote <player> <track>` | Advance on a track |
| `/permissify player demote <player> <track>` | Move back on a track |

`removepermission` aliases `unsetpermission`; `listgroup` aliases `listgroups`. See [[Command Permissions|Command-Permissions]].

## Temporary access

```text
/permissify player addgroup Innectic VIP 2592000
/permissify player addpermission Innectic example.permission 3600
/permissify player setpermission Innectic example.permission false 60
```

Durations are positive integer seconds. Omit the duration for permanent access. `setpermission` replaces an existing direct rule; `addpermission` rejects an existing direct rule.

Deadlines count time offline and time with the server stopped. Overdue entries are removed on startup; while running, expiry is checked every second. Affected players' permissions and command lists are refreshed.

Cache reloads, rank moves and profiles retain deadlines. To make an active temporary group membership permanent, remove it and re-add without a duration.

Main groups use [[weights|Group-Management]], not `primarygroup` or `setmain`. Console-only superadmin commands are documented in [[Getting Started|Getting-Started]].
