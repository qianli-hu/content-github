# DB Model

This is the minimal runtime data model for implementation.

The JSON schemas in `schemas/` define story payload shapes.
This doc defines the runtime tables that glue those payloads together.

## Primary Tables

### `story_repos`

- `id`
- `name`
- `owner_id`
- `default_story_id`
- `default_branch_id`
- `created_at`
- `updated_at`

### `stories`

- `id`
- `repo_id`
- `title`
- `status`
- `story_payload_json`
- `created_at`
- `updated_at`

`story_payload_json` should conform to [`story.schema.json`](../schemas/story.schema.json).

### `branches`

- `id`
- `repo_id`
- `story_id`
- `name`
- `parent_branch_id`
- `head_commit_id`
- `visibility_status`
- `is_default`
- `created_by`
- `created_at`
- `updated_at`

### `semantic_commits`

- `id`
- `repo_id`
- `story_id`
- `branch_id`
- `parent_commit_id`
- `manifest_id`
- `commit_message`
- `diff_summary_json`
- `config_hash`
- `review_id`
- `created_by`
- `created_at`

### `scene_manifests`

- `id`
- `story_id`
- `commit_id`
- `scene_key`
- `manifest_json`
- `created_at`

`manifest_json` should conform to [`scene.schema.json`](../schemas/scene.schema.json).

### `pull_requests`

- `id`
- `repo_id`
- `story_id`
- `source_branch_id`
- `target_branch_id`
- `source_commit_id`
- `target_commit_id`
- `title`
- `summary`
- `semantic_diff_summary_json`
- `ai_recommendation_json`
- `status`
- `decision_reason`
- `merge_commit_id`
- `created_by`
- `created_at`
- `updated_at`

### `reviews`

- `id`
- `repo_id`
- `story_id`
- `branch_id`
- `commit_id`
- `review_type`
- `status`
- `scores_json`
- `notes_json`
- `decision_json`
- `model_info_json`
- `created_at`

### `review_comments`

- `id`
- `repo_id`
- `story_id`
- `branch_id`
- `commit_id`
- `scene_key`
- `author_id`
- `body`
- `issue_type`
- `suggested_intent`
- `spawned_branch_id`
- `created_at`

### `presets`

- `id`
- `name`
- `base_preset_ids_json`
- `preset_json`
- `created_at`
- `updated_at`

### `assets`

- `id`
- `repo_id`
- `story_id`
- `asset_type`
- `storage_key`
- `mime_type`
- `sha256`
- `phash`
- `metadata_json`
- `created_at`

### `render_variants`

- `id`
- `repo_id`
- `story_id`
- `commit_id`
- `manifest_id`
- `asset_ids_json`
- `captions_json`
- `render_model`
- `render_version`
- `judge_summary_json`
- `is_preferred`
- `created_at`

## Relationships

- one `story_repo` has many `stories`
- one `story` has many `branches`
- one `branch` has many `semantic_commits`
- one `semantic_commit` has one primary `scene_manifest`
- one `semantic_commit` can have many `render_variants`
- one `pull_request` compares one source branch against one target branch
- one `review_comment` can optionally spawn one branch

## Implementation Notes

- use JSON columns aggressively for early speed
- keep ancestry and ids relational
- keep manifests immutable after commit creation
- keep render variants replaceable
- do not try to over-normalize in week one
