# MODEL_POLICY — example assignments and execution boundaries

This template uses example defaults. Adapt the hosts, models, providers, effort, tools and permissions to your environment with the owner before use (see the repository README). The template grants no rights.

This is the sole canonical source for model, provider and effort assignments in the scoped workflow. It records policy, not a router, active configuration or proof of installation. Generated files and observed settings do not create assignments.

## Role routes

The scope covers the default coordinator and sixteen expert profiles for fifteen roles wherever installed. The owner grants local rights on each machine; `hosts` lists placeholders for the scope of the decision, not a rights matrix. This policy applies only to this workflow. Application requires the applicable independent acceptance and a separately bounded task.

The following machine-readable block is canonical. Candidate plan/config/smoke values are generated projections of this block, never independent policy. SOUL contracts link to this section and do not repeat normative model/provider/effort assignments.

<!-- profile-rollout-policy -->
```json
{
  "hosts": ["host-a", "host-b"],
  "roles": ["researcher", "software", "architect", "analyst", "tester", "systems", "ai", "archivist", "editor", "visual", "ux", "game", "three-d", "finance", "shopping"],
  "hard_roles": ["software"],
  "role_overrides": {
    "researcher": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "medium"},
    "software": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
    "architect": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "medium"},
    "analyst": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
    "tester": {"model": "gpt-6.1-terra", "provider": "openai-codex", "effort": "xhigh"},
    "systems": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
    "ai": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "medium"},
    "archivist": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
    "editor": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "medium"},
    "visual": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "high"},
    "ux": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "high"},
    "game": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "medium"},
    "finance": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
    "shopping": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
    "three-d": {"model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "high"}
  },
  "default": {"model": "deepseek-v4.1-flash", "provider": "opencode-go", "effort": "high"},
  "delegation": {"model": "gpt-6.1-terra", "provider": "openai-codex", "effort": "high"},
  "tiers": {
    "hard": {"suffix": "-hard", "model": "gpt-6.3-astra", "provider": "openai-codex", "effort": "high"}
  },
  "automatic_fallback": false,
  "search": {"model": "claude-haiku-5-5", "provider": "opencode-go", "effort": "high"}
}
```
<!-- /profile-rollout-policy -->

Assign routes by the nature of the role: distinguish structuring or executing supplied material from devising solutions or weighing alternatives. This explains the defaults; it is not a difficulty classifier for individual tasks.

Each role has one base route in `role_overrides`, named exactly after the role. Only `hard_roles` members receive an additional profile from `tiers.hard`. A missing base route, `hard_roles` or `tiers.hard`, an unknown additional-profile role or a case-insensitive profile-name collision invalidates the policy. Renaming `-hard` requires a separate host migration.

`software` on DeepSeek handles routine implementation from a complete specification with a known edit area and verifiable criteria. `software-hard` on `gpt-6.3-astra` / `high` handles complex implementation within the same role. Follow [S](profile-runtime/scope.md) for boundaries and escalation.

Analyst owns requirements. Editor writes the text; Visual handles deck design in the agreed slide editor. Editable delivery remains mandatory. Systems splits long operations into verifiable steps and reads back each authorized change at the exact target. Missing schema, access or route blocks dispatch; never substitute a profile, model, provider or host.

`delegation` preserves the configured model and provider for children without a profile until a separate decision. It is neither an expert route nor a fallback and does not authorize dispatch without a profile.

### Dispatch and permissions

Choose the role by the required result. Use native `delegate_task` with `profile_routes` and an explicit target `profile`. Difficulty, risk, size, quota and `service_tier` do not select a model. Do not pass task `role`, `difficulty` or `tier` parameters.

A new delegated task means a fresh child invocation, not a saved expert chat.

Pin `delegation.max_spawn_depth=1` and `delegation.orchestrator_enabled=false` in default and all sixteen target expert profiles. Children are leaf executors; requests for other specialists return to the coordinator. Existing assistant and finance-operator are untouched.

Existing `openai-codex` routes retain their inherited OAuth loader; the coordinator’s `opencode-go` access does not establish access for any expert; no credential cloning or secret access is granted.

Execution and release permissions apply only to the exact profiles and routes explicitly approved by the owner on each host. For example, an owner may authorize ongoing `danger-full-access`, `approval_policy=never` with native local terminal and approvals off, and separately allow commit of an accepted substantial block by explicit file list and autonomous push after acceptance to the owner’s private origin within the designated projects root. A scheduled sync job, not the agent, handles cross-machine synchronization. Manual pull or install requires separate authorization and is only for hosts not covered by an active job. Force-push, public release, other people’s repositories and explicit task prohibitions are excluded. Retiring a route transfers no grant and changes no installed permissions. Before using any new profile or route, obtain a separate owner decision on execution mode, write and terminal access, and permission to commit or push.

In this example, a separate per-host grant for `finance` allows local terminal and Python use and file writes only in the assigned folder, with `approvals.mode=off` and `terminal.backend=local`. This leaf inherits no general execution or release grant. It may not commit, push or release; the coordinator handles authorized commit and push after acceptance.

`shopping` has its own base route for public product search and price comparison, not an inherited or additional route. Its separate per-host grant in this example allows the same execution mode as other role experts in the existing local environment, with local terminal use and writes only within the assigned task. The model assignment grants no rights. This leaf inherits no general grants, receives no new access to data, secrets or other people’s repositories and cannot commit, push or release. Only the coordinator handles authorized commit and push after acceptance.

Explicit task prohibitions remain binding. No secret access, data deletion, unrelated service changes, force-push, public publication or general deployment grant follows. Costs and runtime availability are unknown; subscription quota is not measured API billing.

### Independent acceptance

Only a fresh `tester` performs mandatory C5 acceptance. Outside those gates the coordinator accepts simple, bounded, low-risk software after the full diff and meaningful checks. Independent acceptance requires a non-author in a fresh context who never edits the product under review. Compare the author's and reviewer's `model` identifiers, not role, profile suffix, effort or provider. In this example Tester is one profile on `gpt-6.1-terra` / `xhigh`; for an Astra or DeepSeek author that model ID differs. If the author also ran on `gpt-6.1-terra`, acceptance is not independent: reroute the task or obtain a separately authorized reviewer. Different model IDs allow cross-model checks between `software` and `software-hard`, never a substitute for mandatory C5 acceptance by a fresh `tester`. The coordinator shares the DeepSeek model with `software`, `analyst`, `systems`, `archivist`, `finance` and `shopping`; coordinator checks of their work are not cross-model. If a different model is unavailable or the difference cannot be verified, do not count acceptance.

The [coordinator contract](profile-runtime/default.md) and [scope](profile-runtime/scope.md) retain the C5 gates. Architect is needed for a new project or changed architecture; rights/routing changes require fresh independent acceptance.

### Research and direct search

Researcher retains the direct search wrapper exception, using the search row above through the Hermes harness and `web` toolset, without one child per query. The agreed wrapper interface defaults to `--harness hermes`; its whitelist permits `claude-haiku-5-5` only with Hermes and `gpt-6-luna` only with Codex. The latter compatibility interface does not authorize a route switch. Do not pass `--ephemeral` to the wrapper; it is not part of the Hermes route. This policy does not establish that the updated wrapper is installed or operational.

For model identity, first check the authorized Hermes state database, `session_model_usage` for the exact search `session_id`, counting only main-conversation rows (an empty `task`); rows with a non-empty `task` such as `title_generation` or compression belong to auxiliary calls that answer nothing of the search. Record model evidence separately from requested configuration and provider/server route evidence. If identity evidence is unavailable after a successful nonempty search, report `MODEL UNVERIFIABLE`, `model_ok=null`; explicit mismatch, empty output, unavailable route or error fails. This narrow exception never passes an expert identity gate. No automatic model or provider fallback.

Keep private input minimal, raw vault bodies read-only, merging/deletion separately approved; preserve editable delivery in the agreed slide editor and no new test environment without owner decision.

## Failure and fallback

On unavailability, quota or access denial, preserve artifacts and the queue. Report the actual returned cause and reset time if supplied; do not label access denial as a quota reset.
No automatic fallback is allowed. Propose the exact alternative, access/data implications and known cost; wait for explicit acceptance before switching model, provider or environment. No implicit retry through another route.
Before activation, check trusted runtime defaults and recovery chains as well as task selection: an underlying automatic fallback would violate this policy even if the briefing says otherwise.

## Route evidence

Use available launch and response metadata to confirm actual model/provider/effort; record unavailable confirmation explicitly. A profile label, model self-report or requested value is not runtime proof. Do not spend additional calls only to restate identity.
Reuse valid evidence for unchanged conditions; changes to loader, route, permissions or relevant runtime behavior require the corresponding targeted proof. Costs come from actual logs; subscription quota and direct API billing stay separate. No speed or cost advantage is asserted here.

Use the approved SOUL installation and synchronization procedure.

Expert projections may materialize only the required shared rules plus role/core overlay where native `skip_context_files` would otherwise omit them.

Generated snapshots are not sources: retain source hashes and require explicit refresh after shared-rule drift. No fabricated dynamic include or runtime loader patch.

Record source/catalogue, install readback, runtime route and response metadata separately. Missing metadata is unknown; an actual mismatch or unavailable route is failure. None of these assignments asserts current runtime readiness.

## 3D and generation tools

One lead covers artistic 3D and engineered printable products; Visual retains other design. The sole 3D profile is `three-d`, with no second model. Its existing OAuth loader, no-fallback rule, leaf limits and task boundaries remain unchanged. The [role contract](profile-runtime/roles/three-d.md), [Visual boundary](profile-runtime/roles/visual.md) and [coordinator contract](profile-runtime/default.md) implement that division.

Installation and readback do not prove runtime readiness. Verify the profile enumeration, child skill access, model/OAuth route and applicable CAD or image execution separately. Runtime route acceptance must be independent.

Further rights/routing changes require fresh independent acceptance before application; this document itself changes no live profiles or catalogue.

Expert assignment is distinct from a generation tool assignment. The owner requires direct Codex image generation when explicitly requested, normally for a presentation image fitted to its template and for comics with ready prompts; local drafts are the preferred draft path.

An unsuitable local path must be explained and Codex proposed, awaiting the owner's decision rather than switching automatically.

This records the required workflow, **not** an inferred image model, effort, CLI/API interface or credential contract. The operational image route remains unresolved until those exact details and allowed inputs/costs are established. Historical generators and commands are not activated by the new expert model.

For 3D use available local tools first within an authorized task; propose external tools separately before transferring data or incurring costs. The local CAD/model toolchain, versions and runtime availability remain unverified, not the role's responsibility unassigned.

Deliver editable source, target-format export and actual checks; normal export of one's model is distinct from a deferred conversion tool. File-and-screenshot slicer assessment is in scope with visible/readable-data limits; propose examination of a copy only when needed and separately authorized.

Separate conversion and support-checking/generation tools remain deferred: preserve their archived source without running, developing, installing or applying it.

Digital geometry, visual checks, physical fit/print and in-game acceptance are separate evidence levels.

## Assignment record required before activation

For each enabled row record: exact model and provider/authentication route, supported effort and its reason, permitted data classes, input/tool boundary, execution mode, inherited settings, cost/quota evidence, owner decision reference, applicable checks, date and environment of proof.
Keep secrets out of this file. Refer to an authorized secret loader by contract, never by a credential value.
Role plus scenario chooses the policy row. A skill or SOUL may link to the row, but must not repeat model/provider/effort values. If a task spans scenarios, record each required row and dependency.

Existing model permissions remain attached to the original identities and their exact authorized routes. This document neither revokes active grants nor transfers full access to new roles/models. Before a new transition, reconcile each proposed assignment against those grants without silently expanding permissions. Pending assignments prevent that transition; active settings remain as they are.
New profile, unauthorized model/provider/effort, broader access or material cost/risk changes require owner approval. An owner-named model is binding; explain conflicts and obtain a decision before substitution.

## Consumers

The [execution scope](profile-runtime/scope.md), [coordinator](profile-runtime/default.md), [profile table](profile-runtime/routing.md), [catalogue](profile-runtime/catalogue-descriptions.json) and role contracts consume this policy. Update them only within an approved change. After adapting this file, refresh the SHA-256 of its full bytes in the profile table.
