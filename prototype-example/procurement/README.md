# Prototype Procurement Documentation <!-- omit from toc -->

**Instructions and a template for tracking purchases in a prototype's `procurement` folder.**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Guidelines](#guidelines)
- [Procurement README Template](#procurement-readme-template)
- [Examples](#examples)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This document explains how to organize a prototype's `procurement` folder and provides a starter `README.md` template. Every prototype with purchased hardware should maintain this file to record what was ordered, what it cost, and where to find quote documentation.

## Guidelines

Keep the engineering BOM (part counts for the assembly and cut lists for raw stock) in the `cad/` folder. The `procurement/` folder is strictly a purchase tracker for what was actually bought from vendors.

Follow these conventions when maintaining this folder:

- Record every order for the prototype in the `Purchase Tracker` table below, including items that have their own `major-component-x/` subfolder. When a subfolder exists, link the `Component Name` to `./major-component-x/`.
- List the UMarket cart number (e.g., `UMarket Cart 220605787`), ePurch PO / ME ID (e.g., `PO MEID 14373`), CSE Shop job number, or PCard note in the `Cart / PO No` column so purchases can be traced back to university records.
- Only create a dash-case subfolder (e.g., `dvdt-housing/`, `litz-wire/`) for custom-fabricated parts or major components that require vendor quotes. Routine off-the-shelf orders from McMaster-Carr, DigiKey, or Amazon do not need subfolders.
- If the completed prototype meets UMN's capital equipment criteria ($5,000 or greater total cost, university ownership, and useful life of one year or greater), request a Fabrication ID from the Controller's Office and include the `Capital Fabrication` section. Otherwise, delete that section.

## Procurement README Template

Copy and paste the template below into `procurement/README.md` and replace the italicized placeholders:

```markdown
# _Prototype Name_ Procurement <!-- omit from toc -->

**_This folder tracks purchases and quotes for Prototype Name._**

## Table of Contents <!-- omit from toc -->

- [Purpose of Document](#purpose-of-document)
- [Capital Fabrication](#capital-fabrication)
- [Purchase Tracker](#purchase-tracker)
- [Related Issues / PRs](#related-issues--prs)

## Purpose of Document

This document tracks all purchases made for _Prototype Name_ and links to quote folders for major components.

## Capital Fabrication

_Delete this section if the prototype does not meet UMN capital equipment criteria ($5,000 or greater total cost, university ownership, and useful life of one year or greater)._

This prototype will be assembled as a single piece of capital equipment under the following Fabrication ID from the Controller's Office:

- Fabrication ID: _FAB2026XXXXX_

Provide this Fabrication ID to purchasing on all orders associated with this build.

## Purchase Tracker

| Component Name | Short Description | Cart / PO No | Vendor | Cost | Date Purchase Request Submitted | GitHub Issue | Comments |
| :- | :- | :- | :- | :- | :- | :- | :- |
| _[Major Component 1](./major-component-1/)_ | _Custom housing per drawing XXX_ | _PO MEID 14373_ | _Vendor Name_ | _$1,250.00_ | _YYYY-MM-DD_ | _[Issue #XX](https://github.com/Severson-Group/repo-name/issues/XX)_ | _Optional (e.g., lead time, duty)_ |
| _Polycarbonate Sheet_ | _1/4" x 36" x 24" sheet (McMaster 8574K285), qty 4_ | _UMarket Cart 220605787_ | _McMaster-Carr_ | _$320.00_ | _YYYY-MM-DD_ | _[Issue #XX](https://github.com/Severson-Group/repo-name/issues/XX)_ | _Cut into panels per CAD cut list_ |
| _Fasteners_ | _M5 screws and T-slot nuts_ | _UMarket Cart 220605787_ | _McMaster-Carr_ | _$45.50_ | _YYYY-MM-DD_ | _[Issue #XX](https://github.com/Severson-Group/repo-name/issues/XX)_ | _Includes spares_ |

## Related Issues / PRs

- _[Issue #XX: Purchase components for prototype](https://github.com/Severson-Group/repo-name/issues/XX)_
- _[PR #XX: Add procurement documentation](https://github.com/Severson-Group/repo-name/pull/XX)_
```

## Examples

Examples of procurement READMEs from our repositories:

- [Force Drive (`nsf_pfi_bearingless`)](https://github.com/Severson-Group/nsf_pfi_bearingless/blob/main/prototypes/force-drive/procurement/README.md)
- [BP8 (`nsf_career_6dof`)](https://github.com/Severson-Group/nsf_career_6dof/tree/main/prototypes/bp8/procurement)
- [AMB Characterization Cabinet (`amb_unloader`)](https://github.com/Severson-Group/amb_unloader/tree/main/prototypes/amb-char-cabinet/procurement)
- [BP4 Power Electronics (`bp4-platform`)](https://github.com/Severson-Group/bp4-platform/tree/main/power-electronics/procurement)

> [!Note]
> These examples may have been created using old guidelines. If you see differences between them and the instructions above, follow the template in this document.

## Related Issues / PRs

- [Issue 48: Specify default tables for the procurement folder](https://github.com/Severson-Group/research-repo-template/issues/48)