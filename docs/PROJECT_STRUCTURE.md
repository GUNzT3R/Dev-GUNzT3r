# Project Structure Guide

Use this layout as a starting point. Add folders only when a project needs them.

```text
Dev-GUNzT3r/
├── assets/                 # Shared images and visual assets
├── projects/
│   └── project-name/
│       ├── src/             # Application source
│       ├── tests/           # Automated tests
│       ├── docs/            # Project-specific documentation
│       ├── .env.example     # Safe configuration template
│       └── README.md        # Setup and usage
├── docs/                    # Workspace-wide documentation
├── .github/
│   └── ISSUE_TEMPLATE/      # Issue templates
├── .gitignore
├── CONTRIBUTING.md
└── README.md
```

## Guidance

- Keep independent projects inside `projects/`.
- Give each project its own README and dependency manifest.
- Do not commit build outputs, dependencies, local settings, or secrets.
- Prefer small, focused commits and descriptive branch names.
