# Changes from Hull's data

The source is the Hull Domesday Project's deposit at the University of Hull: five Access databases (Statistics, Places, Names, Boroughs, Claims), their documentation dated July 2010, the county Statistics Notes and the translation. Below is everything we changed. No figures were changed: every number in `holdings.csv` is the number in Hull's Manors table, and a blank is still a blank.

## Corrections

We corrected 27 cells, each for the reason given.

### Codes

| Hull field | Hull's value | Our value | Cells | Why |
|---|---|---|---|---|
| Manors.Values | `tre;now exempt` | `tre;now;exempt` | 1 | Splits the 1086 value from the note that the holding was exempt |
| Manors.Values | `tre;qr;now by weight` | `tre;qr;now;by weight` | 2 | Splits the 1086 value from the note that it was weighed |
| Names.GenderCode | `i` | (blank) | 1 | Not a documented gender code; treated as not recorded |
| TREowners.V66Code | `1086 value;propoertional` | `1086 value;proportional` | 8 | Misspelling of the documented term proportional |
| TRWowners.V86Code | `'` | (blank) | 1 | A stray quote mark; treated as no code |
| TRWowners.V86Code | `weighed at 20d to the ora` | `weighed;20d to the ora` | 5 | Two documented terms written as one phrase |

### Lower-case code letters

Hull's one-letter codes are capitals. These cells have the lower-case letter, and we read them as the capital.

| Hull field | Hull's value | Read as | Cells |
|---|---|---|---|
| ByPlace.Waste86 | `i` | `I` | 2 |
| ByPlace.Waste86 | `n` | `N` | 2 |
| Manors.Waste86 | `p` | `P` | 1 |
| Names.GenderCode | `m` | `M` | 1 |
| TRWowners.Demesne86 | `y` | `Y` | 1 |
| TRWowners.Waste86 | `y` | `Y` | 1 |

### A holding linked to the wrong place

| ByPlace row | Hull's place id | Our place id | Why |
|---|---|---|---|
| 57630 | 72166 | 72176 | DEV 17,105 Woodford points to place 72166 (Woodend, Northamptonshire); the row's own vill, hundred and grid match place 72176 (Woodford, Plympton, SX5256), which cites 17,105 |

## Codes Hull doesn't document

| Hull field | Code | Read as | Why |
|---|---|---|---|
| OverlordCode | `P` | personal | Hull documents OverlordCode only as marking jurisdictional (J) rather than personal overlords; P is read as personal by contrast. To confirm with Hull. |

We also kept these as Hull wrote them, without knowing exactly what they mean:

- `TextType` `L` and `F` (in county summaries), shown as `undocumented` in `text_type`
- `NameCode` `Y`, shown as `undocumented` in `name_code`
- the value terms `undivided`, `by weight` and `exempt`, and the waste term `qr waste implied`

`MType` in Hull's ByPlace table is left out, because its meaning isn't documented.

## Standardisation

None of this changes what the data says.

- Hull's `-` for missing text is an empty cell.
- Codes are Hull's own terms in lower case with hyphens. Waste `Y` is `waste`, and `Duplicates` `X` is `duplicate-version`. Where Hull gives several terms, they are separated by `;`. A term Hull puts in square brackets, meaning presumed, ends in `-presumed`, so `[now]` is `now-presumed`.
- Fields are renamed in lower case with underscores. Hull's `Freemen` column is `sokemen` and its `free men` column is `free_men`, following Hull's documentation, which says these are different statuses.
- Livestock is one row per holding and animal, where Hull has one wide row per holding.
- Money is in pounds as decimals, as in Hull's tables. Woodland, meadow and pasture stay as Hull's text, in Hull's units. Nothing is converted.

## What we added

- Coordinates. Each 4-figure grid reference becomes the latitude and longitude of the centre of its 1 km square. A place without a reference of its own takes the first of its modern settlements that has one, or else the reference on its holdings. No place has been located by hand.
- Six Yorkshire places. Some Yorkshire holdings point to six place ids that aren't in Hull's Places table, so we built those places from the holdings' own name, hundred and grid reference.
- Plain names and slugs. `name_plain` is the name without Hull's marks, and `slug` is the last part of the address of the place's page on domesday1086.com.
- Person ids. `people.csv` links holders across counties and dates. Matching uses a table of 172 short forms of names ("Count of Mortain" for "Count Robert of Mortain"), each pairing checked by hand, then the same name with Hull's brackets set aside, then Hull's cross-references.
- Categories. `category_1066` and `category_1086` are our classification. Church comes from Hull's church code, and a few people are set by hand (below). Most of the rest is a guess, flagged in `category_is_heuristic`.
- The translation. `translation/entries.csv` is Hull's translation file with one row per entry. We joined the lines of each entry, which follow the printed page, and kept Hull's editorial marks.

### People whose category we set by hand

| Name | 1066 | 1086 | Why |
|---|---|---|---|
| King William | crown | crown | The king |
| Queen Matilda | crown | crown | William's queen, counted with the Crown |
| King Edward | crown | crown | The king before 1066, counted with the Crown |
| Queen Edith | crown | crown | Edward the Confessor's widow; counted with the Crown, although she was Godwin's daughter |
| Countess Goda | crown | crown | Edward the Confessor's sister; counted with the Crown |
| Earl Godwin | godwin | godwin | House of Godwin |
| Countess Gytha (of Wessex) | godwin | godwin | Godwin's wife, House of Godwin |
| Earl Harold | godwin | godwin | Godwin's son, House of Godwin |
| Earl Tosti | godwin | godwin | Godwin's son, House of Godwin |
| Earl Gyrth | godwin | godwin | Godwin's son, House of Godwin |
| Earl Leofwin | godwin | godwin | Godwin's son, House of Godwin |
| Countess Judith | newcomer | newcomer | William's niece; the heuristic would call her English only because she appears among 1066 holders |
| King Gruffydd | other | other | A Welsh king; none of our categories fits |
| Hervey (the commissioner) | newcomer | newcomer | Oxon 1,11 names no holder before 1066; Hull's 1066 row repeats Hervey, so the heuristic would call him English |
| Countess Godiva | english | english | Wife of Leofric, Earl of Mercia: her people.yaml note and its source establish it, so no name guess is needed |
| Earl Algar | english | english | Son of Leofric and Godiva, Earl of Mercia (people.yaml note and source) |
| Earl Edwin | english | english | Son of Earl Algar, Earl of Mercia (people.yaml note and source) |
| Earl Morcar | english | english | Son of Earl Algar, Earl of Northumbria (people.yaml note and source) |
| Earl Waltheof | english | english | Son of Earl Siward, earl before and after 1066 (people.yaml note and source) |
| Count Alan (of Brittany) | newcomer | newcomer | A Breton count's son and William's kinsman (people.yaml note and source) |
| Count Eustace (of Boulogne) | newcomer | newcomer | Count of Boulogne, who fought for William (people.yaml note and source) |
| Count Robert of Mortain | newcomer | newcomer | William's half-brother (people.yaml note and source) |
| Earl Hugh (of Chester) | newcomer | newcomer | Hugh d'Avranches, Earl of Chester from 1071 (people.yaml note and source) |
| Earl Roger (of Shrewsbury) | newcomer | newcomer | Roger de Montgomery, one of William's chief counsellors (people.yaml note and source) |
| Baldwin the sheriff | newcomer | newcomer | Son of Count Gilbert of Brionne in Normandy (people.yaml note and source) |
| Richard son of (Count) Gilbert | newcomer | newcomer | Son of Count Gilbert of Brionne in Normandy (people.yaml note and source) |
| Eudo the steward | newcomer | newcomer | Son of Hubert of Ryes, William's steward (people.yaml note and source) |
| Geoffrey de Mandeville | newcomer | newcomer | A Norman baron (people.yaml note and source) |
| Gilbert of Ghent | newcomer | newcomer | A Flemish kinsman of Queen Matilda (people.yaml note and source) |
| Henry of Ferrers | newcomer | newcomer | From Ferrières-Saint-Hilaire in Normandy (people.yaml note and source) |
| Hugh de Montfort | newcomer | newcomer | Lord of Montfort-sur-Risle and constable of Normandy (people.yaml note and source) |
| Hugh of Grandmesnil | newcomer | newcomer | Fought at Hastings and became sheriff of Leicestershire (people.yaml note and source) |
| Mainou the Breton | newcomer | newcomer | Called the Breton in the record itself (people.yaml note and source) |
| Robert d'Oilly | newcomer | newcomer | A Norman from Ouilly (people.yaml note and source) |
| Robert Malet | newcomer | newcomer | Son of the Norman William Malet (people.yaml note and source) |
| Roger Bigot | newcomer | newcomer | A Norman knight (people.yaml note and source) |
| Turstin son of Rolf | newcomer | newcomer | A Norman, according to Orderic Vitalis (people.yaml note and source) |
| Walter Giffard | newcomer | newcomer | Son of the Norman lord of Longueville (people.yaml note and source) |
| William of Braose | newcomer | newcomer | Lord of Briouze in Normandy (people.yaml note and source) |
| William of Eu | newcomer | newcomer | Count of Eu in Normandy (people.yaml note and source) |
| William of Warenne | newcomer | newcomer | From Varenne in Normandy, fought at Hastings (people.yaml note and source) |
| William Peverel | newcomer | newcomer | A Norman knight (people.yaml note and source) |
| William son of Ansculf | newcomer | newcomer | Son of Ansculf of Picquigny (people.yaml note and source) |

## What we left out

- From Hull's tables: `MType` in ByPlace (see above), and the `Value66/QR/86` column in TREowners, which fills a missing 1066 value with a later one. Used as 1066 values, these would show changes over time that didn't happen. Hull's own `Value66` is `value_1066`.
- Whole tables we don't use: Claims, the Yorkshire summary statistics, the Bruce fief, the deleted cross-references in Names, and the rows in Entries that have no row in Manors.
- The Boroughs database, which the site uses only for its town pages.
