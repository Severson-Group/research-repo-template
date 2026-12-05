# Template Research Repository <!-- omit from toc -->

This repository documents a complete system for using git and GitHub to manage a research project.

## Table of Contents <!-- omit from toc -->

- [1. Purpose of Repository](#1-purpose-of-repository)
- [2. How to Create New Research Repositories From This Template](#2-how-to-create-new-research-repositories-from-this-template)
- [3. GitHub Projects, Repo Structure, and Naming Conventions](#3-github-projects-repo-structure-and-naming-conventions)
  - [3.1 GitHub Usage](#31-github-usage)
  - [3.2 Folder Structure](#32-folder-structure)
  - [3.3 File Naming, Contents, and Size](#33-file-naming-contents-and-size)
- [4. Git](#4-git)
  - [4.1 Basic Git Usage](#41-basic-git-usage)
  - [4.2 Submodules](#42-submodules)
- [5. Markdown Development Settings](#5-markdown-development-settings)
  - [5.1 Visual Studio Code markdownlint Extension](#51-visual-studio-code-markdownlint-extension)
  - [5.2 Managing Markdown Links in VS Code](#52-managing-markdown-links-in-vs-code)
- [6. Python Usage](#6-python-usage)
  - [6.1 Initial Setup](#61-initial-setup)
  - [6.2 Activating the Environment \& VS Code Configuration](#62-activating-the-environment--vs-code-configuration)
  - [6.3 Updating the Environment](#63-updating-the-environment)
- [7. Related Issues / PRs](#7-related-issues--prs)

## 1. Purpose of Repository

This repository is intended to document the [eLev Lab](https://elev.umn.edu/) approach to using git and GitHub to manage research projects. The repository also serves as a template that can be cloned to create new project repositories.

## 2. How to Create New Research Repositories From This Template

Follow the instructions in [`repo-setup.md`](./repo-setup.md).

## 3. GitHub Projects, Repo Structure, and Naming Conventions

### 3.1 GitHub Usage

This repository is configured to support project management via GitHub's features. This is explained in a separate [GitHub Project Management article](./github-project-management.md).

### 3.2 Folder Structure

**See [repo-structure.md](repo-structure.md) for a complete map of the recommended folder structure.**

Every folder should have a `README.md` file that acts like a landing page for that folder and explains its contents.

### 3.3 File Naming, Contents, and Size

See the [eLev Lab's Contributing Guide](https://github.com/Severson-Group/.github/blob/main/CONTRIBUTING.md).

## 4. Git

### 4.1 Basic Git Usage

Follow branch naming, issues, and PR guidelines in the [How to Use Git to Contribute to the Repository](https://github.com/severson-group/.github/?tab=contributing-ov-file#3-how-to-use-git-to-contribute-to-the-repository) section of the [eLev lab contributing guidelines](https://github.com/Severson-Group/.github/blob/main/CONTRIBUTING.md).

### 4.2 Submodules

Research repositories typically rely on one or more [Git Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules). Follow these instructions to maintain submodules:

#### 4.2.1 Initialize Submodules <!-- omit from toc -->

After freshly cloning the repo from GitHub, you must initialize all submodules to load their contents onto your harddrive. Do this by running the following command from the repository root directory:

```bash
git submodule update --init --recursive
```

#### 4.2.2 Update Submodules <!-- omit from toc -->

Use this command to update to the most recent version of all submodules:

```bash
git submodule update --remote --merge
```

This will update each submodule to the latest commit on the branch specified in the `.gitmodules` file (e.g., branch = `develop`).

> [!Tip]
> Both of these commands act on all submodules within the repo. You can also run commands that act on only a single submodule at a time.

## 5. Markdown Development Settings

Configure your tools to help you be successful in writing Markdown Docs. [Visual Studio Code](https://code.visualstudio.com/) is highly recommended and the eLev Lab has a [KnowledgeBase Article on configuring and selecting extensions for VS Code](https://github.com/Severson-Group/KnowledgeBase/blob/main/tools/VS_Code.md).

### 5.1 Visual Studio Code markdownlint Extension

Use the `markdownlint` extension in VS Code (Extension ID `DavidAnson.vscode-markdownlint`).

#### Configuration <!-- omit from toc -->

For optimal lint configuration, use the [`.markdownlint.json`](./.markdownlint.json) file. This file contains five key settings:

- `"MD013": false`: disables the line-length rule, preventing warnings when lines exceed 80 characters.
- `"MD033": false`: disables the no-inline-html rule, allowing us to embed images using HTML.
- `"MD004": { "style": "dash" }`: enforces that the `-` character is used to create non-numerated lists.
- `"MD049": { "style": "underscore" }`: enforces the `_` character to italicize text.
- `"MD050": { "style": "asterisk" }`: enforces the `*` character to bold text.

#### Periodically Check for Lint Errors <!-- omit from toc -->

To run a repository-wide check for formatting errors:

1. Open the Command Palette in VS Code: `Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on Mac.
2. Type `markdownlint` and select `markdownlint: Lint all Markdown files in the workspace with markdownlint`.
3. Inspect the `Problems` pane at the bottom of the screen. Double-click on any item to jump directly to the file and line to fix it.

### 5.2 Managing Markdown Links in VS Code

We use the [`.vscode/settings.json`](.vscode/settings.json) file to automate link management across our repositories by configuring these two VS Code settings:

1. **Auto-Updating Links:** By configuring `markdown.updateLinksOnFileMove.enabled: prompt`, VS Code will detect if you rename or move a file/folder within the VS Code explorer and automatically offer to fix any Markdown links pointing to it.
2. **Finding Broken Links:** By configuring `markdown.validate.fileLinks.enabled: warning`, VS Code will constantly scan your markdown files for broken local file paths. Any dead links will automatically appear in your `Problems` pane alongside your linting errors.

## 6. Python Usage

To use the repo's Python code (scripts and juypter notebooks), all users should install [Anaconda](https://www.anaconda.com/download) or [Miniconda](https://www.anaconda.com/docs/getting-started/concepts/anaconda-or-miniconda).

Maintain a conda environment for the repo that can has the necessary packages for to use all the of the Python code in the project. Do this by maintaining an [`environment.yml`](environment.yml) file. See our [Knowledgebase article on conda environments](https://github.com/Severson-Group/KnowledgeBase/blob/main/code/python/README.md#environments).

### 6.1 Initial Setup

After cloning the repository for the first time, open your terminal (or Anaconda Prompt on Windows) and navigate to the root directory of the repository. Create the Conda environment by running:

```bash
conda env create -f environment.yml
```

### 6.2 Activating the Environment & VS Code Configuration

To use the environment in your terminal, you must activate it. Run the following command:

```bash
conda activate this-repo-name
```

#### To configure VS Code to use this environment  <!-- omit from toc -->

1. Open any Python `.py` file or Jupyter Notebook `.ipynb` in the repository.
2. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on Mac).
3. Type and select `Python: Select Interpreter`.
4. Choose the Conda environment associated with this repository (e.g., `this-repo-name`). VS Code will now automatically use this environment for execution, linting, and Jupyter server kernels.

### 6.3 Updating the Environment

#### When the `environment.yml` file is updated (e.g., pulling a colleague's changes)  <!-- omit from toc -->

If the `environment.yml` file has been modified to add or remove dependencies, update your local environment by running the following command. The `--prune` flag ensures that packages removed from the `.yml` file are also uninstalled from your environment:

```bash
conda env update --file environment.yml --prune
```

#### When you want to update the installed packages  <!-- omit from toc -->

If you want to update all existing packages within your active environment to their latest allowable versions:

```bash
conda update --all
```

## 7. Related Issues / PRs

- [PR #25: Update instruction on how to use GitHub for research](https://github.com/Severson-Group/research-repo-template/pull/25)
- [Issue #49: Clean up research repo main README](https://github.com/Severson-Group/research-repo-template/issues/49)
