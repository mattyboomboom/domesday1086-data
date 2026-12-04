# Domesday Book 1086: open data

The data behind [domesday1086.com](https://domesday1086.com/), as CSV. It covers every holding in England in Domesday Book: its figures, the places it covers, who held it in 1066 and 1086, and the translated text of its entry.

Nearly all of it is the work of the Hull Domesday Project at the University of Hull. We haven't changed their figures. We've reshaped the tables and added map coordinates and a person index.

## Credit and licence

Hull's database was designed and led by Professor J.J.N. Palmer, with Dr Natasha Hodgson and Drs Frank and Caroline Thorn. If you use this data, please credit them and link here or to domesday1086.com. For example:

> Domesday data from the Hull Domesday Project (J.J.N. Palmer, Natasha Hodgson, Frank and Caroline Thorn, University of Hull), CC BY-NC-SA 2.0 UK. Translation from the Phillimore edition (ed. John Morris) as revised by Frank and Caroline Thorn, digitised by J.J.N. Palmer and Natasha Hodgson at the University of Hull, CC BY-NC-SA 3.0. Restructured by domesday1086.com.

Hull released the statistics and the translation under different versions of the same Creative Commons licence, so they sit in separate folders:

| Folder | What | Licence |
|---|---|---|
| `figures/` | Hull's statistics, places and names, with our coordinates, person index and categories | [CC BY-NC-SA 2.0 UK](https://creativecommons.org/licenses/by-nc-sa/2.0/uk/) |
| `translation/` | The translated text of each entry | [CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/) |

Under either licence you can copy, adapt and republish the data if you credit the people above (BY), don't use it commercially (NC), and share what you make from it under the same licence (SA). `LICENSE.md` links to the legal code.

## Files

Every file is UTF-8 CSV with a header row.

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

## Joining the tables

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

`holding_id` and `place_id` are Hull's own `StructIdx` and `PlacesIdx`, so you can join back to Hull's databases. An entry is cited by its county and its number in the Phillimore edition (`BUK` and `14,3`, say), and that pair also joins a holding to its translation. Each place has a page at `https://domesday1086.com/place/<counties.slug>/<places.slug>/`.

## Read this first

Hull's documentation, which comes with their deposit, describes every field. A few things are easy to get wrong:

- A blank cell means Domesday doesn't record the figure. Zeros appear only where Hull wrote them.
- Money is in pounds as decimals, so 10 shillings is `0.5`. Nothing is converted to modern money.
- Some entries appear more than once, and `duplicate` marks them. Leave out `duplicate-version` rows when you add things up. `geld-duplicated` and `other-duplicated` say which figures are repeated elsewhere, and `notes` has the detail.
- `values_code` gives the date of each value: `tre` 1066, `qr` when the holder received it, `now` 1086, and `was` an earlier value the text doesn't date. For `was;now`, Hull has already put the earlier value in `value_1066` or `value_qr`, following the county's usual practice.
- Where a holding had several holders, each holder row has Hull's value for that holder, and `value_codes` says how Hull arrived at it (`equal`, `proportional` and so on). Don't divide a holding's value equally between its holders yourself.
- The seven survey circuits (`counties.circuit`) recorded ploughlands, values, livestock and the units of woodland, meadow and pasture differently. Compare those within a circuit, and woodland, meadow and pasture only in the same units.
- Villagers, smallholders, slaves and the rest are heads of household, not individuals. `sokemen` and `free_men` are different statuses. `slaves` counts male slaves; `female_slaves` is separate.
- `lat` and `lon` are the centre of the 1 km grid square in Hull's reference, which puts a point within about 500 m of it. `loc_confidence` is Hull's: `exact`, `approximate`, `speculative`, `unknown` or `area`. Unknown and area places have no coordinates.
- Place names keep Hull's marks. `[Great] Missenden` has a modern addition in brackets, `{Baskenea}` is an unidentified place in its Domesday spelling, and a name in quote marks is a lost place. `name_plain` has the marks removed.
- Some holdings aren't linked to any place in Hull's data. Their rows in `holding-places.csv` have no `place_id`, but they still count in county totals.
- Yorkshire has figures but no translation, because Hull's deposit leaves its text out for copyright reasons.
- The person index and the categories are ours, and partly guesswork. The next section explains how they were made.

## People and categories

Hull's names index has one row per name in each county, and the 1086 holders are recorded only as text, so there is no id for a person across England. We made one. `people.csv` links a holder to a person in three steps: a reviewed table of Domesday's short forms ("Count of Mortain" for "Count Robert of Mortain"), then the same name with Hull's brackets ignored, then Hull's cross-references.

A name with a title, byname or description counts as one person across England (`scope` `england`). A bare name such as "Alwin" was shared by many people, so it counts as a different person in each county (`scope` `county`). Some holders aren't people at all ("2 men-at-arms") and some forms didn't match, so a few holder rows have no person id.

`category_1066` and `category_1086` are our classification too: `crown`, `church`, `english`, `newcomer`, `godwin` (the House of Godwin, 1066 only), and `other` for the odd holder who fits none of them. Church comes from Hull's church code, and a few people are set by hand. Everyone else is guessed. Anyone who also held land in 1066, or whose name starts with an Old English element, counts as English, and anyone else holding in 1086 counts as a newcomer. `category_basis` gives the reason, and `category_is_heuristic` is `true` for the guesses. If you show these categories, call them estimates.

## Columns

Codes are Hull's own terms in lower case with hyphens, so you can look them up in Hull's documentation. Several terms are separated by `;`, and a term Hull marks as presumed ends in `-presumed`.

### holdings.csv

| Columns | Meaning |
|---|---|
| `text_type` | `rural`, `borough`, `customs` or `welsh` |
| `geld`, `geld_code`, `vill_tax`, `taxed_on`, `lords_geld` | Tax assessment in hides (carucates or sulungs in some counties), and how it was recorded |
| `ploughlands`, `ploughland_code` | Land for this many ploughs; not recorded in every circuit |
| `lords_ploughs`, `mens_ploughs`, `total_ploughs` | Plough teams of the lord and of the villagers |
| `*_ploughs_possible` | Further teams the estate would have needed to be fully worked, as Hull defines it |
| `villagers` to `burgesses` | Heads of household of each status. `other_pop` is groups found in only a few counties; `misc_pop` is the rest, named in `misc_pop_categories` |
| `mills`, `mill_value`, `fisheries`, `salthouses`, `churches`, `church_land` | Resources |
| `meadow`, `pasture`, `woodland` with `*_units` | Amounts as Hull's text (some are dimensions, such as `1 * 0.5`) and their units |
| `payments`, `payments_units`, `render` | Payments and renders on top of the value |
| `value_1066`, `value_qr`, `value_1086`, `values_code` | Values in pounds, and the dates they come from |
| `waste_code`, `waste_1066`, `waste_qr`, `waste_1086` | Whether the land was waste at each date: `waste`, `partial`, `implied`, `ambiguous` or `none` |
| `head_of_manor`, `subholdings`, `duplicate`, `notes` | Structure, duplicates and Hull's notes on the entry |

### holding-places.csv

`share` and `share_units` give the size of the holding at this place, or say how Hull divided a holding that covers several places (`equal`, `proportional` and so on). `hundred_std` and `vill_std` are Hull's standardised names.

### holders-1066.csv

`overlord` and `lord` are as Domesday names them, with Hull's name ids. `overlord_code` is `jurisdictional` where Hull marks the overlordship as jurisdictional rather than personal. `personal` is our reading of Hull's undocumented code `P`.

### holders-1086.csv

`tenant_in_chief` held the land from the king, and `lord` is the immediate lord of the people on it. `demesne` is Hull's code: `held-by-tenant-in-chief`, `granted-out`, `escheated` or `farmed-royal-manor`.

### places.csv

`kind` is `place`, or `cross-reference` for a pointer to another place (these have no holdings). `holding_count` is the number of holdings at the place. `loc_source` says where the coordinates came from: the place itself (`hull`), its first modern settlement with a grid reference (`place-form`), or its holdings (`by-place`). For a place with holdings but no coordinates, `unlocated_reason` says why. Six Yorkshire places are missing from Hull's gazetteer, so we built them from their holdings and gave them `place_source` `by-place`.

### translation/entries.csv

`folio` is the folio of Domesday Book where the entry starts, such as `143b`. The text keeps Hull's editorial marks:

| Mark | Meaning |
|---|---|
| `[= ... =]` | The chapter heading, which names the landholder |
| `[* ... *]` | A byname added by J.J.N. Palmer to identify the person. Hull also uses the mark for where the land lies: a hundred or other district (`[* In WOOTTON Hundred *]`, `[* AVELAND Wapentake *]`) or a place (`[* in BUCKLAND *]`) |
| `<...>` | An estate name added by J.J.N. Palmer to identify the person, where no byname is known |
| `^[...]^` | Worked out from another part of the text |
| `[!n! ... !n!]` | From a companion text, not Domesday Book itself: 1 Exon Domesday, 2 Domesday Monachorum, 3 the St Augustine's text, 4 the Inquisitio Comitatus Cantabrigiensis, 5 the Inquisitio Eliensis, 6 the Feudal Book of Bury |
| `?...?` | Written in the margin of the manuscript (a number on its own, such as `?14?`, is Hull's chapter number) |
| `{...}` | Left as Domesday wrote it, with no exact English equivalent |
| `[***]` | A space the scribe left blank |

## How it was made

We read Hull's Access databases directly and corrected 27 cells, all but one of them codes. `CHANGES.md` lists every correction with its reason, along with everything we renamed, added or left out. Our county totals are checked against the totals in Hull's notes on each county. The [methods page](https://domesday1086.com/methods/) explains the checks and lists the questions we still have for Hull.

## Citing

> domesday1086, Domesday Book 1086: open data, https://github.com/mattyboomboom/domesday1086-data (accessed [date]). Data from the Hull Domesday Project, University of Hull.

Cite an entry by its county and Phillimore number, for example Buckinghamshire 14,3.

## Corrections

If you find a mistake, please open an issue.
