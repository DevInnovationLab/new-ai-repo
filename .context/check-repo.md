# Repository Check

## Known Issues

Document issues here that are known, accepted, and should not be re-flagged as new findings
by future checks. The subsections below are categories that have come up in past projects —
delete any that don't apply yet and add new ones (or new entries within them) as issues are
found. Each entry should say what the issue is, where, and why it's acceptable to leave as is.

### Undocumented producing scripts
Exhibits or outputs with no producing script in the repo (e.g. a manually created figure or
diagram) — note that they should not be regenerated from code.

### Legacy files
Files kept for reference that are exempt from current conventions or may contain broken
references, and why they're being kept rather than fixed or removed.

### Incomplete pipeline coverage in `Main.do`
Wrangling or analysis scripts that exist in the repo but are not yet called in `Main.do`,
with the reason (e.g. the pipeline for that source is still in progress).

### Incomplete script headers
Scripts with a missing or incomplete header, and what's missing.

### Missing documentation
Datasets, indicator-construction scripts, or design decisions that should have accompanying
documentation in `4-documentation/` but don't yet.

### Naming convention gaps
Folders or script categories not yet covered by the Naming Conventions in `2-code/AGENTS.md`.

---

When asked to check or update the repository, perform all of the following checks. Naming conventions, style guide, pipeline stage rules, and file dependencies are in `2-code/AGENTS.md`. Exhibit requirements are in `2-code/24-analysis/249-main/AGENTS.md`.

1. **Folder structure** — compare the current directory tree against the
   Repository Structure section in the root `AGENTS.md` and update it if anything has changed
   (new folders, renamed folders, removed folders).

2. **Main script coverage** — open `Main.do` and verify:
   - Every data processing script in `2-code/21-wrangling/` is called in the
     `wrangling` block (or explicitly commented out with a reason).
   - Every final analysis script in `2-code/24-analysis/249-main/` is called
     in the `analysis` block (or explicitly commented out with a reason).
   - The globals for input/output paths defined in `Main.do` match the paths
     used in each called script's header. Flag any mismatch or missing entry.

3. **File dependencies** — verify that the input/output paths declared in
   script headers match the actual files on disk. Flag any header that points
   to a path that no longer exists or that omits a file the script actually
   reads or writes.

4. **Broken dependencies** — cross-check all path references across scripts
   and tex files against what actually exists on disk:
   - In do-files: every `use`, `merge … using`, `do`, `parallel do`,
     `includefile`, `savetex`, `file open … using`, and `save` path.
   - In tex files: every `\input`, `\include`, and `\includegraphics` path.
   - Compare against the File Dependencies section in `2-code/AGENTS.md` as a
     starting point, but also check any paths not listed there.
   Present the full list of broken references to the user and ask which ones
   to fix before making any changes.

5. **Unmatched data folders** — compare every source subfolder of `1-data/`
   (nested under `10-crosswalks/`, `11-primary/` — including its round
   subfolders — and `12-secondary/`) against the corresponding subfolder of
   `2-code/21-wrangling/`. Flag any `1-data/` folder that has no corresponding
   wrangling folder (no script is known to produce it) and add it to the Known
   Issues section in the root `AGENTS.md` until it is resolved.

6. **Naming conventions** — check every folder and script against the Naming
   Conventions section in `2-code/AGENTS.md`. Flag any violation. Present
   violations to the user and ask which to fix before renaming anything.

7. **Style guide compliance** — check that all scripts have a standard header
   (title, description, inputs, outputs, author). Flag scripts that are missing
   a header or whose header is incomplete.

8. **Dataset metadata** — for every constructed dataset saved to `1-data/`,
   confirm that a corresponding metadata file (variable labels, source, and
   construction notes) exists in `4-documentation/`. Flag any dataset that
   lacks metadata.

9. **Variable coverage** — for each analysis dataset (stage 4b output, saved to
   `1-data/19-analysis/194-constructed/`), cross-check variables against all analysis scripts
   in `2-code/24-analysis/249-main/` that use it:
   - Read the `.md` metadata sidecar to get the full variable list.
   - Scan every analysis script for variable references (`use`, `merge … using`,
     regression variable lists, `global` macros expanded in context).
   - **Flag any variable referenced in an analysis script that is not present in
     the dataset** — this is a broken dependency that will cause a runtime error.
   - **Flag any variable in the dataset that is not referenced in any analysis
     script** — this variable should be removed from the stage 4b construction
     script to keep the analysis dataset lean.
   Present both lists to the user before making any changes.

10. **Documentation gaps** — review `4-documentation/` and flag any of the
    following that are missing or out of date:
    - A data sources file (`4-documentation/40-data-sources.md`) documenting the
      origin, provider, and access instructions for each raw data source
    - A data dictionary covering variable definitions, labels, and sources for
      each constructed dataset
    - An indicator definitions file for each stage 4a construction script, generated
      from script comments. If the script has no comments documenting construction
      choices, ask the user for the relevant documentation before proceeding.
    - Cleaning decision notes for major wrangling scripts
    - If the project is a randomized experiment: a description of the randomization
      design, and why standard randomization inference tools (e.g. `ritest`) could
      not be used, if applicable
    - Any other institutional knowledge that exists only in script comments

11. **Exhibit notes** — see `2-code/24-analysis/249-main/AGENTS.md` for requirements.
    For every table and figure in `3-output/32-overleaf/321-exhibits/`, verify that
    the producing script documents the model specification, sample, and indicator
    definitions. Flag any exhibit whose script does not cover all three.

12. **Contributing guidelines** — verify that the current branch follows `CONTRIBUTING.md`:
    - Branch was made from `main` (not from another feature branch).
    - Binary data files (`.dta`, `.csv`, raw inputs) are not staged or committed.
    - Every dataset saved in this branch uses `iesave` (Stata) or `write_meta()` (R), so a
      `.md` sidecar was generated and committed alongside the script change.
    - Output files updated by scripts in this branch are committed (so Overleaf stays in sync).
    - Scripts added or modified follow the style guide and naming conventions in `2-code/AGENTS.md` —
      `AGENTS.md` is the single source of truth; `CONTRIBUTING.md` references it rather than
      duplicating rules. Flag any standard that appears in both files with different wording.
