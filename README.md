---
license: cc-by-nc-4.0
pretty_name: Rarist TLD Index
language:
- en
tags:
- domains
- domain-names
- dns
- tld
size_categories:
- n<1K
configs:
- config_name: latest
  data_files: data/tld-index-latest.csv
  default: true
- config_name: history
  data_files: data/tld-index-history.csv
- config_name: short_names_by_length
  data_files: data/short-names-by-length.csv
---

<img src="logo.svg" alt="Rarist" width="96" height="96" align="right">

# Rarist TLD Index

A weekly index of public domain zones (TLDs) by how full their short name space is: every letter-only label of length 2, 3 and 4 is checked in every zone, so the shares of taken, free and premium names compare zones on the same sample. The index measures occupancy of the short name space, not the traffic or popularity of sites in a zone.

Source and the live table: [https://rarist.net/zones/index](https://rarist.net/zones/index). Updated automatically after each weekly snapshot.

- Latest week: **2026-W48**, computed 2026-11-29T09:38:24Z, methodology v1.
- History: 2026-W48 – 2026-W48.
- GitHub: [github.com/Rarist-net/tld-index](https://github.com/Rarist-net/tld-index)
- Hugging Face: [huggingface.co/datasets/raristnet/tld-index](https://huggingface.co/datasets/raristnet/tld-index)

## Files

| File | Rows |
|---|---|
| `data/tld-index-latest.csv` | one row per zone of the latest snapshot, ranked zones first by place |
| `data/tld-index-history.csv` | one row per zone and week |
| `data/short-names-by-length.csv` | one row per week, zone and label length (2, 3, 4): raw counts |
| `method.json` | methodology parameters of the current version |

Shares are fractions from 0 to 1. An empty cell means there is no value: the zone has no place, or the length is checked on less than 95% of its space (then `occupancy_lN` is left empty; `data/short-names-by-length.csv` has the raw share and `meets_min_coverage`).

## Columns

- `week` — ISO week of the snapshot, e.g. `2026-W48`.
- `tld` — zone without the dot.
- `ranked` — the zone has a place: every length is checked on at least the minimum coverage.
- `place`, `score` — place in the index and score 0–100 (see Methodology).
- `place_change`, `new` — change of place against the previous snapshot; `new` — first week in the ranking.
- `occupancy_lN` — taken / checked among labels of length N.
- `coverage_lN`, `coverage` — checked / all possible labels of the length (26^N).
- `space` — all possible letter-only labels of the length (26^N).
- `checked`, `taken`, `free` — labels checked, registered, not registered.
- `free_regular` — free and confirmed by a registrar at a regular price.
- `free_premium` — free, but a registrar sells it at a premium price.
- `free_unconfirmed` — free by the registry (RDAP/WHOIS), not yet confirmed by a registrar.
- `active` — taken names that have a Linkheft rank or an Open Authority Rank (names in real use).
- `expiring_30d`, `in_redemption`, `pending_delete` — taken names that expire within 30 days, are in redemption, are pending delete.
- `method_version` — methodology version of the score.

## Methodology

- `occ_N = taken_N / checked_N` for N = 2, 3, 4; only `letters` labels a–z are counted.
- Weighted occupancy `w = 0.15·occ2 + 0.35·occ3 + 0.5·occ4`.
- Score `100 · ln(1 + k·w) / ln(1 + k)`, k = 50 (a log scale, so that niche zones do not all sit near zero), rounded to 0.1.
- A zone is ranked only when every length is checked on at least 95% of its space; places follow the score.
- Free names are split into regular, premium and unconfirmed as the registrars answer; no correction factors.
- Data comes from registry RDAP/WHOIS checks and registrar availability APIs made by Rarist.

## License

[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may copy, share and adapt the data for non-commercial purposes if you credit **Rarist TLD Index** with a link to https://rarist.net/zones/index. Commercial use only with written permission: [ask here](https://hth.chat/01a1b74e-901d-7ae4-8f46-34c08a27a78e).

## How to cite

> Source: Rarist TLD Index, week 2026-W48 — https://rarist.net/zones/index

```bibtex
@misc{rarist_tld_index,
  title        = {Rarist TLD Index},
  author       = {Rarist},
  year         = {2026},
  note         = {Week 2026-W48, methodology v1},
  howpublished = {\url{https://rarist.net/zones/index}}
}
```
