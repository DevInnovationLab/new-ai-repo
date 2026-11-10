# Agent Instructions

## Data Source of Truth

For data variable names, labels, and file contents, treat the Box data files as the source of truth. In particular, the constructed `.dta` files in Box should be assumed to align with the `main` branch, while checked-in metadata files or another working branch may lag behind. When there is a mismatch, inspect the Box `.dta` file directly before changing analysis code.

For canonical analysis-code definitions, specifications, and globals, use the `main` branch as the source of truth unless the user explicitly says otherwise.

## Data Storage

Binary data files (`.dta`, `.csv`, raw inputs) are stored in Box and are **not tracked in git**. Git tracks only code and the `.md` metadata files generated alongside each constructed dataset.

The Box folder `[project-slug]/1-data/` mirrors the structure of `1-data/` in the repository (this is what `${data_box}` resolves to via `${box}/1-data`). When adding a new dataset, create the corresponding subfolder in both locations using the same name.

## Repository Structure

Replace `[SOURCE-N]` below with the project's actual data source names (see naming conventions in `2-code/AGENTS.md`). Remove `22-power/`, `23-randomization/`, and their documentation counterparts if the project is not a randomized experiment. Every data collection exercise under `11-primary/` gets its own folder, even if there is only one (use `110-baseline` by default; add more as further exercises happen).

```
1-data/                        — data files (not tracked in git; live in Box)
  10-crosswalks/               — crosswalks/IDs linking multiple sources, if applicable
    100-treatment-assignment/   — treatment assignment/randomization results
  11-primary/                  — primary data sources (collected for this project)
    110-baseline/               — baseline round
      [SOURCE-1]/{1100-raw,1101-deidentified,1103-clean,1104-constructed}/
    119-endline/                — endline round (111–118 open for additional rounds, e.g. midline)
      [SOURCE-1]/{1190-raw,1191-deidentified,1193-clean,1194-constructed}/
  12-secondary/                — secondary/administrative data sources
    [SOURCE-2]/{120-raw,123-clean,124-constructed}/
  19-analysis/                 — the final analysis-ready dataset(s)
    194-constructed/

2-code/                        — all scripts; see 2-code/AGENTS.md for conventions
  20-programs/                 — reusable programs
    ado/                       — Stata ado files
    funs/                      — R helper functions
  21-wrangling/                — data processing; mirrors 1-data/'s reserved-code structure
    10-crosswalks/
    11-primary/
      110-baseline/
        [SOURCE-1]/
      119-endline/
        [SOURCE-1]/
    12-secondary/
      [SOURCE-2]/
    19-analysis/                — scripts producing the final analysis dataset (stage 4b)
  22-power/                    — power calculations (randomized experiments only)
  23-randomization/            — randomization scripts and placebo assignments (randomized experiments only)
  24-analysis/                 — analysis scripts
    241-exploratory/           — exploratory analysis; see 241-exploratory/AGENTS.md
    249-main/                  — final paper analysis; see 249-main/AGENTS.md

3-output/                      — outputs
  31-notebooks/                — rendered Rmd notebooks
  32-overleaf/                 — files synced to Overleaf via the main branch; manuscript text and LaTeX configuration may be edited in Overleaf directly, but tables and figures must be exported from scripts and committed to 321-exhibits/ — never edited in Overleaf
    320-settings/               — shared LaTeX headers and templates called by other documents
    321-exhibits/                — figures, tables, and other code outputs
      tables/
      figures/
      appendix-tables/
      deprecated/              — exhibits removed from the paper; preserved for reference; broken Overleaf references to files here are acceptable
    322-reports/
    323-presentations/
    329-manuscript/            — sections/, appendices/, scrap/ (unused text)

4-documentation/               — project documentation
  40-data-sources.md           — origin, provider, and access instructions for each raw source
  41-data/                     — data documentation
    411-wrangling/             — cleaning decisions and indicator definitions, one file per source
    412-data-dictionaries/     — data dictionaries for constructed datasets
  42-power/                    — power calculation documentation (randomized experiments only)
  43-randomization/            — randomization design documentation (randomized experiments only)
  44-analysis.md               — analysis documentation (e.g. randomization inference design, if applicable)
```

## Personal context

At the start of each session, check whether a file named `AGENTS.local.md` exists in the repo root. If it does, read and apply it. It contains user-specific context (local paths, personal preferences, in-progress notes) that is not committed to git.

## Checking Repository

When asked to check the repository, follow the checklist in `.context/check-repo.md`.
