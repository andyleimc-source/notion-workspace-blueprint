# Personal OS

> Pillar: **Personal Productivity**

## Overview
Personal operating system dashboard following the PARA method (Projects, Areas, Resources, Archives).

---

## Recommended Notion Properties & Schema

| Property Name | Notion Field Type | Description & Purpose |
| :--- | :--- | :--- |
| **Title / Item** | `Title` | Primary record name |
| **Status** | `Status` | Lifecycle phase (Draft / In Review / Active / Archived) |
| **Owner / DRI** | `Person` | Directly Responsible Individual |
| **Priority** | `Select` | P0 (Critical) / P1 (High) / P2 (Medium) / P3 (Low) |
| **Tags** | `Multi-select` | Categorization and cross-functional labels |
| **Target Date** | `Date` | Due date or timeline range |
| **Relations** | `Relation` | Links to Projects, Tasks, or System of Record |
| **Last Updated** | `Last edited time` | Automated audit trail |

---

## AI & Automation Recipes

- **Notion AI Autofill Prompt**:
  ```text
  Summarize this page in 3 bullet points with actionable next steps, identify key stakeholders, and suggest relevant tags.
  ```
- **Automations & Webhooks**:
  - Auto-assign reviewer when `Status` transitions to `In Review`.
  - Trigger webhook on Slack / Webhook handler upon state change.
