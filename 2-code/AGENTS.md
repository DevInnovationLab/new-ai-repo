# Code Conventions

This file is auto-loaded when working in `2-code/`. It covers naming conventions, data pipeline stages, and key cross-script dependencies. See the root `AGENTS.md` for repository structure.

## Naming Conventions

The numeric-code scheme below (top-level codes, reserved codes, and the
digit-extension rules) is a strong preference, not a hard requirement: the
point is that the same codes mean the same thing on every project using this
template, so anyone can switch between projects without relearning the
structure. Casing choices for proper-noun names are more flexible by design
(see Source subfolders below) since they don't affect that portability.

### Folders

- **Top-level and pipeline-stage folders** use `NN-kebab-case`: a two-digit numeric
  prefix followed by all-lowercase words separated by hyphens
  (e.g. `1-data`, `21-wrangling`, `249-main`). Numeric codes are assigned sequentially
  as new categories are needed. By convention, the lowest code in a family is reserved
  for shared/cross-cutting content (e.g. `20-programs`, `10-crosswalks`) and the highest
  is reserved for the final/main item in that family (e.g. `249-main`, `19-analysis`);
  codes in between are open for future categories.

- **Reserved codes in `1-data/` and `2-code/21-wrangling/`** — these two trees must
  mirror each other exactly, including this structure:
  - `10-crosswalks` — crosswalks/IDs linking multiple sources
    - `100-treatment-assignment` — reserved for treatment assignment/randomization
      results (a crosswalk of unit ID to assigned arm). The producing scripts
      typically live in `2-code/23-randomization/` rather than `21-wrangling/`,
      as an exception to the mirroring rule below.
  - `11-primary` — primary data sources (collected for this project). Every
    data collection exercise gets its own folder here, even if there is only one:
    - `110-baseline`, `119-endline` — reserved for the baseline/endline rounds
    - `111`–`118` — open codes for any other data collection exercise (e.g. a
      midline round, a one-off sensor deployment), named `NNN-kebab-case`
      describing the exercise
    - Source folders nest inside the folder for the exercise that collected them
      (e.g. `110-baseline/[SOURCE]/`)
  - `12-secondary` — secondary/administrative data sources
  - `19-analysis` — the final analysis-ready dataset(s) (in `1-data/`) or the
    scripts that construct them (in `21-wrangling/`, stage 4b)

- **Non-reserved codes in `1-data/`** (e.g. `111`–`118` for additional collection
  rounds) are assigned in the order the data was collected or received — the
  earliest-collected round or source gets the lowest open code, not alphabetical
  or thematic order. `2-code/21-wrangling/` mirrors whatever order `1-data/` uses.

- **Instrument subfolders and unit-of-observation ordering** — wherever a folder
  holds more than one dataset with a distinct unit of observation (e.g. more than
  one survey instrument inside a round folder under `11-primary/`, or more than
  one unit-level dataset under `19-analysis/`), each gets its own subfolder whose
  code extends its parent folder's code by one more digit — never a fresh,
  standalone digit: `[parent-code][N]-[Name]` (e.g. `110-baseline/1101-[SOURCE]/`,
  `110-baseline/1102-[SOURCE]/`, extending the round code `110`). If the units of
  observation nest (e.g. village > school > student), order by nesting level from
  broadest to most granular: the lowest digit is the highest (broadest) level
  being analyzed, increasing toward the most granular. When the units of
  observation don't nest, the order is up to the researcher — pick whatever
  ordering is most relevant to the project and stay consistent.

- **Source subfolders** — inside `11-primary/` (and its round subfolders) and
  `12-secondary/` in `1-data/` and `2-code/21-wrangling/` — name proper nouns
  in `PascalCase` (e.g. `[SourceName]`) or `snake_case` (e.g. `[source_name]`),
  whichever the project prefers, and data-source acronyms in `ALLCAPS`
  (e.g. `[ACRONYM]`). Pick one casing style for proper nouns and use it
  consistently across the whole project — don't mix `PascalCase` and
  `snake_case` source names within the same repo — and never use spaces.
  Names must match between `1-data/` and `2-code/21-wrangling/` at every level
  of nesting (reserved code, round, and source name).

- **Pipeline-stage subfolders** — the innermost folder inside each source/instrument
  folder — extend the code of the nearest numeric-coded ancestor folder by one
  final digit that defines the stage of the data inside: `0-raw`, `1-deidentified`,
  `2-tidy` (only when the raw file has more than one unit of observation),
  `3-clean`, `4-constructed`, appended directly onto that ancestor's code — never
  a fresh, standalone digit. For example, under `110-baseline/[SOURCE]/` (a
  single-instrument source with no numeric code of its own, so the nearest
  numeric ancestor is the round folder `110`) the raw folder is `1100-raw` and
  the constructed folder is `1104-constructed`; under a numbered instrument
  folder like `1101-[SOURCE]/` they would be `11010-raw` and `11014-constructed`.
  Omit any stage a given source doesn't produce.

- **Overleaf content subfolders** inside `3-output/32-overleaf/` use `NNN-kebab-case`
  (extending `32` by one digit) for the direct children of `32-overleaf/`, and
  plain `kebab-case` for everything below that level. Reserved codes:
  - `320-settings` — shared LaTeX headers and templates called by other documents
  - `321-exhibits` — figures, tables, and other code outputs; contains
    `tables/`, `figures/`, `appendix-tables/`, and `deprecated/` (exhibits
    removed from the paper, preserved for reference — broken references to
    files here are acceptable)
  - `322-reports`
  - `323-presentations`
  - `329-manuscript` — contains `sections/`, `appendices/`, `scrap/` (unused text)

- **Spaces in folder names are not allowed**, except inside `2-code/24-analysis/241-exploratory/`
  where subfolder names are exempt from all naming conventions.

### Scripts

- **Wrangling scripts** in `2-code/21-wrangling/` are named `N-verb-noun.do` (or `.R`):
  a single-digit sequential number, then an action verb, then the data source or object.
  - e.g. `1-import-[source].do`, `2-clean-[source].do`, `3-construct-[source]-[indicator-type].do`
  - The number reflects the order in which the scripts must be run within that source folder.

- **Analysis scripts** in `2-code/24-analysis/249-main/` use plain `verb-noun.do` kebab-case
  with no numeric prefix (order is controlled by `Main.do`).
  - e.g. `balance.do`, `attrition.do`, `itt.do`, `itt-ri.do` (typical for randomized experiments —
    use a stem naming the analysis if the project isn't one)

- **Helper scripts** in `2-code/20-programs/` use `snake_case` to follow language conventions
  (R packages use underscores; Stata ado files follow Stata naming rules).

- **Exploratory scripts** in `2-code/24-analysis/241-exploratory/` are exempt from these
  conventions.

- **Legacy exceptions** — document any scripts intentionally exempted from the conventions
  above here (e.g. inherited from a predecessor project or dataset), with the reason. Do not
  rename or add these to `Main.do` unless the exception is resolved.

- **Spaces in script names are not allowed** (outside any documented legacy exceptions above).

### Datasets

All dataset names are all-lowercase kebab-case with a `.dta` extension. The name encodes
the data source, unit of observation, and pipeline stage:

1. **Import** — `[data-source]-raw.dta`

2. **Tidy** (only when the raw file contains more than one unit of observation) —
   `[data-source]-[unit-of-obs]-tidy.dta`

3. **Clean** — `[data-source]-[unit-of-obs]-clean.dta`; omit `[unit-of-obs]` when the
   source has a single natural unit

4. **Constructed** — two patterns depending on how many construction scripts exist:
   - Intermediate datasets (one per type of indicator, or one per construction script):
     `[data-source]-[unit-of-obs]-[indicator-type].dta`
   - Final combined dataset (all indicators merged):
     `[data-source]-[unit-of-obs]-constructed.dta`

5. **Analysis** — `[unit-of-analysis]-[sample].dta`

6. **Metadata** — `.md` files generated by `iesave` must share the exact same base name
   as their `.dta` counterpart (e.g. `[data-source]-raw.md` alongside `[data-source]-raw.dta`).

### Exhibits

Exhibit files (`.tex` tables, `.pdf`/`.png` figures) produced by analysis scripts use
all-lowercase kebab-case and follow the pattern:

```
[content-type]-[sample/scope]-[modifiers].[ext]
```

- `[content-type]` names what the exhibit shows, matching the stem of the analysis script
  that produces it (e.g. `balance.do` produces `balance-*.tex`).
- `[sample/scope]` identifies the unit or sample (e.g. `student`, `pooled`).
- `[modifiers]` are optional additional qualifiers such as year, arm count, or sensitivity
  label.

Exhibits that pre-date this convention or are not produced by a `249-main/` script
(figures, exploratory outputs) may keep their current names.

## Data Pipeline Stages

Each stage has a strict scope. If a task belongs to a later stage, flag it and move it.

| Stage | Script pattern | Allowed | Forbidden | Output |
|-------|---------------|---------|-----------|--------|
| 1. Import | `1-import-*` | Load file, convert data types, format IDs | Rename variables, recode, filter, merge, construct | `[source]-raw.dta` |
| 2. Tidy | `2-tidy-*` | Reshape/split when raw file has multiple units | Clean, recode, merge, construct | `[source]-[unit]-tidy.dta` |
| 3. Clean | `2-clean-*` / `3-clean-*` | Rename variables, add labels, recode sentinel values, drop exact duplicates, merge small crosswalks | Filter observations, create derived variables, merge substantive datasets | `[source]-[unit]-clean.dta` |
| 4a. Construct indicators | `3-construct-*` and higher | Create derived variables; document each choice with a comment | Merge across sources, drop variables, apply sample restrictions | `[source]-[unit]-constructed.dta`; document variables in `4-documentation/[source]-indicators.md` |
| 4b. Construct analysis dataset | | Merge sources, apply documented sample restrictions, drop unused variables | Create new derived variables | `[unit-of-analysis]-[sample].dta` |
| 5a. Exploratory analysis | `241-exploratory/` | See `241-exploratory/AGENTS.md` | | |
| 5b. Final analysis | `249-main/` | Regressions, descriptive stats, export exhibits | Construct new variables | `${tables}`, `${tables_appendix}`, or `${figures}` |

## Final analysis (`249-main/`)

Scripts in `249-main/` produce all paper exhibits. Outputs must be saved to `${tables}`, `${tables_appendix}`, or `${figures}` (inside `3-output/32-overleaf/321-exhibits/`). Tables and figures should include notes on sample, standard error calculation, and control variables when applicable.

## Key cross-script dependencies

Document any dependency where a script requires the output of another script that isn't
obvious from pipeline-stage order alone (e.g. a construction script in one source folder
merges in a file produced by a script in a different source folder, or a script must be run
manually before another). List them here as the project grows so agents and reviewers can
check that `Main.do` respects the ordering.
