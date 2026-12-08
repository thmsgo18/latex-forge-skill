# Command reference

Full reference for the [`latex-forge`](https://github.com/thmsgo18/latex-forge) CLI.

## Project lifecycle

| Command | Description |
|---|---|
| `latex-forge create --name N --template T --output DIR [--repo create\|existing\|none] [--repo-name R] [--visibility private\|public] [--sharing full\|pdf-only] [--build-before-commit] [--skip-packages]` | Create a project. All flags optional; omitted ones are prompted interactively (avoid that from a script — always pass `--name`, `--template` and `--repo`). `--repo create` initializes git and creates a GitHub repository via `gh`; `existing` leaves git alone (folder already versioned); `none` (default) stays local. On a light TinyTeX, the template's LaTeX packages are installed right away unless `--skip-packages`. |
| `latex-forge build [DIR] [--clean] [--verbose]` | Compile to PDF with `latexmk`. Installs missing LaTeX packages, fonts and bibliography styles via `tlmgr` and recompiles, when the distribution allows it (TinyTeX); otherwise prints the `sudo tlmgr install` command. `--clean` removes `build/` first. `--verbose` shows full `latexmk` output (default: errors only). |
| `latex-forge watch [DIR] [--verbose]` | Recompile on every save (`latexmk -pvc`). Long-running — only use it if the user explicitly wants continuous compilation, and run it in the background. |
| `latex-forge export [DIR] [--output FILE]` | Bundle sources + compiled PDF into a ZIP for submission. Default output: `<project>-export.zip` next to the project. |
| `latex-forge rename [OLD] NEW` | Rename a project: folder, main `.tex` file, and build artifacts. Run from the parent directory with both names, or from inside the project with just the new name. |

## Templates

| Command | Description |
|---|---|
| `latex-forge list-templates` | List the 6 built-in templates with descriptions. |
| `latex-forge template list [--json]` | List built-in + user-installed templates. |
| `latex-forge template install SOURCE [--name N] [--force] [--engine E]` | Install a template from a GitHub URL (repo or `tree/branch/subdir`), a ZIP URL, a local `.zip`, or a local folder. `--engine {lualatex,xelatex,pdflatex}` declares the engine if the template doesn't already (writes `latexforge.toml`). |
| `latex-forge template update [NAME] [--json]` | Update installed gallery templates to their latest version (updates all if `NAME` omitted). |
| `latex-forge template remove NAME` | Remove a user-installed template. |

### Installing a custom template

Any source with a `main.tex` at its root works:

```bash
latex-forge template install https://github.com/someone/their-template
latex-forge template install ~/my-templates/lab-notes --name lab-notes
latex-forge template install https://github.com/someone/their-template --engine xelatex
```

For the template to also get profile auto-fill (title, authors, university...),
its `frontmatter/metadata.tex` should use the standard placeholder commands —
see [Profile](#profile) below. This is optional; without it the template still
installs and compiles, just without auto-fill.

## Environment

| Command | Description |
|---|---|
| `latex-forge setup [--check-only] [--skip-extensions] [--install-tex] [--tex light\|full\|system] [--yes] [--verify]` | Check/set up the environment: LaTeX toolchain and VS Code extensions. `--install-tex` installs LaTeX if missing: `light` (default) = TinyTeX in the home folder, ~500 MB, no admin rights, packages added on demand; `full` = all of TeX Live, ~2 GB; `system` = package manager, needs the user's admin password in a terminal (never run it yourself). Ask the user before installing. `--yes` never prompts; `--verify` compiles a test document. Also `--reinstall-tex` (after a new TeX Live year) and `--remove-tex`. |
| `latex-forge diagnose [--json]` | Health check: latex-forge version and how it's installed (`cli_install`), the LaTeX distribution (`tex_distribution`: kind, label, location, `can_install_packages`), engines, `latexmk`, `biber`, GitHub CLI, profile, defaults. Exit code 1 if LaTeX or latexmk is missing. Use `--json` to parse programmatically. |
| `latex-forge completion [--shell SHELL]` | Print shell completion code for bash/zsh/fish. |
| `latex-forge --version` | Show the installed CLI version. |

## Profile

`~/.latex-forge/profile.toml` stores personal info that auto-fills new
projects (title page, contact details, etc.). `latex-forge profile set` is
**interactive only** (it requires a TTY) — from a Claude session, write the
file directly instead, using the schema below, then run `latex-forge create`
as usual (it reads the profile automatically).

| Key | Section | Meaning |
|---|---|---|
| `first_name` | identity | First name |
| `last_name` | identity | Last name |
| `email` | identity | Email |
| `phone` | identity | Phone |
| `website` | identity | Website |
| `github` | online | GitHub username |
| `linkedin` | online | LinkedIn username |
| `university` | academic | University |
| `faculty` | academic | Faculty / UFR |
| `program` | academic | Program / Formation |
| `supervisor` | academic | Supervisor |
| `company` | professional | Company |
| `department` | professional | Department / Service |
| `job_title` | professional | Job title |
| `university_id` | logos | Institution in the logo catalogue (set it with `latex-forge logo use`) |
| `faculty_id` | logos | Component (UFR, faculty, IUT...) of that institution |
| `custom_logos_dir` | logos | Folder of the user's own logos (default `~/.latex-forge/logos/custom`) |
| `company_logo` | logos | File name, in that folder, that fills `\companylogo` |

Example:

```toml
first_name = "Alice"
last_name = "Martin"
email = "alice.martin@example.com"

github = "alice-martin"

university = "Example University"
program = "Master of Computer Science"
supervisor = "Pr. Sophie Lefebvre"
```

Other commands:

| Command | Description |
|---|---|
| `latex-forge profile show` | Display the current profile. |
| `latex-forge profile clear` | Delete the profile file. |

## Logos

Institution logos (universities and their UFR, faculties, IUT...) come from
the catalogue in the gallery repository (`logos/`, indexed by `logos.json`).
Once the profile points at an institution, every new project gets its logos
in `assets/logos/` — `university.<ext>` (default variant),
`university-black.<ext>` / `university-white.<ext>`, `faculty.<ext>` — and
`frontmatter/metadata.tex` points `\universitylogo` / `\facultylogo` at them.
Files of the user's own logos folder are copied too; the main one fills
`\companylogo`. Without an institution in the profile, no institution logo
is added (the template shows a "University logo" box).

All these commands are non-interactive: no terminal prompt is needed.

| Command | Description |
|---|---|
| `latex-forge logo search <words…> [--json]` | Find institutions and components (accents, case, acronyms and former names are matched). Each result has a ref: `<institution>` or `<institution>/<component>`. |
| `latex-forge logo list [--country fr] [--city Paris] [--json]` | Whole catalogue; `--json` includes components and logo URLs. |
| `latex-forge logo show <ref> [--json]` | Variants and components of an institution. |
| `latex-forge logo use <ref>` / `--none` | Choose the institution (and component) in the profile, for every new project. Also sets `university` / `faculty` to the official names. |
| `latex-forge logo add <ref> [--project DIR] [--json]` | Put an institution's logos into an existing project (replaces the previous `university*` / `faculty*` files) and update `\universitylogo` / `\facultylogo`. |
| `latex-forge logo custom add <files…>` / `list [--json]` / `remove <name>` | Manage the user's own logos (PDF, PNG, JPG — convert SVG to PDF first). |
| `latex-forge logo update` | Download the catalogue index again (it is cached for 24 h). |

If the user's institution isn't in the catalogue, point them to
<https://github.com/thmsgo18/latex-forge-gallery/issues/new?template=logo-request.yml>
or put their logo file in `assets/logos/` and set `\universitylogo` to its
file name. Never draw, recolour or download an institution's logo yourself.

## Configuration

`~/.latex-forge.toml` sets defaults used when flags are omitted:

```toml
default_template = "project-report-en"
default_output_dir = "~/Documents/projects"
```

| Key | Description |
|---|---|
| `default_template` | Template used when `--template` is omitted |
| `default_output_dir` | Output directory used when `--output` is omitted |

## Generated project structure

```
my-project/
├── my-project.tex            <- main file (named after the project)
├── frontmatter/
│   ├── metadata.tex          <- title, authors, course (start here)
│   └── toc.tex
├── sections/                 <- one .tex file per section
├── backmatter/                <- acknowledgements, appendices
├── bibliography/
│   └── references.bib
├── figures/  images/  assets/logos/
├── styles/packages/           <- embedded styles, do not edit
├── .vscode/                   <- pre-configured for live PDF preview
├── GETTING_STARTED.md         <- guide for the user
├── AGENTS.md                  <- briefing for AI assistants — read first
└── .gitignore
```

Every project is fully self-contained: it compiles, shares, and versions
independently, with no dependency on the `latex-forge` repo itself.
