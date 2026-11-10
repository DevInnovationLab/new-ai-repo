# Final Analysis (249-main/)

This file is auto-loaded when working in `2-code/24-analysis/249-main/`. See `2-code/AGENTS.md` for naming conventions and pipeline stage rules that apply here (no numeric prefix, `verb-noun.do` naming, no new derived variables).

## Scope

Scripts here run regressions and descriptive statistics and export exhibits. They must not construct new variables — if a needed variable doesn't exist in the analysis dataset, add it in the relevant stage 4a/4b construction script instead and flag it rather than deriving it here.

## Exhibit requirements

Every table and figure produced by a script in this folder must document, in the script itself (as a header block or inline comments near the export call), all three of:

- **Model specification** — the estimating equation or command, including fixed effects, clustering, and any weights
- **Sample** — the exact sample restriction applied (e.g. which observations are dropped and why), matching what's reflected in the exhibit's `[sample/scope]` name component
- **Indicator definitions** — how each outcome/control variable is defined, or a pointer to where it's defined (e.g. the stage 4a construction script, or its entry in `4-documentation/[source]-indicators.md`)

When checking the repository, flag any exhibit whose producing script does not cover all three (see `.context/check-repo.md`, item 11).

## Output paths

Save all outputs to `3-output/32-overleaf/321-exhibits/`, under `tables/`, `appendix-tables/`, or `figures/` as appropriate. Do not write outputs anywhere else, and never edit them directly in Overleaf.
