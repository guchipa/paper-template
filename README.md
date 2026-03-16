# Academic Paper Template
This repository is a standardized template for academic research papers, presentations and associated experimental data. It is optimized for a LaTeX-based workflow and structured to maintain a clean environment for both implementation and writing.

## Directory Structure
```
.
├── data/           # Raw and processed experimental data.
├── docs/           # Reference materials, related papers, and literature.
├── paper/          # LaTeX source files for the manuscript.
│   ├── out/        # Temporary auxiliary files generated during compilation.
│   └── style/      # LaTeX class files (.cls), style files (.sty), and bibliography styles (.bst).
├── samples/        # Original templates and documentation provided by the conference/journal.
├── scripts/        # Data analysis, visualization, and utility scripts (e.g., Python, R).
├── slides/         # Presentation materials (e.g., PDF, Keynote, Marp).
├── .gitignore      # Standard LaTeX and OS-specific ignore rules.
└── .vscode/        # Workspace-specific settings (e.g., LaTeX Workshop configuration).
```

## Directory Roles & Usage
- `data/`: Store any data used for validation or results. Avoid tracking large binary files directly in Git (use Git LFS if necessary).
- `docs/`: Keep your reference PDFs or notes here to centralize your research context.
- `paper/`: The main working directory for your manuscript
  - Use `paper/out` to store build artifacts (aux, log, out, etc.) to keep the root directory clean.
  - Place the conference-specific formatting files in `paper/style/.`
- `samples/`: Keeps the original, unmodified conference templates as a reference to ensure formatting compliance.
- `scripts/`: Use this for reproducibility. Scripts that generate the figures used in the paper should be placed here.
- `slides/`: Dedicated folder for oral presentation materials.

