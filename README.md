# dragcave-breed-data

This repository allows contributors to deploy new or updated breed data for [Lineage Builder](https://github.com/edenchazard/dc-lineage-builder).

## Files

Lineage Builder handles tiles in two ways: by using a copy of the tile itself, compressed to `WEBP` (from `src/localBreeds.json`), or via fancy `CSS` positioning of the full dragon sprite hosted on DragCave (from `src/fallbackBreeds.json`). Both files are combined into `output/breed-definitions.ts`, along with their respective stylesheets; see [CONTRIBUTING.md](CONTRIBUTING.md) for what the bot does on each update.

A breed that has subentries can be listed in both files, as long as the overall entry is unique. This happens when multiple artists have worked on a breed with alts or salts, but not all have given permission so not all of the subentries can be put in the `localBreeds.json` file. Computed entry names (breed name plus subentry name) must be unique within and across both files.

### output

Built artifacts produced by the bot. You shouldn't modify anything in here.

### src/caches

This directory stores saved tiles. Tiles will be saved in two resolutions: `36x48` and `72x96`. Deleting an image from any of the two directories will force the bot to redownload it.

### src/localBreeds.json

For breeds whose artists have given explicit permission for their work to be stored offsite. Simply provide the codes for the dragons with the tiles you want to use, e.g. `"sprites": ["Er1nd", "CA3ox"]`. The bot downloads those tiles at `36x48` and `72x96`, caches them as `WEBP` in `src/caches` (skipping codes in `src/breedignore`), and embeds them as base64 data URIs in `output/tile-rendering/sprites-36x48-*.css` and `sprites-72x96-*.css`. Entries built from this file get `metaData.src: "local"`.

**IMPORTANT:** Only artists who have given explicit permission for their works to be stored offsite, either via correspondence or in the [Art Usage Thread](https://forums.dragcave.net/topic/51554-the-official-art-usage-form/) may have their dragons in this file. This goes doubly-so for spriters alts.

**TODO:** Make a list of artists who have given permission.

### src/fallbackBreeds.json

For breeds whose art cannot be stored offsite. No tile copies are downloaded; instead, the full dragon sprite is loaded from DragCave and shifted into the tile box with CSS `left`, `top` and `height`, which is written to `output/tile-rendering/fallbacks.css`. Entries built from this file get `metaData.src: "dc"`.

This is a little trickier, you'll have to go into dev tools and manually position the _full dragon sprite_ within the box, taking care to get the `height`, `width`, `left` and `top` properties as close as possible. Each sprite is a four-value tuple `["CODE", left, top, height]`, e.g. `["zZ7E", 0, -1, 48]` (`height` may be `null` to omit it). A dimorphic breed puts the male tuple first and the female tuple second in the same `sprites` array.

### src/breedignore

Some breeds change appearance because of game mechanics. Lineage Builder caches the copies of its local tiles, this makes it efficient and means each tile only gets looked up once. However, if the cache ever needs to be emptied and all tiles redownloaded, these particular tiles will be problematic as they might not have the appearance we're intending to download.

For example, downloading the tile for a `day nocturne` has to be done during the day, it can't be done at night as this would fetch the wrong tile.

For these breeds, make sure to fetch the tile while it's available, and once that's done, make another commit to add the code to the `breedignore` file.

## Breed entry formatting

Both JSON files are objects keyed by breed name, with these fields:

| Field         | Description                                                                                                                                                                                                                                                                                  |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dimorphism`  | `true` when males and females look different. Required in `src/localBreeds.json`; in `src/fallbackBreeds.json` it is inferred from whether a second sprite tuple is present.                                                                                                                 |
| `genderOnly`  | `false` for both genders, `"m"` for male-only breeds, or `"f"` for female-only breeds.                                                                                                                                                                                                       |
| `releaseDate` | Release date as `"YYYY-MM-DD"`; can be overridden per subentry.                                                                                                                                                                                                                              |
| `sprites`     | Dragon codes in `src/localBreeds.json`, or `["CODE", left, top, height]` tuples in `src/fallbackBreeds.json`. One sprite for non-dimorphic breeds, two for dimorphic breeds.                                                                                                                 |
| `subentries`  | Optional named variants (alts, salts, forms), each with its own `sprites` and optional `tags` and `releaseDate`. In `src/localBreeds.json`, the special key `__regular__` represents the regular form and uses the breed name alone. Subentry tags are merged with the overall breed's tags. |
| `tags`        | Tags from the categories below, inherited by all of a breed's subentries and merged with each subentry's own `tags`. The combined list is sorted into the canonical order of `tags` in `src/types.ts`.                                                                                       |

**Sprite order:** The first sprite code is the **male** and the second is the **female**. For dimorphic breeds, give two sprites in that order: `["maleCode", "femaleCode"]` in `src/localBreeds.json`, or `["maleCode", maleLeft, maleTop, maleHeight, "femaleCode", femaleLeft, femaleTop, femaleHeight]` in `src/fallbackBreeds.json`. For non-dimorphic breeds, give only one sprite; it is used for both genders unless `genderOnly` restricts the breed to `"m"` or `"f"`.

### Tags

All valid tags are defined in `src/types.ts` (`NewTag` / `tags`), grouped into these categories:

- **Body types** (`bodyTypeTags`): `standard`, `drake`, `pygmy`, `two-head`
- **Body subtypes** (`bodySubtypeTags`): `amphiptere`, `wingless`, `western`, `eastern`, `leviathan`, `wyvern`, `lindwyrm`, `wyrm`
- **Elements** (`elements`): `light`, `dark`, `magi`, `life`, `death`, `time`, `earth`, `lightning`, `air`, `water`, `fire`, `ice`, `neutral`
- **Primary elements** (`primaryElementTags`): `p:light`, `p:dark`, `p:magi`, `p:life`, `p:death`, `p:time`, `p:earth`, `p:lightning`, `p:air`, `p:water`, `p:fire`, `p:ice`, `p:neutral`
- **Secondary elements** (`secondaryElementTags`): `s:light`, `s:dark`, `s:magi`, `s:life`, `s:death`, `s:time`, `s:earth`, `s:lightning`, `s:air`, `s:water`, `s:fire`, `s:ice`, `s:neutral`
- **Habitats** (`habitatTags`): `hybrid`, `alpine`, `coast`, `desert`, `forest`, `jungle`, `volcano`, `cave`, `all`
- **Release** (`releaseTags`): `regular`, `valentine`, `halloween`, `christmas`
- **Misc** (`miscTags`):
  - `Has BSA`: The entry has a BSA
  - `summonable`: The entry has a summonable action
  - `CB-only`: The entry is only available as a CB
  - `salt`: This is a spriter's alt entry. It must also be suffixed as "Salt [spriter's name]"

`p:` and `s:` stand for **primary element** and **secondary element**. They use the same 13 element names as the plain element tags: use a plain element tag for a single-element breed, and a `p:`/`s:` pair for a breed with two elements (for example `"p:life", "s:fire"`). Lineage Builder treats primary and secondary elements as separate filter categories (`TagFilterCollection` in `src/types.ts`).
