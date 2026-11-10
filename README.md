# [Project Name]

> This is a lab template repo. Copy it to start a new project, then replace bracketed
> placeholders (like the title above) with the specifics of the new project and delete
> this note.

## Data

Binary data files (`.dta`, `.csv`, raw inputs) are stored in Box (`[project-slug]/1-data/`) and are **not tracked in git**. Git tracks code and the `.md` metadata sidecars generated alongside each constructed dataset. Box access is required to run the pipeline.

## Repository structure

```
1-data/          metadata files for datasets stored in Box
2-code/          all scripts (Stata and R)
3-output/        tables, figures, and Overleaf-synced files
4-documentation/ project documentation
```

See `AGENTS.md` for the full folder map and `2-code/AGENTS.md` for naming conventions.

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
6. For AI-assisted development, install Claude Code — `AGENTS.md` is picked up automatically when you open the repo

## Running the pipeline

`Main.do` (repo root) is the single entry point for the full pipeline. Run it from the repo root in Stata. It defines all path globals and then calls individual scripts in order.

Two locals at the top of the run section control which blocks execute:

```stata
local wrangling 1   // set to 1 to run data processing scripts
local analysis  1   // set to 1 to run final analysis scripts
```

Set both to `0` to load globals only (useful when running a single downstream script interactively). Individual scripts inside a block can be commented out to skip them without disabling the whole block. Time-consuming scripts should be commented out by default and explicitly commented in before running.

## Working with AI agents

This repo is set up for AI-assisted development. `AGENTS.md` contains instructions that tell AI coding assistants (Claude Code, GitHub Copilot, etc.) how to work in this codebase. The agents handle:

- **Naming conventions** — datasets, scripts, folders, and exhibits all follow documented patterns; the agent will flag violations and apply the correct names
- **Folder organization** — the agent knows where new scripts, datasets, and outputs belong and will place them in the right location
- **Style guides** — new Stata scripts get a standard header, path globals, `iesave` for dataset saving, and outputs routed to `${tables}` or `${figures}`; new R scripts follow the tidyverse style guide and use `write_meta()`

### Personal context

`AGENTS.md` is shared and committed — it contains conventions that apply to everyone. For anything user-specific (your local Box path, personal preferences, in-progress notes), create an `AGENTS.local.md` file in the repo root. It is gitignored and will be loaded automatically by AI agents alongside `AGENTS.md`.

### Creating new files

Ask your AI assistant to create a new script or dataset and it will apply the correct template, naming convention, and folder location automatically.

### Before opening a pull request

Ask your AI assistant to **check the repository**. It will verify:

- Folder structure matches the documented layout
- All wrangling and analysis scripts are covered in `Main.do`
- File dependencies are not broken
- Naming conventions are followed
- Scripts have complete headers

Resolve any flagged issues before requesting a review.

## Overleaf

The entire repository is synced with the Overleaf project via the `main` branch. Edits to manuscript text and LaTeX configuration can be made directly in Overleaf or by pushing to `main`. Tables and figures should not be edited in Overleaf — they are exported from scripts already formatted and committed to `3-output/32-overleaf/321-exhibits/`.

List the current, actively-maintained section files here (e.g. `[section-1].tex`, `[section-2].tex`) and note separately which files in `329-manuscript/sections/` are legacy and may contain broken references.

## Style guides

- **R** — [tidyverse style guide](https://style.tidyverse.org/)
- **Stata** — [DIME Analytics Stata style guide](https://worldbank.github.io/dime-data-handbook/coding.html)

## Contributing

Branch from `main`, one feature per branch, PR reviewed before merge.
