# ArmorPoser Head Skins

A **client + server** Fabric `26.3` companion mod for **Armor Poser** that renders full 3D player skins and 3D mob models on Armor Stands whenever a Player Head or supported Mob Head is equipped.

## Commands
- `/headskins reload` — Reloads `config/headskins.json`.

## Configuration (`config/headskins.json`)
- `resolveOnlinePlayerSkins` (`true`) — Resolves skins from online players on offline/SkinsRestorer servers.
- `resolveMojangProfiles` (`true`) — Resolves player head profiles asynchronously via Mojang's session service.
- `enableMobHeads` (`true`) — Enables full 3D mob rendering for supported mob heads.

## License
MIT License — see `LICENSE` for details.
