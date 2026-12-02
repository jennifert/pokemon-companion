# Pokémon Companion

🚧 **This project is currently in development.**

Pokémon Companion is a personal companion website for a collection of Pokémon enhancement projects based on existing disassembly and decompilation projects. It provides game-specific reference guides, walkthroughs and documentation for each patch, with one shared website codebase.

Originally created for Pokémon Soul Yellow, this repository is being expanded to support multiple games.

## Games

| Game | Base project | Planned site section |
| --- | --- | --- |
| Pokémon Soul Yellow | `pret/pokeyellow` | `/soul-yellow/` |
| Pokémon Crystal Complete | `pret/pokecrystal` | `/crystal-complete/` |
| Pokémon Verdant | `pokeemerald-expansion` | `/verdant/` |
| Pokémon Platinum Overhaul (working title) | `pret/pokeplatinum` | `/platinum/` |
| Pokémon HGSS enhancement (working title) | `pret/pokeheartgold` | `/hgss/` |

Soul Yellow is the first implementation. Other game sections will be added as their data and documentation become ready.

## Companion Site

Inspired by classic reference sites such as Serebii and Psypoke, the planned documentation includes:

- Pokédex, including stats, typings, abilities where applicable, movesets and evolution methods.
- AttackDex, AbilityDex and ItemDex.
- Wild Pokémon encounters, hidden items and other location information.
- In-game trades, shops, item prices and acquisition methods.
- TM and HM lists, compatibility and locations, including changes from the original games.
- Gym Leader, Elite Four, Champion and other trainer teams, including rematches.
- Important characters, NPCs, gifts, events and game-specific features, such as partner Pikachu.
- Gameplay and mechanical changes, optional game modes and special feature guides.
- Walkthroughs, patch information, version-specific documentation and release notes.

## Technology and development

The planned website uses [Eleventy (11ty)](https://www.11ty.dev/), Nunjucks templates, Markdown and game-specific structured data. Shared templates and components will support each game's distinct mechanics and visual identity.

See the [project guide](docs/project-guide.md) for the proposed architecture, data conventions, migration checklist and development roadmap.

## Team Builder

All companion sections will use my existing Pokémon Team Builder rather than maintaining separate copies of the application.

- [Open Pokémon Team Builder](https://team-builder-app-7tqzs.ondigitalocean.app/)
- [View Team Builder source code](https://github.com/jennifert/pokemon-builder-public)

The website will link to the appropriate game database using a query parameter such as `?game-id=soul-yellow`. Game-specific links will be enabled once the corresponding datasets are supported by the builder.

The Team Builder's SQLite migration is a separate project.

## Downloads

**This project does not distribute Pokémon ROM files or pre-patched ROMs.**

When releases become available, links will direct players to patch files provided through the relevant game project's GitHub Releases. Players are responsible for obtaining their own compatible copy of the original game and applying the patch themselves.

## Licensing

The original source code of Pokémon Companion is licensed under the [MIT License](LICENSE).

Original walkthroughs, guides, checklists and other written content are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), except where otherwise indicated.

Third-party dependencies and assets remain subject to their respective licences and copyright notices.

Pokémon characters, names, sprites, artwork, music and other proprietary game materials are not covered by the project's licences.

Pokémon Companion is an independent, unofficial fan project and is not affiliated with or endorsed by Nintendo, Game Freak, Creatures Inc. or The Pokémon Company.

## Credits

Pokémon sprites used by the companion Pokédex are sourced from the [PokeAPI Sprites repository](https://github.com/PokeAPI/sprites). Additional asset sources and implementation credits will be documented as development progresses.

Thanks to the pret and pokeemerald-expansion communities for their work on the underlying projects. Pokémon and related intellectual property belong to their respective owners. This is an unofficial fan project.

## Status

The companion website and its associated game projects are works in progress. Features, game data, documentation and site structure may change before release. This README describes the intended multi-game website, not a claim that every listed feature is already implemented.