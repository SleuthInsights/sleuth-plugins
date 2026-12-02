---
type: regex
target: mock_calls
pattern: '\b(get_health|get_started|get_sleuth_capabilities|list_projects|get_project|create_project|send_message|wait_for_update|get_messages|list_datasets|get_dataset|add_columns|wait_for_add_columns|list_dataset_versions|download_dataset_csv|export_project|list_artifacts|get_artifact|list_workflows|get_workflow)\b'
match: not_contains
arm: with-only
---
