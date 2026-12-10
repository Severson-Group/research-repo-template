# Major Component Procurement Documentation <!-- omit from toc -->

**Instructions and a template for documenting specifications and vendor quotes for a major or custom-fabricated component.**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Guidelines](#guidelines)
- [Major Component README Template](#major-component-readme-template)
- [Examples](#examples)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This document explains how to organize a `procurement/major-component-x/` folder and provides a starter `README.md` template for tracking vendor quotes and fabrication files.

## Guidelines

Create a subfolder inside `procurement/` only when a component requires custom fabrication or formal quoting. Rename `major-component-1` to a descriptive dash-case name (e.g., `dvdt-housing`, `litz-wire`, `motor`).

Use this folder to store the following:

- Archived quote PDFs (`quote-1.pdf`, `quote-2.pdf`, etc.), kept small per our file size guidelines (store large files on Google Drive and link them here).
- A `fabrication/` subfolder containing the exact `.step`, `.stl`, `.dxf`, or drawing `.pdf` files sent to vendors for quoting.
- An optional `msc/` subfolder for datasheets, manuals, or key vendor emails.

Track competing quotes in the Quote Tracker table below. Once you select a vendor and place the order, log the final purchase in the parent `../README.md` Purchase Tracker and link back to this folder.

## Major Component README Template

Copy and paste the template below into `procurement/major-component-x/README.md` and replace the italicized placeholders:

```markdown
# _Major Component Name_ Procurement <!-- omit from toc -->

**_This folder contains specifications, fabrication files, and quotes for Major Component Name._**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Specification](#specification)
- [Quote Tracker](#quote-tracker)
- [Vendor Selection](#vendor-selection)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This document summarizes the requirements, vendor quotes, and selection rationale for _Major Component Name_.

## Specification

_Briefly list the key requirements, tolerances, materials, or quantities needed to obtain quotes. Link to relevant CAD models, drawings, or analysis reports._

- CAD / Drawings: _[Link to CAD folder or drawing](../../cad/)_
- Fabrication files sent to vendors: _[fabrication/](./fabrication/)_

## Quote Tracker

| Short Description | CAD | Info provided to vendor | Company | Quote | GitHub Issue | Comments |
| :- | :- | :- | :- | :- | :- | :- |
| _Component description, including part number_ | _[part.sldprt](../../cad/part.sldprt)_ | _[fabrication/](./fabrication/)_ | _Vendor A_ | _[quote-1.pdf](./quote-1.pdf) ($1,250)_ | _[Issue #XX](https://github.com/Severson-Group/repo-name/issues/XX)_ | _Selected; 3-week lead time_ |
| _Component description, including part number_ | _[part.sldprt](../../cad/part.sldprt)_ | _[fabrication/](./fabrication/)_ | _Vendor B_ | _[quote-2.pdf](./quote-2.pdf) ($1,600)_ | _[Issue #XX](https://github.com/Severson-Group/repo-name/issues/XX)_ | _6-week lead time_ |

## Vendor Selection

_Briefly note which vendor was selected and why (cost, lead time, tolerances, etc.). Link to the final order entry in [../README.md](../README.md)._

## Related Issues / PRs

- _[Issue #XX: Obtain quotes for major component](https://github.com/Severson-Group/repo-name/issues/XX)_
- _[PR #XX: Archive quotes and fabrication files](https://github.com/Severson-Group/repo-name/pull/XX)_
```

## Examples

Examples of major component procurement READMEs from our repositories:

- [dvdt Filter Housing (`bp4-platform`)](https://github.com/Severson-Group/bp4-platform/tree/main/power-electronics/procurement/dvdt-housing)
- [Litz Wire (`nsf_career_6dof`)](https://github.com/Severson-Group/nsf_career_6dof/tree/main/prototypes/bp8/procurement/litz-wire)

> [!Note]
> These examples may have been created under out-of-date guidelines. If you see differences between them and the instructions above, follow the template in this document.

## Related Issues / PRs

- [Issue 48: Specify default tables for the procurement folder](https://github.com/Severson-Group/research-repo-template/issues/48)
