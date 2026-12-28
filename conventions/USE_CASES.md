# conventions action use cases

What the conventions action must keep doing for Alex. A change that drops or breaks one needs his say-so.

| Use case | Proved by |
|---|---|
| One step in a job my repo already has fails the build when a workflow action is not pinned to a full commit SHA. | `test_tag_pinned_action_fails` and `test_short_sha_fails` in `conventions/test_check_conventions.py`. The `checks` job runs that file and runs the action on this repo. |
| It fails the build when a workflow has no top-level `permissions` or `concurrency`, or a job has no `timeout-minutes`. | `test_missing_permissions_fails`, `test_missing_concurrency_fails` and `test_job_without_timeout_fails`. A job that calls a reusable workflow is exempt from the timeout, which GitHub forbids there (`test_reusable_workflow_call_needs_no_timeout`). |
| It fails the build when a skill has no `name`, an empty `description`, or no TRIGGER clause, unless the skill is on the exempt list. | `SkillRules` in the test file. |
| It fails the build when a `notion:` URL holds no page id, or two skills share a page. | `test_unmappable_notion_url_fails` and `test_shared_notion_page_fails`. |
| It fails the build when a `[[link]]` names no skill or convention, and skips a link inside a code span. | `LinkRule` in the test file. |
| A repo with no workflows or no skills folder passes that rule. | Untested as its own case. The run on this repo, which has no skills folder, covers it. |
