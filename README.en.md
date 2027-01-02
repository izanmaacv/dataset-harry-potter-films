[日本語](README.md) | English

# dataset-harry-potter-films

A relationship dataset for [relationship-visualizer](https://github.com/izanmaacv/relationship-visualizer), covering the eight theatrical Harry Potter films in release order, from *Philosopher's Stone* through *Deathly Hallows – Part 2*. The films take precedence over the novels; spin-offs are outside the scope.

## View and use

1. Open the [app](https://relationship-visualizer.izanma-acv.workers.dev/).
2. Click the work title at the top left and choose “手元の dataset.json を開く” (Open local dataset.json).
3. Select `dist/dataset.json` from this repository. The file never leaves your browser.

This dataset opens with “Main characters only” by default; use the People selector to show minor characters (app 1.7.0+).
Some people become minor from a specified point (for example, after death or departure) and disappear from the main-only view.

## Version

| Item | Value |
|---|---|
| Data format | `1.3` |
| Compatible app | `1.7.0` and later |
| Check | `node tools/dataset.mjs version` |

## License

- The original compilation and summaries in this repository are released under [CC0 1.0](LICENSE).
- `tools/` and its bundled Zod library are excluded from CC0 and use the [MIT License](tools/THIRD_PARTY_LICENSES.txt).
- This is an unofficial fan-made dataset. The characters and titles belong to their respective rights holders. This project is not affiliated with or endorsed by them.

## Files

| Path | Contents |
|---|---|
| `meta.json` | Work title, timeline, custom relationships, and layout |
| `characters/` | One file per person |
| `groups/` | One file per house, organisation, faction, or family |
| `dist/dataset.json` | Generated file read by the app |
| `tools/` | Validation and build tools; do not edit by hand |

See the app's [data schema](https://github.com/izanmaacv/relationship-visualizer/blob/main/DATA_SCHEMA.en.md) for authoring instructions.

## Edit and build

Use Node.js 24. No dependency installation is needed.

```sh
node tools/dataset.mjs validate .
node tools/dataset.mjs build .
```

After editing the data, commit the regenerated `dist/dataset.json` alongside the source files.

## Dataset conventions

- **Timeline:** Each point shows what is known after watching that film. Key relationships that start and end within one film appear at that film's point.
- **Spoiler guard:** Appearances, identities, relationships, and memberships are shown no earlier than the film that reveals them. The final point includes the epilogue. Reading the raw JSON bypasses the spoiler guard.
- **Layout:** The network and faction views group by Hogwarts houses through Film 4, then switch to factions from Film 5. Switch the network to generation rows to arrange people by parent-child relationships. The custom arrows point from godparent to godchild and from Horcrux creator to vessel.

## Sources

Japanese names and release years follow Warner Bros. Japan's [film listings and cast credits](https://www.warnerbros.co.jp/harrypotter/feature/titlelist/) and [character guide](https://www.warnerbros.co.jp/harrypotter/character/). The [film cast lists and individual film plots on Wikipedia](https://en.wikipedia.org/wiki/Harry_Potter_(film_series)) and film-specific notes on the [Harry Potter Wiki](https://harrypotter.fandom.com/wiki/Main_Page) were used for appearances and events. **External pages may spoil later films.**

<details>
<summary>Film differences and omissions (spoilers)</summary>

| Item | How it is shown |
|---|---|
| Bill Weasley | Starts in *Deathly Hallows – Part 1*, when he appears in person; background photos do not count. |
| Cho Chang | Gives away the meeting place under Veritaserum in *Order of the Phoenix*; this is not treated as a voluntary betrayal. |
| Peter Pettigrew | Dobby stuns him in *Deathly Hallows – Part 1*. The films do not confirm his fate, so it is marked unknown. |
| Hogwarts houses | House roles are based on the films' dialogue, uniforms, and on-screen roles. A house is not assigned to a former student based only on a tie to the house's other alumni. |
| Padma Patil | The films place both Patil twins in Gryffindor; [Padma is a Ravenclaw only in the books](https://www.hp-lexicon.org/character/patil-family/padma-patil/#notes). |
| House-elves and other beings | Speaking or plot-relevant characters such as Kreacher, Aragog, and Nagini are included. Winky does not appear in the films. |
| Book-only details | Birth years, family ties, and jobs after Hogwarts that cannot be confirmed from the films are not included. |

</details>
