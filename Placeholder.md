# Placeholders

SimplePAPI provides several built-in placeholders that can be used by plugins supporting SimplePAPI.

## Player

**Identifier:** `player`

| Placeholder | Description |
|---|---|
| `%player_name%` | Player name |
| `%player_uuid%` | Player UUID |
| `%player_ping%` | Player ping |

## Server

**Identifier:** `server`

| Placeholder | Description |
|---|---|
| `%server_online%` | Number of online players |
| `%server_max_players%` | Maximum number of players |

## StonePerms

**Identifier:** `stoneperms`

| Placeholder | Description |
|---|---|
| `%stoneperms_primary_group%` | Player's primary group |
| `%stoneperms_groups%` | Player's groups |
| `%stoneperms_prefix%` | Player's prefix |
| `%stoneperms_suffix%` | Player's suffix |
| `%stoneperms_tracks%` | Player's permission tracks |
| `%stoneperms_meta_<key>%` | Player metadata for the specified key |
| `%stoneperms_permission_<permission>%` | Player's permission value |
| `%stoneperms_has_permission_<permission>%` | Whether the player has the specified permission |
| `%stoneperms_track_<track>%` | Whether the player has a group on the specified track |

## Supported Identifiers

| Identifier | Description |
|---|---|
| `player` | Player information |
| `server` | Server information |
| `stoneperms` | StonePerms information |