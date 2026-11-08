# Group management

Commands require `permissify.basic` and their [[specific permission|Command-Permissions]], or superadmin access.

| Command | Purpose |
| --- | --- |
| `/permissify group create <name> <display_name> <prefix> <suffix> <chat_color>` | Create a group |
| `/permissify group list` | List groups |
| `/permissify group remove <group>` | Delete a group |
| `/permissify group addpermission <group> <permissions...>` | Add allow rules |
| `/permissify group setpermission <group> <permission> <true\|false>` | Set or replace an allow/deny rule |
| `/permissify group unsetpermission <group> <permissions...>` | Remove direct rules |
| `/permissify group listpermissions <group>` | List effective rules |
| `/permissify group default [group]` | Show or set the default group |
| `/permissify group weight <group> [weight]` | Show or set an integer weight |
| `/permissify group inherit <parent> <child>` | Child inherits parent |
| `/permissify group uninherit <parent> <child>` | Remove a direct inheritance link |

`add` aliases `create`, `delete` aliases `remove`, and `removepermission` aliases `unsetpermission`. Permission lists mark denials with `-`.

Deleting a group removes its rules, memberships, inheritance links and track entries.

## Inheritance

Create A and B first:

```text
/permissify group addpermission A mine.a.access
/permissify group addpermission B mine.b.access
/permissify group inherit A B
/permissify player addgroup Innectic B
```

B grants both nodes. Changes to A apply to descendants immediately. Players do not need membership in A.

Multiple parents and levels are supported. Self-inheritance and cycles are rejected. A group's own rule overrides inheritance. Conflicting parents use their weights, with denial winning equal-weight ties.

`/permissify group uninherit A B` removes the direct link; another inheritance path can still provide A's rules.

## Weights

```text
/permissify group weight A 10
/permissify group weight B 20
```

The highest-weight active membership becomes the main group. Equal weights use alphabetical names, ignoring case. Inherited parents are not separate memberships.

The main group receives the automatic `group.<name>` node, which explicit rules can override. Weights replace manual primary-group selection. The default group still controls assignment for players with no active groups.

See [[Permission Management|Permission-Management]] and [[Rank Tracks|Rank-Tracks]].
