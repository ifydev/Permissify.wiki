# Profiles and audit history

## Profiles

```text
/permissify profile save backup
/permissify profile load backup
```

Requires `permissify.profile` and `permissify.basic`, or superadmin.

Profiles live in `plugins/Permissify/profiles/<name>.permissify`. Names support letters, numbers, underscores and hyphens.

They contain groups, rules, memberships, deadlines, weights, inheritance, tracks, default group and superadmins, including stored direct permissions for offline players.

Loading merges saved data and preserves unrelated records; it is not an exact database restore. A `<name>-pre-load` backup is saved first. Failed backup prevents loading. Expired entries are not revived.

Compatible older profiles without weights, inheritance, tracks or expiry data still load. Missing weights default to 0.

## Audit history

```text
/permissify log
/permissify log 2
/permissify log search Innectic
/permissify log search group:VIP 2
```

Requires `permissify.log` and `permissify.basic`, or superadmin.

Entries are newest first, ten per page, with ID, UTC timestamp, actor, actor type, action, target, details and command.

Successful permission, membership, inheritance, weight, track, superadmin, default-group and profile-import changes are recorded. Automatic expiry and API changes without attribution use SYSTEM. API callers can open an `AuditContext` to supply an actor.

Search matches literal text in actor names, actor UUIDs, actions, targets, details or commands. Invalid input and rejected changes do not create change entries.

Changes and their audit entries commit together. History survives restarts and is not exported or replaced by profiles.

## Cache

```text
/permissify cache
/permissify cache purge
```

Requires `permissify.cache` and `permissify.basic`, or superadmin. Purging reloads data and reapplies online players' permissions; it does not wipe the database.
