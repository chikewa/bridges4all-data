# Bridges4All Open Data

**133 bridges and footbridges** from around the world — structured data
(name, century, river, city, country, engineers, structural type) restored from
the original bridges4all.com encyclopedia (2009) and extended with new research.

- **Live encyclopedia with photographs and history:** [https://bridges4all.com](https://bridges4all.com)
- Data last updated: 2026-12-15
- Countries covered: Australia, Belgium, Brazil, China, Czech Republic, France, Germany, Ireland, Italy, Luxembourg, Malaysia, Netherlands, Portugal, Russia, Singapore, South Africa, Spain, USA, United Kingdom

## Files

| File | Description |
|------|-------------|
| `bridges4all.csv` | Flat table, one row per bridge (UTF-8, comma-separated) |
| `bridges4all.json` | Same data as JSON, UTF-8 |

## Columns

`name`, `slug`, `url` (page on bridges4all.com), `year`, `century`, `river`,
`city`, `country`, `engineer`, `type`, `description`, `image`

Empty cells mean the field is not known from the source material — values are
never guessed.

## License

Data released under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
Attribution: *Bridges4All — bridges4all.com*. Photographs are **not** included
in this repository (they remain on [bridges4all.com](https://bridges4all.com),
sourced from Wikimedia Commons under free licenses).

## Issues & corrections

Found an error? Open an issue or visit [bridges4all.com](https://bridges4all.com) —
corrections are welcome.
