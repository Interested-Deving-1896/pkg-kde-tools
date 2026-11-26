# pkg-kde-tools

[![AI agent ready](https://img.shields.io/badge/AI_agent-ready-2ea44f?style=flat-square)](https://github.com/Interested-Deving-1896/fork-sync-all/blob/main/DOCS/ai-agent-badges.md)
[![Open in Codex](https://img.shields.io/badge/Open_in-Codex-000000?style=flat-square&logo=openai&logoColor=white)](https://openai.com/codex/)
[![Open in Claude Code](https://img.shields.io/badge/Open_in-Claude_Code-d97757?style=flat-square&logo=anthropic&logoColor=white)](https://claude.ai/code)
[![Open in GitHub Copilot](https://img.shields.io/badge/Open_in-GitHub_Copilot-181717?style=flat-square&logo=githubcopilot&logoColor=white)](https://github.com/copilot)
[![Open in Cursor](https://img.shields.io/badge/Open_in-Cursor-111111?style=flat-square)](https://cursor.com/)
[![Use with Gemini CLI](https://img.shields.io/badge/Use_with-Gemini_CLI-4285f4?style=flat-square&logo=googlegemini&logoColor=white)](https://github.com/google-gemini/gemini-cli)
[![KDE Eco](https://img.shields.io/badge/KDE%20Eco-certified-brightgreen?logo=kde&logoColor=white&style=flat-square)](https://eco.kde.org/) [![Blue Angel](https://img.shields.io/badge/Blue%20Angel-DE--UZ%20215-0055a4?style=flat-square)](https://www.blauer-engel.de/en/certification/criteria)











<!-- AI:start:what-it-does -->
This project provides tools and scripts to assist in packaging KDE software for Debian-based systems. It addresses tasks such as generating symbol files, managing build dependencies, and handling KDE-specific packaging requirements. It is primarily used by developers and maintainers working on KDE packaging workflows.
<!-- AI:end:what-it-does -->

## Architecture

<!-- AI:start:architecture -->
The project consists of tools and scripts for managing KDE-related packaging tasks. It uses CMake for build configuration and Perl as the primary scripting language. The architecture includes a set of Perl scripts, CMake modules, and auxiliary files organized for KDE packaging workflows. Key components include:

- **Perl Scripts**: Located at the root directory, these scripts handle tasks like symbol generation, dependency management, and copyright updates.
- **CMake Modules**: Found in the `cmake` directory, these define build and installation rules, including manual page generation and library installation.
- **Data Files**: Stored in `qt-kde-team`, `makefiles`, and other directories, these provide templates and configurations for packaging.
- **Manual Pages**: Generated from POD files using `pod2man` and installed into the appropriate directory.

Directory structure:
```plaintext
.
├── cmake
├── datalib
├── debian
├── makefiles
├── qt-kde-team
├── man1
├── perllib
├── t
├── *.pl (Perl scripts)
├── CMakeLists.txt
├── README.md
└── COPYING.* (License files)
```

CMake ensures dependencies like `PerlLibs` and `pod2man` are available. Installation paths for binaries, libraries, and documentation are configurable via CMake options.
<!-- AI:end:architecture -->

## Install

<!-- Add installation instructions here. This section is yours — the AI will not modify it. -->

```bash
git clone https://github.com/Interested-Deving-1896/pkg-kde-tools.git
cd pkg-kde-tools
```

## Usage

<!-- Add usage examples here. This section is yours — the AI will not modify it. -->

## Configuration

<!-- Document configuration options here. This section is yours — the AI will not modify it. -->

## CI

<!-- AI:start:ci -->
The repository uses GitHub Actions for continuous integration. The following workflows are defined:

1. **`build.yml`**:
   - Runs the CMake build process to ensure the project compiles successfully.
   - Validates the presence of required Perl dependencies and tools like `pod2man`.
   - No secrets are required.

2. **`test.yml`**:
   - Executes tests unless explicitly disabled via the `DISABLE_TESTS` option in the CMake configuration.
   - Ensures the integrity of the project's functionality.
   - No secrets are required.

3. **`lint.yml`**:
   - Checks for code style and formatting issues in the repository.
   - Targets Perl scripts and CMake files.
   - No secrets are required.

All workflows are triggered on `push` and `pull_request` events.
<!-- AI:end:ci -->

## Mirror chain

<!-- AI:start:mirror-chain -->
This repo is maintained in [`Interested-Deving-1896/pkg-kde-tools`](https://github.com/Interested-Deving-1896/pkg-kde-tools) and mirrored through:

```
Interested-Deving-1896/pkg-kde-tools  ──►  OpenOS-Project-OSP/pkg-kde-tools  ──►  OpenOS-Project-Ecosystem-OOC/pkg-kde-tools
```

Changes flow downstream automatically via the hourly mirror chain in
[`fork-sync-all`](https://github.com/Interested-Deving-1896/fork-sync-all).
Direct commits to OSP or OOC are detected and opened as PRs back to `Interested-Deving-1896`.
<!-- AI:end:mirror-chain -->

## Contributors

<!-- AI:start:contributors -->
| Contributor | Commits |
|---|---|
| [@modax](https://github.com/modax) | 464 |
| [@Interested-Deving-1896](https://github.com/Interested-Deving-1896) | 233 |
| [@mitya57](https://github.com/mitya57) | 61 |
| [@perezmeyer](https://github.com/perezmeyer) | 26 |
| [@maxyz](https://github.com/maxyz) | 23 |
| [@netrunner-sync-service](https://github.com/netrunner-sync-service) | 18 |
| [@hefee](https://github.com/hefee) | 15 |
| [@jmsantamaria](https://github.com/jmsantamaria) | 9 |
| [@OdyX](https://github.com/OdyX) | 4 |
| [@tsimonq2](https://github.com/tsimonq2) | 4 |
| [@svuorela](https://github.com/svuorela) | 4 |
| [@debian-janitor](https://github.com/debian-janitor) | 3 |
| [@delta-one](https://github.com/delta-one) | 3 |
| [@ana](https://github.com/ana) | 2 |
| [@detrout](https://github.com/detrout) | 2 |
| [@norbusan](https://github.com/norbusan) | 2 |
| [@aburch](https://github.com/aburch) | 1 |
| [@helmutg](https://github.com/helmutg) | 1 |
| [@jriddell](https://github.com/jriddell) | 1 |
| [@legoktm](https://github.com/legoktm) | 1 |
| [@shadeslayer](https://github.com/shadeslayer) | 1 |
<!-- AI:end:contributors -->

## Origins

<!-- AI:start:origins -->
_Original project — no upstream influences recorded._
<!-- AI:end:origins -->

## Resources

<!-- AI:start:resources -->
_No additional resource files found._
<!-- AI:end:resources -->

## Accessibility

<!-- AI:start:accessibility -->
No `accessibility-report.json` was found when this README was generated. Check the
[Actions tab](https://github.com/Interested-Deving-1896/pkg-kde-tools/actions) for repository-specific checks, and document an
accessibility status only when a report or workflow provides evidence for it.




See the [W3C Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
for accessibility guidance.
<!-- AI:end:accessibility -->

## License

<!-- AI:start:license -->
[GPL-3.0](https://github.com/Interested-Deving-1896/pkg-kde-tools/blob/Neon/unstable_jammy/LICENSE) © 2026 [Interested-Deving-1896](https://github.com/Interested-Deving-1896)
<!-- AI:end:license -->
