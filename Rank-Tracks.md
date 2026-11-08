# Rank tracks

Tracks define promotion order independently of weights and inheritance. Create the groups first.

```text
/permissify track create prison
/permissify track append prison A
/permissify track append prison B
/permissify track append prison C
/permissify track info prison
/permissify track list
/permissify player promote Innectic prison
/permissify player demote Innectic prison
```

The first promotion adds the first rank when the player has no membership on the track. Later moves replace their current track membership with the adjacent rank. Unrelated memberships remain.

Temporary memberships retain their expiry. The highest-weight active membership determines the main group after moving. Track position does not set weight or inheritance.

Moves past either end, demotion without membership, and moves with multiple memberships on the same track are rejected.

```text
/permissify track remove prison B
/permissify track delete prison
```

Removing a track entry takes a group name. Editing or deleting a track preserves memberships; deleting an actual group also removes its track entries.

Tracks survive cache reloads, restarts and profile save/load. See [[Command Permissions|Command-Permissions]].
