# Contributing

## Setting up on a new computer

1. Clone the repository
2. Request Box access and sync the `[project-slug]/` folder locally
3. Open `Main.do` and add a username block with your local paths:
   ```stata
   if "`c(username)'"== "yourusername" {
       global github   "/path/to/[project-slug]"
       global box      "/path/to/Box/[project-slug]"
   }
   ```
4. Stata v15.1 or higher is required. Ado files are in `2-code/20-programs/ado/` and are picked up automatically by `Main.do`
5. R packages are managed with `pacman` and installed automatically on first run
6. For AI-assisted development, use a Desktop assistant. `AGENTS.md` is picked up automatically when you open the repo. For user-specific context, create an `AGENTS.local.md` file in the repo root — it is gitignored and loaded automatically alongside `AGENTS.md`. Examples of what to put there:
   ```markdown
   ## Local setup
   My Box folder is at `/Users/yourname/Library/CloudStorage/Box-Box/[project-slug]`.

   ## Current focus
   Working on the `[SOURCE]` pipeline. Ignore incomplete script headers in `21-wrangling/[SOURCE]/` for now.

   ## Preferences
   Always confirm before renaming files.
   ```

## Running the pipeline

Open `Main.do` in Stata and set the `wrangling` and `analysis` locals to select which blocks to run. Individual scripts within each block can be commented out to run selectively. Time-consuming scripts should be commented out by default and explicitly commented in before running.

## Branching

- Always branch from `main`
- One feature or fix per branch
- Use kebab-case branch names that describe the change (e.g. `add-attrition-table`, `fix-balance-paths`)
- Never commit directly to `main`

## Before opening a pull request

Ask your AI assistant to **check the repository** and resolve all flagged issues. This verifies folder structure, script coverage in `Main.do`, file dependencies, naming conventions, and broken paths. The full checklist is in `.context/check-repo.md`.

## Opening a pull request

- Open a PR against `main`
- Tag `[PI name]` and/or another RA for review
- Do not merge your own PRs — let the reviewer do it

## Data and outputs

- Never commit `.dta` or other binary data files — these live in Box
- Always use `iesave` (Stata) or `write_meta()` (R) when saving constructed datasets, so that `.md` metadata sidecars are generated and committed alongside your code changes
- Commit output files (tables and figures in `3-output/32-overleaf/321-exhibits/`) when they are updated by a script — they are tracked in git so Overleaf stays in sync

## Style

Follow the naming conventions and style guides documented in `2-code/AGENTS.md`. AI agents will flag violations when you ask them to check the repository.

## Data pipeline stages

All data processing scripts follow a seven-stage pipeline (Import → Tidy → Clean → 4a Construct indicators → 4b Construct analysis dataset). The authoritative definition of each stage — including allowed tasks, forbidden tasks, output conventions, and documentation requirements — is in `2-code/AGENTS.md` under **Data Pipeline Stages**.
