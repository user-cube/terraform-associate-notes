# Terraform Associate Notes

> [!IMPORTANT]
> **These notes have moved to [notes.ruicoelho.dev/terraform-associate](https://notes.ruicoelho.dev/terraform-associate/).**
> This repository is no longer updated. The notes are now in [user-cube/notes](https://github.com/user-cube/notes): to report a mistake or suggest a change, use that repository.

Personal study notes for the **HashiCorp Certified: Terraform Associate (004)** exam, built with [Quartz v5](https://quartz.jzhao.xyz/).

---

## Notes Structure & Exam Objective Alignment

The notes are organised to follow the course progression while mapping directly to the official HashiCorp exam objectives.

| Section | Exam Objectives |
|---|---|
| `01 - Terraform Foundations` | Obj 1 — Understand IaC Concepts · Obj 2 — Understand Terraform's Purpose · Obj 3 — Understand Terraform Basics |
| `02 - Core Terraform Workflow` | Obj 6 — Use the Core Terraform Workflow |
| `03 - Terraform CLI` | Obj 3 — Understand Terraform Basics · Obj 4 — Use Terraform Outside Core Workflow |
| `04 - Terraform Configuration` | Obj 8 — Read, Generate, and Modify Configuration |
| `05 - Terraform State` | Obj 7 — Implement and Maintain State |
| `06 - Terraform Modules` | Obj 5 — Interact with Terraform Modules |
| `07 - Resource Behavior` | Obj 4 — Use Terraform Outside Core Workflow |
| `08 - HCP Terraform` | Obj 9 — Understand HCP Terraform Capabilities |
| `Cheat Sheets/` | — Quick reference across all topics |

### Full Exam Objectives Reference

| # | Objective |
|---|---|
| 1 | Understand Infrastructure as Code (IaC) concepts |
| 2 | Understand the purpose of Terraform (vs other IaC) |
| 3 | Understand Terraform basics |
| 4 | Use Terraform outside of core workflow |
| 5 | Interact with Terraform modules |
| 6 | Use the core Terraform workflow |
| 7 | Implement and maintain state |
| 8 | Read, generate, and modify configuration |
| 9 | Understand HCP Terraform capabilities |

---

## Running Locally

```bash
npm install
npx quartz build --serve
```

## Deployment

Automatically deployed to GitHub Pages on push to `main` via GitHub Actions.
