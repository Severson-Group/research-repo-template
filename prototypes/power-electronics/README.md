# Power Electronics Cabinet Documentation <!-- omit from toc -->

**Guidelines and a starter template for documenting custom power electronics cabinets in eLev Lab research repositories.**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Folder Organization and Best Practices](#folder-organization-and-best-practices)
- [Cabinet README Template](#cabinet-readme-template)
- [Example Cabinet READMEs](#example-cabinet-readmes)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This article provides instructions and a Markdown template for creating a power electronics cabinet `README.md`. Every power electronics cabinet folder in a research repository should use this structure. The `README.md` serves as a table of contents for the cabinet specifying ratings and linking to the AMDC interface specification, CAD files and electrical schematics, and procurement information.

## Folder Organization and Best Practices

When documenting a power electronics cabinet in a research repository, follow these conventions:

- **Folder Naming:** Use `prototypes/power-electronics/` for repositories with a single cabinet. If a repository includes multiple cabinets, create a dedicated dash-case subfolder for each (e.g., `prototypes/bp6-cabinet/`, `prototypes/amb-char-cabinet/`, `prototypes/force-drive/`).
- **Act as a Table of Contents:** Keep the cabinet `README.md` high-level and easy to scan. Link to detailed files rather than embedding full pinout tables or bills of materials directly in the `README.md`.
- **Required Links:** Every cabinet `README.md` should include dedicated sections linking to:
  1. **AMDC Connections:** Always link to `./amdc-cabinet-specification.md` for detailed AMDC pinouts, PWM indices, expansion ports, and sensor mappings. See [amdc-cabinet-specification.md](./amdc-cabinet-specification.md) for instructions and a starter template.
  2. **Electrical Connections:** Link to an exported electrical schematic PDF (e.g., `./<cabinet-name>-schematic.pdf`) and its source CAD folder (e.g., `./cad/cabinet-schematic/`). For legacy cabinets without standalone schematics, point to the connection and grounding diagrams in [amdc-cabinet-specification.md](./amdc-cabinet-specification.md).
  3. **Procurement:** Link to `./procurement/` (containing `README.md`, `bom.csv`, and vendor quotes). If procurement records do not exist (e.g., legacy or externally built hardware), keep the section and explicitly state why they are unavailable.
- **Cabinet Ratings Table:** Include a `Cabinet Ratings` table summarizing key electrical and operating limits (see example below). Customize the rows for your specific hardware (e.g., switching converter vs. linear amplifier), cite datasheets or manuals for each value, and note limiting conditions in the `Comment` column (e.g., operating mode, duration, temperature, or bus-voltage limit).

## Cabinet README Template

Copy the template below into your cabinet's `README.md` and replace the italicized placeholders with your cabinet's details:

```markdown
# _Cabinet Name_ <!-- omit from toc -->

**_Brief one-sentence mission statement describing what this power electronics cabinet drives or tests._**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Overview](#overview)
- [Cabinet Ratings](#cabinet-ratings)
- [AMDC Connections](#amdc-connections)
- [Electrical Connections](#electrical-connections)
- [Procurement](#procurement)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This article provides instructions and a Markdown template for creating a power electronics cabinet `README.md`. Every power electronics cabinet folder in a research repository should use this structure. The `README.md` serves as a table of contents for the cabinet specifying ratings and linking to the [AMDC interface specification](./amdc-cabinet-specification.md), CAD files and electrical schematics, and procurement information.

## Overview

_2–4 sentences describing the purpose of the cabinet, the power stages (e.g., inverters, full-bridge converters, linear amplifiers), DC power supplies, and sensing hardware._

The power electronics are built around the following custom hardware developed in the eLev Laboratory:

- [AMDC](https://docs.amdc.dev/index.html): _role in the system (e.g., central controller)._
- _[Other eLev Hardware (e.g., AMDS, DAC Board, Full Bridge Converter)](https://docs.amdc.dev/index.html): brief description of role._

## Cabinet Ratings

The following are the key operating specifications of the cabinet, based on _[links to component datasheets, user manuals, or hardware repositories]_.

> [!Note]
> Customize the rows below to match the cabinet's topology (e.g., keep switching frequency and dead-time for switching drives; replace with frequency response and slew rate for linear amplifiers). Delete this note before committing.

| Parameter | Value | Comment |
| :- | :- | :- |
| DC Bus Max Voltage | _e.g., 100 V_ | _State limiting component (power supply, converter, or capacitor rating)._ |
| Max Output / Phase Voltage | _e.g., 50 Vpk_ | _Note operating mode or modulation limit._ |
| Max Continuous Current | _e.g., 15 A_ | _Note limiting component, duration (e.g., 1 hr), or thermal condition._ |
| Max Peak Current | _e.g., 45 Apk_ | _Note current sensor saturation or amplifier peak limit._ |
| Max Continuous Power | _e.g., 900 W RMS_ | _Note test condition if applicable._ |
| Recommended Switching Frequency | _e.g., 60 kHz_ | _For switching drives; replace with Frequency Response for linear amplifiers._ |
| Recommended Dead-Time | _e.g., 150 ns_ | _For switching drives; replace with Slew Rate for linear amplifiers._ |

## AMDC Connections

The AMDC interface for the cabinet is specified in [amdc-cabinet-specification.md](./amdc-cabinet-specification.md).

## Electrical Connections

The cabinet connections are documented as an [electrical schematic PDF](./cabinet-name-schematic.pdf). The KiCad source files are located in the [cad/cabinet-schematic](./cad/cabinet-schematic/) folder.

## Procurement

Procurement information, including a listing of all purchases made for the capital fabrication, is documented in the [procurement folder](./procurement/).

## Related Issues / PRs

- _[Issue #XXX: Design and order power electronics cabinet](https://github.com/Severson-Group/repo-name/issues/XXX)_
- _[PR #XXX: Add power electronics cabinet documentation](https://github.com/Severson-Group/repo-name/pull/XXX)_
```

## Example Cabinet READMEs

Examples of cabinet READMEs in our various repositories:

- [AMB Characterization Cabinet (`amb_unloader`)](https://github.com/Severson-Group/amb_unloader/blob/main/prototypes/amb-char-cabinet/README.md) — Linear amplifier cabinet with a detailed ratings table, exported KiCad schematic PDF, and procurement folder.
- [BP6 Cabinet (`amb_unloader`)](https://github.com/Severson-Group/amb_unloader/blob/main/prototypes/bp6-cabinet/README.md) — Legacy switching-drive cabinet demonstrating ratings for power stacks, referencing diagrams inside `amdc-cabinet-specification.md`, and documenting unavailable procurement records.
- [Force Drive Cabinet (`nsf_pfi_bearingless`)](https://github.com/Severson-Group/nsf_pfi_bearingless/blob/main/prototypes/force-drive/README.md) — Custom eLev Full Bridge Converter cabinet with bulleted eLev hardware overview, KiCad schematic PDF, and procurement links.

> [!Tip]
> Our cabinet guidelines evolve over time. If you find discrepancies between these examples and our guidelines here, please follow the guidelines as they are the most up to date.

## Related Issues / PRs

- [Issue #57: Create power electronics cabinet documentation instructions](https://github.com/Severson-Group/research-repo-template/issues/57)
