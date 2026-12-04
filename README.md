# Domesday Book 1086: open data

This is the data behind [domesday1086.com](https://domesday1086.com/), which puts every place in Domesday Book on a map and explains what its entry says. It holds the figures for every holding in England, the places they cover, who held them in 1066 and 1086, and the translated text of each entry.

Almost all of it comes from the Hull Domesday Project at the University of Hull. The figures are Hull's, unchanged. We restructured the tables, added coordinates and a person index, and checked our county totals against Hull's. The data is shared here under the same licences as Hull's, as those licences require.

## Credit

The data was compiled by the Hull Domesday Project, designed and led by Professor J.J.N. Palmer, with Dr Natasha Hodgson and Drs Frank and Caroline Thorn, at the University of Hull. If you use this data, credit them, and link to this repository or to domesday1086.com. A credit line you can copy:

> Domesday data from the Hull Domesday Project (J.J.N. Palmer, Natasha Hodgson, Frank and Caroline Thorn, University of Hull), CC BY-NC-SA 2.0 UK. Translation from the Phillimore edition (ed. John Morris) as revised by Frank and Caroline Thorn, digitised by J.J.N. Palmer and Natasha Hodgson at the University of Hull, CC BY-NC-SA 3.0. Restructured by domesday1086.com.

## Licences

The two folders carry different licences, because Hull released the statistics and the translation under different versions of the same licence.

| Folder | What | Licence |
|---|---|---|
| `figures/` | Hull's statistics, places and names, with our coordinates, person index and categories | [CC BY-NC-SA 2.0 UK](https://creativecommons.org/licenses/by-nc-sa/2.0/uk/) |
| `translation/` | The translated text of each entry | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) |

Both licences let you copy, adapt and republish the data, as long as you:

- credit the people above (BY)
- don't use it commercially (NC)
- share anything you make from it under the same licence (SA).

See `LICENSE.md` for the details.

## What's here

All files are UTF-8 CSV with a header row.

| File | One row per | Rows |
|---|---|---|
| `figures/counties.csv` | county, with its survey circuit | 35 |
| `figures/places.csv` | place in Hull's gazetteer, including cross-references | 14,773 |
| `figures/place-forms.csv` | modern settlement a place covers | 20,458 |
| `figures/holdings.csv` | holding (an estate as Domesday records it), with all its figures | 19,970 |
| `figures/holding-places.csv` | link between a holding and a place it covers | 22,966 |
| `figures/holders-1066.csv` | holder of a holding in 1066 | 24,104 |
| `figures/holders-1086.csv` | holder of a holding in 1086 | 22,634 |
| `figures/livestock.csv` | animal recorded on a holding (seven counties only) | 10,822 |
| `figures/names.csv` | name in Hull's index, one row per county it appears in | 13,956 |
| `figures/people.csv` | person, as we have linked names across England | 6,792 |
| `translation/entries.csv` | translated entry | 18,774 |

## How the tables join

```
counties.code ─┬─ holdings.county
               │    holdings.holding_id ─┬─ holding-places.holding_id ── holding-places.place_id ── places.place_id
               │                         │                                                         └─ place-forms.place_id
               │                         ├─ holders-1066.holding_id ── lord_person_id, overlord_person_id ── people.person_id
               │                         ├─ holders-1086.holding_id ── tenant_in_chief_person_id, lord_person_id ── people.person_id
               │                         └─ livestock.holding_id
               └─ (county, phillimore) on holdings ── (county, phillimore) on translation/entries
people.name_ids ── names.name_id (several, separated by ";")
```

- `holding_id` is Hull's `StructIdx` and `place_id` is Hull's `PlacesIdx`, so both match Hull's own databases.
- `county` plus `phillimore` (for example `BUK` and `14,3`) is the standard citation of an entry: the county and its number in the Phillimore edition.
- A place's page on the site is at `https://domesday1086.com/place/<counties.slug>/<places.slug>/`.

## Before you use it

Hull's documentation, in the deposit, covers every field. These points matter most.

- **Blank means not recorded, never zero.** Zero appears only where Hull wrote it.
- **Money is in pounds, as decimals.** 10 shillings is `0.5`. Values are as Domesday gives them, with no conversion to modern money.
- **Don't count duplicates twice.** `duplicate` marks entries that appear more than once. Leave out `duplicate-version` rows when you add things up. `geld-duplicated` and `other-duplicated` say which figures are repeated elsewhere, and `notes` gives the detail.
- **Values have dates.** `values_code` says which dates a holding's values come from: `tre` 1066, `qr` when the holder received it, `now` 1086, and `was` an earlier value the text doesn't date. For `was;now`, Hull has already placed the earlier value in `value_1066` or `value_qr` according to the county's usual practice.
- **Holder values are Hull's.** Where a holding had several holders, each row has Hull's value for that holder, and `value_codes` says how Hull worked it out (for example `equal` or `proportional`). Don't split a holding's value equally between its holders yourself.
- **The seven survey circuits recorded things differently.** Ploughlands, values at each date, livestock, and the units of woodland, meadow and pasture vary by circuit (`counties.circuit`). Compare these measures within a circuit, and woodland, meadow and pasture only in the same units.
- **People are counted as households.** Villagers, smallholders, slaves and the rest are heads of household, not individuals. `sokemen` and `free_men` are two different statuses. `slaves` is male slaves; `female_slaves` is separate.
- **Coordinates are approximate.** `lat` and `lon` are the centre of the 1 km grid square in Hull's grid reference, so a point is within about 500 m of it. `loc_confidence` gives Hull's confidence: `exact`, `approximate`, `speculative`, `unknown` or `area`. Unknown and area places have no coordinates.
- **Some place names carry marks.** `[Great] Missenden` has a modern addition in brackets, `{Baskenea}` is an unidentified place in its Domesday spelling, and a name in quote marks is a lost place. `name_plain` drops the marks.
- **The person index is ours, and partly a guess.** See below.
- **A few holdings have no place.** Some holdings are linked to no place in Hull's data, so their rows in `holding-places.csv` have no `place_id`. They still count in county totals.
- **Yorkshire has no translation.** Hull's deposit leaves it out for copyright reasons, so Yorkshire holdings have figures only.

## People and categories

Hull's names index has one row per name per county, and 1086 holders appear as text only. We built `people.csv` to link the same person across counties and to both dates:

- A holder is matched through a reviewed table of Domesday's short forms (such as "Count of Mortain" for "Count Robert of Mortain"), then to the same name with Hull's brackets set aside, then through Hull's cross-references.
- A name with a title, byname or description is treated as one person across England (`scope` `england`). A bare single name such as "Alwin" is treated as a different person in each county (`scope` `county`), since many people shared these names.
- Some holders aren't people ("2 men-at-arms"), and some forms stay unmatched, so a few holder rows have no person id.

`category_1066` and `category_1086` sort people into `crown`, `church`, `english`, `newcomer` and `godwin` (the House of Godwin, 1066 only), with `other` for the rare holder none of these fits. This is our classification. Church comes from Hull's church code, and a few people are set by hand. For everyone else it is a guess: anyone who also held land in 1066, or whose name begins with an Old English element, counts as English, and everyone else in 1086 counts as a newcomer. `category_basis` says which reason applies, and `category_is_heuristic` is `true` where the category is a guess. If you show these categories, say they are estimates.

## Columns to know about

Codes are Hull's own terms in lower case with hyphens, so you can look them up in Hull's documentation. Where Hull gives several terms, they are separated by `;`. A term Hull marks as presumed ends in `-presumed`.

**holdings.csv**

| Columns | Meaning |
|---|---|
| `text_type` | `rural`, `borough`, `customs` or `welsh` |
| `geld`, `geld_code`, `vill_tax`, `taxed_on`, `lords_geld` | Tax assessment, in hides (carucates or sulungs in some counties), and how it was recorded |
| `ploughlands`, `ploughland_code` | Land for this many ploughs; not recorded in every circuit |
| `lords_ploughs`, `mens_ploughs`, `total_ploughs` | Plough teams of the lord and of the villagers |
| `*_ploughs_possible` | Further teams needed to bring the estate to full working capacity, in Hull's words |
| `villagers` to `burgesses` | Heads of household of each status. `other_pop` covers groups found in only a few counties; `misc_pop` covers the rest, named in `misc_pop_categories` |
| `mills`, `mill_value`, `fisheries`, `salthouses`, `churches`, `church_land` | Resources |
| `meadow`, `pasture`, `woodland` with `*_units` | Amounts as Hull's text, some of them dimensions such as `1 * 0.5`, with their units |
| `payments`, `payments_units`, `render` | Other payments and renders on top of the value |
| `value_1066`, `value_qr`, `value_1086`, `values_code` | Values in pounds and the dates they come from |
| `waste_code`, `waste_1066`, `waste_qr`, `waste_1086` | Whether the land was waste at each date: `waste`, `partial`, `implied`, `ambiguous` or `none` |
| `head_of_manor`, `subholdings`, `duplicate`, `notes` | Structure, duplicates and Hull's notes on the entry |

**holding-places.csv**: `share` and `share_units` give the size of the holding at this place, or how Hull divided a holding that covers several places (`equal`, `proportional` and so on). `hundred_std` and `vill_std` are Hull's standardised names.

**holders-1066.csv**: `overlord` and `lord` as Domesday names them, with Hull's name ids. `overlord_code` is `jurisdictional` where Hull marks the overlordship as jurisdictional rather than personal. `personal` is our reading of Hull's undocumented code `P`.

**holders-1086.csv**: `tenant_in_chief` held from the king and `lord` is the immediate lord of the people on the land. `demesne` is Hull's code: `held-by-tenant-in-chief`, `granted-out`, `escheated` or `farmed-royal-manor`.

**places.csv**: `kind` is `place` or `cross-reference` (a pointer to another place, with no holdings). `holding_count` is the number of holdings at the place. `loc_source` says where the coordinates came from: the place itself (`hull`), its first modern settlement with a grid reference (`place-form`), or its holdings (`by-place`). `unlocated_reason` says why a place with holdings has no coordinates. `place_source` `by-place` marks six Yorkshire places that are missing from Hull's gazetteer; we built them from their holdings.

**translation/entries.csv**: `folio` is the folio of Domesday Book the entry starts on, such as `143b`. Hull's editorial marks are kept in `text`:

| Mark | Meaning |
|---|---|
| `[= ... =]` | The chapter heading, which names the landholder |
| `[* ... *]` | A byname added by J.J.N. Palmer to identify the person. Hull also uses it to say where the land lies: the hundred or other district (`[* In WOOTTON Hundred *]`, `[* AVELAND Wapentake *]`) or the place (`[* in BUCKLAND *]`) |
| `<...>` | An estate name added by J.J.N. Palmer to identify the person, where no byname is known |
| `^[...]^` | Worked out from another part of the text |
| `[!n! ... !n!]` | From a companion text, not Domesday Book itself: 1 Exon Domesday, 2 Domesday Monachorum, 3 the St Augustine's text, 4 the Inquisitio Comitatus Cantabrigiensis, 5 the Inquisitio Eliensis, 6 the Feudal Book of Bury |
| `?...?` | Written in the margin of the manuscript (a number alone, such as `?14?`, is Hull's chapter number) |
| `{...}` | Left as Domesday wrote it, with no exact English equivalent |
| `[***]` | A space the scribe left blank |

## How it was made

We read Hull's Access databases directly and changed no figures. We corrected 27 cells, all but one of them codes (the other is a holding linked to the wrong place), and each has a written reason. Our county totals are checked against the totals in Hull's notes on each county. The [methods page](https://domesday1086.com/methods/) has the full account: what we standardised, corrected and added, how we checked it, and the questions still open with Hull.

Fields we left out: `m_type_raw` on holding-places, which Hull doesn't document, and `value_1066_or_later` on 1066 holders, which fills a missing 1066 value with a later one and would give false changes over time.

## How to cite

> domesday1086, Domesday Book 1086: open data, https://github.com/mattyboomboom/domesday1086-data (accessed [date]). Data from the Hull Domesday Project, University of Hull.

To cite an entry, give its county and Phillimore number, for example Buckinghamshire 14,3.

## Corrections

If you find a mistake, please open an issue on this repository.
