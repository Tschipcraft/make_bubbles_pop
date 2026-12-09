- **Added native NeoForge support** 🦊 (closes [#19](https://github.com/Tschipcraft/make_bubbles_pop/issues/19))
  - Switched to Stonecutter in favor of a combined codebase and native NeoForge support
  - Switched from using MidnightLib to a custom Gson config on Fabric and native config on NeoForge and Forge.
    If installed, [Yet Another Config Library](https://modrinth.com/project/1eAoo2KR) or [Cloth Config](https://modrinth.com/project/9s6osm5g) in older versions will be used as the in-game config screen provider. Existing settings will be migrated. (Fabric: `config/make_bubbles_pop.json`, (Neo)Forge: `config/make_bubbles_pop-client.toml`)
- **Added support for Minecraft 26.4** ❄️
  - Disabled vanilla's own bubble column pop particles ([MC-132067](https://mojira.dev/MC-132067))
- Added white bubble pop particles for sulfur bubbles spawned by geysers in Minecraft 26.2+ ([#24](https://github.com/Tschipcraft/make_bubbles_pop/issues/24))
  These are the first custom textures in this mod. Resource packs may retexture them in `assets/make_bubbles_pop/textures/particle/`.
- Changed bubble pop particles to inherit their size from the bubble that spawned them (Thanks @Chailotl)
- Fixed bubble pop sounds saturating the sound engine cap, preventing other sounds from playing (closes [#18](https://github.com/Tschipcraft/make_bubbles_pop/issues/18))
- Reduced lag from Guardian attacks by thinning their beam bubble particle amount (Thanks @Fyoncle)
- Lowered mixin `defaultRequire` to 0, so an injection that can't find its target no longer crashes the game
- Added South Korean and Ukrainian language support (Thanks @Merhaf and @Mykytius, closes [#21](https://github.com/Tschipcraft/make_bubbles_pop/issues/21), [#17](https://github.com/Tschipcraft/make_bubbles_pop/pull/17))

## Supported targets

| Loader   | Minecraft      |
|----------|----------------|
| Fabric   | 1.18 - 26.4    |
| NeoForge | 1.21 - 26.4    |
| Forge    | 1.18 - 1.20.4  |

Forge builds for Minecraft 1.20.6 - 1.21.5 are discontinued.
