# Pokémon Companion — Project Guide

> Development reference for the shared companion website. This document describes the intended architecture; the existing Soul Yellow repository has not yet been inspected or migrated.

## 1. Purpose and scope

Maintain one Eleventy website for all five Pokémon enhancement projects. Each game has its own documentation, data, theme and release history. Shared components avoid duplicated maintenance. The ROM hack repositories remain the authoritative source of gameplay changes; the website is a reference, not a game engine.

Use Serebii as inspiration for interconnected reference databases and Psypoke as inspiration for original walkthroughs. Do not copy their written guides or assume vanilla game data remains correct.

### Technology decisions

- **Selected:** Stable Eleventy (11ty) 3.x, rather than Astro or Next.js, based on existing experience with Eleventy.
- **Selected CSS framework:** Birch CSS, with project-specific styles and themes.
- **Selected JavaScript:** Native ES Modules (ESM), using `"type": "module"` in `package.json`. CommonJS should only be used where dependency compatibility requires it.
- **Proposed:** Nunjucks, Markdown, Python extraction scripts, JSON exports and static hosting.
- **Future consideration:** Build Awesome integration when stable and suitable. The project owner has backed Build Awesome Pro through its Kickstarter campaign.
- **Experimental development:** Alpha and canary releases may be evaluated in separate branches.
- **Separate project:** Pokémon Team Builder and its SQLite migration.
- No advertising, tracking or accounts are planned for the companion site.

### Framework and stability policy

Pokémon Companion will initially use the latest stable release of Eleventy 3.x.

Build Awesome is a potential future upgrade, but it is not a requirement for the companion website. The project owner has backed Build Awesome Pro through its Kickstarter campaign.

Experimental, alpha and canary releases may be evaluated in separate development branches. They should not be introduced into the main branch until compatibility, documentation and deployment stability have been assessed.

The website should favour standard Eleventy features, portable templates, semantic HTML and framework-independent game data to minimize future migration work.

Development of the companion website must not depend on the release schedule of Build Awesome.

## 2. Game registry and URLs

| Game ID | Title | Base | URL prefix |
| --- | --- | --- | --- |
| `soul-yellow` | Pokémon Soul Yellow | `pret/pokeyellow` | `/soul-yellow/` |
| `crystal-complete` | Pokémon Crystal Complete | `pret/pokecrystal` | `/crystal-complete/` |
| `verdant` | Pokémon Verdant | `pokeemerald-expansion` | `/verdant/` |
| `platinum` | Pokémon Platinum Overhaul (working title) | `pret/pokeplatinum` | `/platinum/` |
| `hgss` | Pokémon HGSS enhancement (working title) | `pret/pokeheartgold` | `/hgss/` |

The homepage lists projects, their status, guides and source links. Each game landing page has its own navigation, download instructions and Team Builder link. IDs are proposed stable slugs; confirm against the builder before enabling links. Display titles can change independently.

## 3. Target repository structure

```text
pokemon-companion/
├── src/
│   ├── _data/
│   │   ├── site.json
│   │   ├── games.json
│   │   ├── navigation.json
│   │   ├── teamBuilder.json
│   │   └── gameData.js
│   ├── _includes/
│   │   ├── layouts/
│   │   ├── components/
│   │   └── partials/
│   ├── templates/
│   │   ├── pokedex/
│   │   ├── attackdex/
│   │   ├── abilitydex/
│   │   ├── itemdex/
│   │   ├── locations/
│   │   ├── evolutions/
│   │   ├── tm-hm/
│   │   ├── trainers/
│   │   ├── gyms/
│   │   └── elite-four/
│   ├── games/
│   │   ├── soul-yellow/
│   │   ├── crystal-complete/
│   │   ├── verdant/
│   │   ├── platinum/
│   │   └── hgss/
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   ├── images/
│   │   └── sprites/
│   ├── index.njk
│   ├── about.md
│   ├── credits.md
│   └── privacy.md
├── data/
│   ├── shared/
│   └── games/
│       ├── soul-yellow/
│       ├── crystal-complete/
│       ├── verdant/
│       ├── platinum/
│       └── hgss/
├── scripts/
│   ├── extract/
│   ├── transform/
│   └── validate/
├── schemas/
├── tests/
├── docs/
│   └── project-guide.md
├── eleventy.config.js
├── package.json
├── .gitignore
├── CHANGELOG.md
├── TODO.md
├── LICENSE
└── README.md
```

Create directories only when needed. `src/templates/` generates pages from data; `src/_includes/` holds reusable layouts and components; `src/games/` contains handwritten guides. Keep data outside the Eleventy input folder and load it explicitly. Do not publish raw data files unless intentionally exporting them.

Example handwritten content:

```text
src/games/soul-yellow/
├── soul-yellow.json
├── index.md
├── download.md
├── features.md
├── faq.md
├── walkthrough/
│   ├── index.md
│   └── 01-pallet-town.md
├── guides/
│   ├── partner-pikachu.md
│   └── mew.md
└── changelog/
    └── index.md
```

Configure directory data/permalinks so handwritten pages appear under `/soul-yellow/`, not `/games/soul-yellow/`. Apply the same convention to every game. Ensure generated and handwritten pages never claim the same permalink.

## 4. Registry and page generation

Maintain a registry of game ID, title, base project, source URL, status, theme, Team Builder ID and feature flags. For example:

```json
[
  {
    "id": "soul-yellow",
    "title": "Pokémon Soul Yellow",
    "generation": 1,
    "region": "Kanto",
    "status": "development",
    "theme": "soul-yellow",
    "teamBuilderId": "soul-yellow",
    "teamBuilderReady": false,
    "repository": "https://github.com/jennifert/pokeyellow",
    "features": {
      "abilities": false,
      "heldItems": false,
      "breeding": false
    }
  }
]
```

The readiness flag is deliberately conservative until the actual integration is verified. Keep registry metadata in one place; directory data should reference the registry instead of duplicating it.

Build a flattened list of page records in `gameData.js` (each record includes game ID, slug, game metadata and entity data). Generate pages through Eleventy pagination:

```njk
---
layout: layouts/dex.njk
pagination:
  data: gameData.pokemonPages
  size: 1
  alias: entry
permalink: "/{{ entry.gameId }}/pokedex/{{ entry.slug }}/"
---
<h1>{{ entry.pokemon.name }}</h1>
{% include "components/pokemon-stats.njk" %}
```

Components must use a consistent context contract (for example, `entry` on generated pages). Provide game metadata to layouts and navigation for both generated and handwritten pages. Generate index pages per game as well as detail pages. This is illustrative code, not a tested implementation.

Useful references: [Pagination](https://www.11ty.dev/docs/pagination/), [Pages from data](https://www.11ty.dev/docs/pages-from-data/), [Data cascade](https://www.11ty.dev/docs/data/), [Nunjucks](https://www.11ty.dev/docs/languages/nunjucks/).

## 5. Data architecture

Each game's dataset owns its actual gameplay values. Shared data is restricted to genuinely common reference metadata such as region names or type labels; do not share move power, type charts, stats or ability assignments across games by default.

Suggested files under `data/games/<game-id>/`:

| File | Contents |
| --- | --- |
| `metadata.json` | Schema version, game ID, game release, source commit, export date |
| `pokemon.json` | Species, forms, stats, types, abilities, learnsets |
| `moves.json` | Move mechanics and flags |
| `abilities.json` | Ability effects and assignments, where applicable |
| `items.json` | Item effects, categories and acquisition |
| `locations.json` | Areas and progression requirements |
| `encounters.json` | Location, method, levels, rates, conditions |
| `evolutions.json` | Evolution branches and requirements |
| `trainers.json` | Trainer parties, moves, items, rematches |
| `tm-hm.json` | Move mapping, acquisition, compatibility |
| `shops.json` | Inventories, prices, currencies, unlocks |
| `trades.json` | Requested and offered Pokémon, held items, locations |
| `type-chart.json` | Game-specific effectiveness |
| `berries.json` | Growth and effects, where applicable |
| `events.json` | Gifts, legendary quests and daily events |

Use stable internal identifiers for cross-references. Keep species and forms distinct; preserve game-specific IDs when useful for extraction. Include conditions for time, badges, postgame, game mode and optional mechanics where supported. Distinguish unsupported features from unknown or incomplete data. Do not silently substitute vanilla values for missing hack data.

### Differences by generation

| Feature | Soul Yellow | Crystal | Verdant | Platinum | HGSS |
| --- | --- | --- | --- | --- | --- |
| Abilities | No | No | Yes | Yes | Yes |
| Held items / breeding | No | Yes | Yes | Yes | Yes |
| Training data | DVs / stat experience | DVs / stat experience | IVs / EVs | IVs / EVs | IVs / EVs |
| Day/night | No | Yes | As implemented | Yes | Yes |
| Pokétch / Underground | No | No | No | Yes | No |
| Pokégear | No | Yes | No | No | Yes |

Treat this table as baseline guidance; actual hack features must be controlled by registry flags. Hide unsupported sections instead of rendering empty tables.

## 6. Documentation coverage

| Section | Required content |
| --- | --- |
| Pokédex | Stats, type(s), abilities, forms, evolution, learnsets, acquisition, changes from vanilla |
| AttackDex | Type, category, power, accuracy, PP, effects, learners by method, tutor/TM links |
| AbilityDex | Effects, Pokémon and forms, regular/hidden status, relevant interactions |
| ItemDex | Effects, prices, currencies, renewable status, all acquisition locations |
| LocationDex | Encounters, rates, time, fishing, Surf, hidden and visible items, trainers, gates |
| Evolution guide | Original and revised evolution methods and item locations |
| TM/HM | Number, move, compatibility, location, old location if changed, reusable status |
| TrainerDex | Trainer teams, levels, moves, abilities, held items, rematches |
| Gym Leaders / Elite Four | Game-specific teams, changes, modes and rematches |
| Shops / trades | Inventory, prices, NPC locations, conditions and gifts |
| Walkthrough | Main adventure, optional quests, postgame, original explanatory text |
| Guides | Special mechanics, daily events, breeding, fishing, regional forms, where supported |
| Downloads / changelog | Patch instructions, compatible base, release links, version-specific changes |

Cross-link all relevant entities: Pokémon to abilities and moves; moves to TMs and tutors; items to shops and locations; encounters to Pokémon. Mark new, changed, relocated and unchanged content where known. Offer mode filters and version labels when those data are available. Do not promise planned features as released.

### Additional reference and interactive features

The companion website may progressively introduce additional reference pages and interactive features to improve gameplay planning and documentation.

Potential additions include:

- Game-specific type charts.
- Gift Pokémon and legendary encounter directories.
- Pokémon availability by badge and story progression.
- Move tutor and important NPC directories.
- Daily events, rematches and battle facility guides.
- Interactive region maps with accessible text alternatives.
- Comparisons between original and modified game data.
- Search and filtering across reference databases.
- Pokédex and collection completion trackers.
- Lightweight gameplay calculators and reference utilities.
- Development articles, gameplay demonstrations and RSS feeds.
- Version-specific documentation and release archives.
- Patching instructions, compatibility information and known issues.
- Accessibility statements and privacy documentation.

Interactive features should remain client-side wherever practical. Saved progress may use browser local storage, with optional JSON import and export. User accounts, advertisements and behavioural tracking are not planned.

The existing Pokémon Team Builder remains a separate application. Companion website utilities should complement it rather than duplicate its primary functionality.

Accessibility is a core development requirement for every feature. WCAG 2.2 Level AA is the intended development target, supported by automated and manual testing.

Additional features should be introduced incrementally after the core Soul Yellow documentation and shared multi-game architecture are working.

### Downloadable and offline resources

The companion website should provide downloadable, version-specific resources for each supported game.

Supported formats may include:

- PDF for printable reference guides, walkthroughs and checklists.
- EPUB for reflowable walkthroughs and complete game guides.
- ODT for editable documents and checklists.
- Markdown for portable, editable guides and checklists.
- CSV for spreadsheet-based collection tracking.
- JSON for importing and exporting interactive tracker progress.

Downloadable resources may include:

- Pokédex and Living Dex checklists.
- Regional form checklists.
- Legendary and mythical Pokémon checklists.
- TM/HM and item collection checklists.
- Evolution and encounter guides.
- Gym Leader and Elite Four reference guides.
- Side quest and postgame checklists.
- Complete walkthroughs.
- Changes from vanilla and release-specific documentation.

Offer compact and detailed checklist variants where practical.

Generate downloadable resources from the same structured game datasets and Markdown content used by the companion website wherever possible. Investigate Python and Pandoc for automated document generation.

All resources should identify their applicable game, patch version and publication date.

Accessibility must be incorporated into downloadable resources from the beginning. PDFs should be tagged and accessible, EPUBs should support reflow and chapter navigation, and editable documents should use semantic headings and properly structured tables.

Downloads should not require user accounts, payment or external tracking. The companion website must remain fully usable without downloading any resources.

### Proton Docs and Proton Drive integration

The companion website may provide optional links to publicly shared resources hosted through Proton Docs, Proton Sheets and Proton Drive.

These resources may include walkthroughs, reference guides, Pokédex checklists, collection trackers and downloadable game manuals.

- Public documents should use read-only sharing permissions.
- Visitors should not be required to create a Proton account to access essential information.
- Editable checklists should be provided as downloadable copies rather than publicly editable master documents.
- External links should use descriptive, accessible link text.
- Personal account information and private development documents must not be unintentionally exposed.
- Published resources should identify their applicable game and release version.

The Eleventy companion website and version-controlled game datasets remain the authoritative sources of documentation. Proton-hosted resources are optional alternatives and must not become dependencies of the website's build process or core functionality.

### Game-specific examples

- **Soul Yellow:** partner Pikachu, Mew truck event, revised trades, encounters, Gym/League teams and rematches.
- **Crystal Complete:** Johto/Kanto encounters, swarms, Bug Contest, revised evolutions.
- **Verdant:** Hoenn encounters, item evolutions, breeding and postgame.
- **Platinum:** Pokétch, Underground, Pal Park, Honey Trees, fishing, restored event quests and Gym/League changes.
- **HGSS:** Pokégear, Johto/Kanto encounters, Safari Zone, headbutt trees, gifts and rematches.

These examples are documentation targets, not assertions of implementation status.

## 7. Shared UI and accessibility

Use shared base, game, dex and walkthrough layouts, with components for stats, type badges, encounter tables, evolution chains, trainer teams, move tables and Team Builder links. Provide a global game switcher, game-specific navigation, breadcrumbs, search/filter controls as needed, and a consistent footer.

Use CSS custom properties for individual game themes. Suggested colours: yellow for Soul Yellow, blue for Crystal, green for Verdant, silver for Platinum, gold/silver for HGSS. Verify contrast in light and dark modes. Use semantic HTML, labelled controls, keyboard access, visible focus, meaningful alternative text and responsive tables. Keep core guide content accessible without JavaScript.

### CSS framework and styling conventions

Pokémon Companion will initially use [Birch CSS](https://github.com/jennifert/birch-css), a personal continuation of Pico CSS 2.1.1.

Development should follow a semantic HTML-first, classless-first approach while retaining optional CSS classes for advanced components, responsive layouts and styling variants.

Where practical, a customized Birch CSS build should combine semantic containers with optional component classes.

#### Separation of responsibilities

Birch CSS should remain a general-purpose CSS framework suitable for multiple websites and applications.

General improvements to typography, forms, navigation, accessibility, layout and reusable components should be considered for inclusion in Birch CSS.

Pokémon-specific components, layouts, type badges, sprites, reference tables and game themes should remain within the Pokémon Companion repository.

A separate Pokémon-specific fork of Birch CSS is not currently planned.

#### Dependencies and maintenance

- Host compiled stylesheets locally rather than relying on an external CDN.
- Use a known Birch CSS release or pinned source revision for reproducible builds.
- Preserve original Pico CSS copyright and licence notices.
- Minimize unnecessary framework-specific dependencies.
- Keep custom components and templates portable.
- Introduce additional components only when required.
- Verify accessibility through automated and manual testing.

Build Awesome and other suitable technologies may be evaluated in separate experimental branches.

Development of Pokémon Companion must not be delayed by unrelated Birch CSS improvements or framework migration work.

### Gameplay demonstrations

The companion website may include short, original gameplay recordings demonstrating modified mechanics, Pokémon abilities, moves, evolution methods, encounters and other gameplay changes.

- Videos will be hosted on Vimeo.
- Demonstrations should generally be between 15 and 30 seconds long.
- A shared Eleventy component will handle video embeds across all supported games.
- Videos must not autoplay or automatically loop.
- Embedded players must have descriptive titles and accessible controls.
- Captions and descriptions of meaningful visual information must be provided where applicable.
- Written explanations must accompany demonstrations so that watching a video is never required to understand gameplay mechanics.
- Consider click-to-load embeds to improve privacy and page performance.
- Associate each demonstration with the relevant game and release version.
- Gameplay recordings must respect applicable intellectual property and asset usage requirements.

Video hosting and playback must remain separate from the companion website's core functionality. All reference pages and walkthroughs must remain useful when Vimeo is unavailable or blocked.

## 8. Team Builder integration

- Application: [Pokémon Team Builder](https://team-builder-app-7tqzs.ondigitalocean.app/)
- Public source: [GitHub repository](https://github.com/jennifert/pokemon-builder-public)

Store both URLs centrally in `src/_data/teamBuilder.json`. Each game's registry entry supplies its `teamBuilderId`. The planned parameters are:

| Game | Parameter |
| --- | --- |
| Soul Yellow | `?game-id=soul-yellow` |
| Crystal Complete | `?game-id=crystal-complete` |
| Verdant | `?game-id=verdant` |
| Platinum | `?game-id=platinum` |
| HGSS | `?game-id=hgss` |

On each game landing page, place a clearly labelled source code link immediately below or beside the builder link. This lets visitors inspect the application before using it. Until a game is supported, link to the general builder with clear wording or mark the integration as forthcoming.

Do not couple the static site's build to the builder's live SQLite database. The builder can import standardized game exports independently. Its schema, migration and query parameter handling belong in the separate Team Builder repository.

## 9. Data extraction and validation

Proposed pipeline:

```text
ROM hack source repositories
    -> game-specific extractors
    -> normalization and validation
    -> versioned JSON exports
       -> Eleventy static pages
       -> optional Team Builder SQLite import
```

Start with existing Soul Yellow data. Add extractors only as necessary; avoid writing five parsers before the first site works. Record the exact source commit and release for each export. Maintain schemas as the shared contract evolves. Keep handwritten descriptions for mechanics that cannot be reliably inferred from source.

Validate:

- Unique IDs and slugs, valid cross-references, and no duplicate URLs.
- Encounter weights and levels within appropriate tables and conditions.
- Evolution paths, move compatibility, trainer parties and item acquisition references.
- Feature flags and generation-specific fields.
- Internal links, redirects and generated page counts.
- Version labels, accessibility, responsive layout and build reproducibility.

Do not make automatic scraping of third-party guide websites part of the pipeline.

## 10. Migration and implementation checklist

### Phase 1 — Rename and preserve Soul Yellow

- [ ] Inspect the existing repository, Eleventy configuration, dependencies and deployment.
- [x] Rename the repository (suggested name: `pokemon-companion`).
- [ ] Update local Git remote, deployment settings, README and repository links as needed.
- [ ] Build the unchanged site and record its existing URLs before restructuring.
- [ ] Create the shared homepage and game registry.
- [ ] Move Soul Yellow handwritten content into its game section.
- [ ] Keep existing working features and data.
- [ ] Preserve or redirect old public URLs using the chosen host's supported mechanism.
- [ ] Verify local build and deployment.

### Phase 2 — Shared foundation

- [ ] Extract shared layouts, components, navigation and styling.
- [ ] Create the data loader and common page context.
- [ ] Generate Soul Yellow Pokédex, AttackDex and ItemDex pages from data.
- [ ] Add locations, evolutions, TM/HM, trainer and shop templates.
- [ ] Add Team Builder and source links.
- [ ] Verify generated URLs and accessibility.
- [ ] Integrate a pinned version of Birch CSS.
- [ ] Evaluate a Birch CSS build with semantic containers and optional component classes.
- [ ] Establish shared CSS custom properties and game-specific themes.
- [ ] Create a component demonstration page for visual and accessibility testing.

### Phase 3 — Soul Yellow documentation

- [ ] Complete encounter, trade, item and trainer reference pages.
- [ ] Document partner Pikachu, Mew and other game-specific changes.
- [ ] Add walkthrough, release notes and patch instructions.
- [ ] Verify against the intended patch version.

### Phase 4 — Expand to other games

- [ ] Add Crystal Complete as the next dataset when ready.
- [ ] Extend shared schemas for breeding, held items and later-generation abilities.
- [ ] Add Verdant, Platinum and HGSS as their datasets become ready.
- [ ] Add game-specific guides and optional mode support.
- [ ] Avoid generating empty dexes or misleading unreleased pages.

### Phase 5 — Automation and maintenance

- [ ] Build game-specific extractors and versioned exports.
- [ ] Add schema, reference and link validation to the build/CI workflow.
- [ ] Coordinate optional export imports with the separate Team Builder project.
- [ ] Consider version selectors, search improvements and Build Awesome when needed.

## 11. Release, source links and credits

Distribute patch files only, through the relevant ROM hack releases; never distribute original or pre-patched ROMs. Provide compatible base-game requirements and patching instructions. Keep website code, game code and Team Builder source links distinguishable, plus credits for upstream projects and assets.

Existing Soul Yellow sprite attribution: [PokeAPI Sprites](https://github.com/PokeAPI/sprites). Verify asset permissions and credits before expanding the site. Do not assume the website's future code license covers third-party assets.

### Licensing

- Original website source code: MIT.
- Original written content and downloadable guides: CC BY 4.0.
- Third-party dependencies: their respective licences.
- Proprietary Pokémon assets and game-derived materials: excluded from the project's licensing grants.

Preserve all required upstream copyright and licence notices, including those associated with Birch CSS and Pico CSS.

Maintain third-party asset attribution and licensing information. The project must not claim ownership of proprietary Pokémon intellectual property or grant permissions beyond the rights it holds.

### Contact and player support

The shared contact address for Pokémon Companion is [pokemoncompanion@proton.me](mailto:pokemoncompanion@proton.me).

This address may be used for:

- General feedback and suggestions.
- Documentation corrections.
- Accessibility feedback and concerns.
- Private bug reports.
- Security concerns.
- Copyright and asset-related enquiries.

GitHub Issues should remain the preferred method for public technical bug reports and feature requests.

Visitors must not be required to have a GitHub account to report accessibility concerns or incorrect documentation.

The companion website should provide an accessible contact page and a contact link in the shared footer.

No contact form, third-party form processing service or CAPTCHA is planned initially. A descriptive email link is sufficient.

As Pokémon Companion is a personal hobby project, response times are not guaranteed.

## 12. Open decisions

- Final domain name and deployment URL.
- Actual existing Soul Yellow structure and migration steps.
- Exact stable Eleventy 3.x release and build commands.
- Initial Birch CSS revision and custom build configuration.
- Future Build Awesome compatibility and migration requirements.
- Confirmed game IDs and Team Builder readiness.
- Final names of Platinum and HGSS projects.
- Schema details, data extraction feasibility and release/version retention policy.
- Asset sourcing and original-code licensing.

Keep these decisions separate from the confirmed direction: one Eleventy companion website, game-specific data, shared templates, source transparency and one separate Team Builder application.
