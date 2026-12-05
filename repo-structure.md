# Recommended Research Repository Structure <!-- omit from toc -->

**This article documents the folder structure recommended for use in research repositories.**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Motivation](#motivation)
- [Exceptions to Structure](#exceptions-to-structure)
- [Recommended Repo Structure](#recommended-repo-structure)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

The goal of this article is to provide a bird's eye view of the recommended research repository structure.

## Motivation

The detailed repository structure provided in [Recommended Repo Structure](#recommended-repo-structure) is recommended for all research repositories. This is intended to establish uniformity across our research repositories. The ultimate goals being to

1. make our repositories easier to navigate and
2. make decisions about how to structure research material easier, quicker, and better.

## Exceptions to Structure

Since the nature of research is "to do the unexpected," deviations from the [Recommended Repo Structure](#recommended-repo-structure) will be necessary from time to time. The most common deviations are expected to include:

1. Omission of folders that are listed below (not every repo will need everything in here, especially early on).
2. Contents of the project sponsor documents folder (these are expected to vary significantly from project to project, especially if one repo houses a project sponsored by multiple entities).
3. Organization of the experiments folder (will vary based on the nature of the project and number of distinct experiments and prototypes).

> [!TIP]
> Do follow the recommended structure whenever possible. More often than not, research material will benefit from being conformed to fit this structure. A succinctly worded README file explaining rationale and file placement can do wonders to make things work.
>

## Recommended Repo Structure

All research repositories should use the following folder structure[^1]:

```markdown
research repo
│
├── README.md       (repo landing page)
├── firmware/       (archive of control algorithms and code)
│   ├── README.md
│   ├── AMDC-Firmware/      (git submodule)
│   ├── jupyter/            (collection of notebooks to operate AMDC)
│   └── project-firmware/    (AMDC firmware for this project)
│       ├── ldscript.ld
│       ├── Xilinx.spec
│       └── usr/
│           ├── blink/
│           ├── usr-app-1/
│           ⋮
│           └── usr-app-x/
│
├── experiments/    (optionally organized into subfolders, e.g. per prototype, round of experiment, project phase)
│   ├── README.md
│   ├── instrumentation/
│   │   ├── README.md       (documenting overall setup, room layout, etc.)
│   │   ├── connection-schematic.svg
│   │   ├── ground-schematic.svg
│   │   ├── equipment-1/    (optional)
│   │   │   ├── README.md       (emphasizing any customization for project)
│   │   │   └── procurement/    (rarely needed, only when unique purchases made)
│   │   ⋮
│   │   └── equipment-x/
│   ├── results/
│   │   ├── README.md       (link results to plans and reports)
│   │   ├── bp8/            (prototype specific result analysis and information)
│   │   │   ├── README.md
│   │   │   ├── jupyter/
│   │   │   └── supporting-scripts/     (e.g., scripts/functions that are used to post-process data)
│   │   ├── bp9/
│   │   ├── rl-load/
│   │   └── shared-supporting-scripts/  (e.g., shared scripts/functions used to post-process data for multiple prototypes)
│   └── test-plans/         (detailed procedures, independent of prototype)
│       ├── README.md
│       ├── plan-1.md
│       ├── plan-2.md
│       ⋮
│       └── plan-x.md
│
├── modeling/       (archive of models developed in the research)
│   ├── README.md
│   ├── elev-control-lib/   (git submodule)
│   ├── eMachPrivate/       (git submodule)
│   │   └──eMach/           (git submodule)
│   ├── analysis/           (of a design: motor, drive, filter, msc device)
│   │   ├── model-1/   
│   │   │   ├── README.md       (contents and optional nomenclature table)
│   │   │   ⋮
│   │   │   └── ...    
│   │   ├── model-2/    
│   │   ⋮
│   ├── control/            (model-based control development and simulation)
│   ├── derivations/        (models supporting derivation of theory, i.e., sympy, matlab symbolic solvers)
│   └── design/             (optimization studies, sizing scripts, etc)/
│       ├── bhcpm/
│       │   ├── separated-y4
│       │   ├── separated-y5
│       │   └── combined
│       ├── bhpm
│       └── bspm
│
├── project-sponsor-documents/  (highly dependent on project)
│   ├── README.md
│   ├── annual-reports/
│   │   ├── 2025/
│   │   ⋮   
│   │   └── 20xx/
│   └── proposal/ 
│
├── prototypes/ (design archive of prototypes used in the project)
│   ├── power-electronics/          (or named per cabinet, e.g., bp6-cabinet/, if multiple exist)
│   │   ├── README.md               (cabinet overview, ratings table, and links to key documentation)
│   │   ├── amdc-cabinet-specification.md   (AMDC pinouts, PWM indices, and sensor mappings)
│   │   ├── cabinet-schematic.pdf   (exported electrical schematic; or connection-schematic.svg)
│   │   ├── cad/
│   │   │   └── cabinet-schematic/  (KiCad source files)
│   │   └── procurement/            (follows prototype procurement structure below)
│   ├── prototype-1-name/
│   │   ├── README.md               (prototype overview, often includes nameplate)
│   │   ├── cad/
│   │   │   ├── README.md           (include revision table, design history, and SolidWorks version used)
│   │   │   ├── part.sldprt         (optionally sorted into folders)
│   │   │   ├── assy.sldasm         (optionally sorted into folders)
│   │   │   ├── drawings/
│   │   │   │   ├── *.slddrw
│   │   │   │   └── *.pdf
│   │   │   └── hardware/           (standard, off-the-shelf parts like bolts, nuts, sensors)
│   │   │       ├── *.sldprt
│   │   │       └── *.step
│   │   └── procurement/
│   │       ├── README.md           (include table summarizing all orders)
│   │       ├── bom.csv             (optional, can instead be a table embedded in README.md)
│   │       ├── major-component-1/  (rename based on component)
│   │       │   ├── README.md       (summarize specification, results of quoting process, links to key files)
│   │       │   ├── quote-1.pdf
│   │       │   ├── quote-2.pdf
│   │       │   ├── quote-3.pdf
│   │       │   ├── fabrication/    (files sent to vendor for these quotes)
│   │       │   │   ├── *.stl
│   │       │   │   ├── *.step
│   │       │   │   └── *.dxf
│   │       │   └── msc/            (optional, e.g., data sheets or manuals)
│   │       └── major-component-2/
│   ├── prototype-2-name/
│   │   ├── README.md 
│   │   └── ...
│   ⋮   
│   ├── prototype-x-name/
│   │   └── ...
│   └── shared-components/       (components used in multiple prototypes)
│       ├── README.md               (include table indicating which prototypes use each component)
│       ├── component-1-name/
│       │   └── ...                 (same as prototype folders)
│       ⋮
│       └── component-x-name/
│
├── publications/           (archive of publications)
│   ├──ECCE2025/
│   │   ├── digest/
│   │   │   ├── README.md       (use publication template)
│   │   │   └── images/
│   │   │       ├── flowchart.svg 
│   │   │       ├── pareto-front.svg
│   │   │       └── ...
│   │   └── paper/
│   │       ├── README.md
│   │       └── images/
│   ├──ITEC2026/
│   │   ├── digest/
│   │   └── paper/
│   ├──TIA2026/
│   │   ├── README.md
│   │   └── images/
│   ⋮
│   └──CONFYEAR/
│
└── reports/        (archive of engineering reports)
    ├── report-1-name/
    │   ├── README.md       (use report template)
    │   ├── optional-file.pdf
    │   ├── optional-notebook.ipynb    
    │   └── images/         (optional)
    │       ├── fun-fig-1.svg
    │       ├── fun-fig-2.svg
    │       └── ...
    ├── report-2-name/
    ⋮
    └── report-x-name/
```

All directories should contain a README file landing page. Refer to the [research-repo-template](https://github.com/Severson-Group/research-repo-template) folders detailed explanations of individual files/folders.

[^1]: Hint: you can easily generate the plaintext folder structures like this using online tools such as [tree.nathanfriend.com](https://tree.nathanfriend.com/).

## Related Issues / PRs

- [Issue #33: Document prototypes folder folder contents specification](https://github.com/Severson-Group/research-repo-template/issues/33)
- [Issue KB#292: Brainstorm ideas on KB article on creating and releasing CAD designs](https://github.com/Severson-Group/KnowledgeBase/issues/292)
- [PR #42: Document overall research repo readme structure](https://github.com/Severson-Group/research-repo-template/issues/42)
- [Issue #55: Update research repo structure for results and modeling](https://github.com/Severson-Group/research-repo-template/issues/55)

