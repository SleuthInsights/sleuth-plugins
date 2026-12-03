---
expect:
  workflow_id: string
---

{
  "id": "partner-search",
  "name": "Partner Search",
  "outcome": "Identify and rank strategic licensing or co-development partners for a biopharma asset or platform.",
  "version": "2",
  "system_version": 4,
  "steps": [
    {
      "id": "context",
      "kind": "context",
      "label": "Context",
      "heading": "Tell Sleuth about your asset or platform",
      "questions": [
        {
          "id": "asset_profile",
          "label": "Describe your asset or platform, target or mechanism, and current development stage.",
          "required": true
        },
        {
          "id": "deal_structure",
          "label": "What deal structure and territory rights are you seeking (for example, global licensing, regional co-development, or option-to-acquire)?",
          "required": true
        },
        {
          "id": "partner_criteria",
          "label": "What partner characteristics matter most (company size, therapeutic focus, or specific exclusions)?",
          "required": true
        }
      ]
    },
    {
      "id": "parameters",
      "kind": "parameters",
      "label": "Parameters",
      "heading": "Set ranking criteria and scope",
      "criteria": [
        {
          "id": "strategic_fit",
          "name": "Therapeutic & modality fit",
          "default_weight": 50,
          "enabled": true
        },
        {
          "id": "deal_appetite",
          "name": "Recent BD deal appetite",
          "default_weight": 50,
          "enabled": true
        }
      ],
      "fields": [
        {
          "id": "regions",
          "label": "Target regions",
          "kind": "multi_select",
          "options": ["US", "EU", "Japan", "Global"],
          "default": ["Global"],
          "required": true
        }
      ]
    },
    {
      "id": "confirm",
      "kind": "confirm",
      "label": "Confirm",
      "heading": "Review and launch",
      "plan_steps": [
        {
          "id": "screen",
          "name": "Screen prospective partners",
          "line": "Identify prospective pharma and biotech partners matching strategic fit",
          "checkpoint": true
        }
      ],
      "deliverables": [],
      "run_modes": [
        {
          "id": "end_to_end",
          "label": "Run end to end",
          "default": true
        }
      ]
    }
  ]
}
