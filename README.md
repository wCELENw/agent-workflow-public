English | [Русский](README.ru.md)

# A team workflow for Hermes Agent

Use this template to decide who handles a task, what counts as done and who checks the result. It includes rules for a coordinator, 15 specialist roles, an example model policy and shared skills. This is documentation, not an installer or a ready-to-run orchestrator. You need to configure profiles and permissions and verify routing in your own environment.

## Video preview

https://github.com/user-attachments/assets/ba97823c-eb9b-4025-a5e6-21d3cd2c7c2b

A 96-second overview with Russian titles and music, no voice-over. It was recorded on 24 December 2026. Two synthetic examples marked «пример» show why a team can do better than one generalist agent: a coordinator assigns the work to specialists so you don’t have to manage them yourself. The workflow offers 15 roles and 16 expert profiles.

## How a task moves through the team

1. **The owner** describes the desired outcome and the limits of the work. **The coordinator** (`default`) defines what to check and how. For large tasks, the analyst writes the requirements.
2. **The coordinator** chooses a specialist by the outcome needed and calls `delegate_task` with an explicit `profile`. The brief includes requirements, available materials, constraints and relevant skills.
3. **The author** checks both the work and anything that depends on it. For example, after changing a report format, the author verifies that the recipient can still open and read the file.
4. **Review depends on risk.** The coordinator can accept simple, low-risk work after reviewing the full diff and the checks. Complex logic, changes to permissions or routing, and other cases listed in [section C5 of the shared rules](framework/profile-runtime/common.md) require an independent `tester`. The tester starts in a fresh context on a different model from the author and reviews the exact submitted version without editing it.
5. **The coordinator** checks that the parts work together and reports the result and any limitations to the owner. Acceptance alone does not authorize publication.

`pass` means all mandatory criteria are met. `changes_required` means the reviewer has established a missed requirement, a regression, a permissions or safety violation, or a lack of required evidence from the target environment. `blocked` means there is not enough information to decide and no such issue has been proved.

## Who handles what

| Role | Responsibility |
| --- | --- |
| [analyst](framework/profile-runtime/roles/analyst.md) | Defines testable requirements and acceptance criteria. |
| [researcher](framework/profile-runtime/roles/researcher.md) | Finds sources, checks facts and compares findings. |
| [architect](framework/profile-runtime/roles/architect.md) | Designs the system, component interfaces and runtime environment. |
| [software](framework/profile-runtime/roles/software.md) | Implements changes and checks that they work. |
| [tester](framework/profile-runtime/roles/tester.md) | Independently reviews the result without editing it. |
| [systems](framework/profile-runtime/roles/systems.md) | Diagnoses device and service issues and performs authorized operations. |
| [ai](framework/profile-runtime/roles/ai.md) | Defines agent behavior, rules, skills and routing. |
| [archivist](framework/profile-runtime/roles/archivist.md) | Organizes the knowledge base, indexes and links between notes. |
| [editor](framework/profile-runtime/roles/editor.md) | Writes documents and presentation copy. |
| [visual](framework/profile-runtime/roles/visual.md) | Creates illustrations and videos and designs interfaces and slides. |
| [ux](framework/profile-runtime/roles/ux.md) | Reviews user journeys, interface states and the clarity of interface copy. |
| [game](framework/profile-runtime/roles/game.md) | Designs game rules, content and balance. |
| [finance](framework/profile-runtime/roles/finance.md) | Builds financial models in Excel and checks calculations. |
| [shopping](framework/profile-runtime/roles/shopping.md) | Compares products and prices using public sources without placing orders. |
| [three-d](framework/profile-runtime/roles/three-d.md) | Creates and validates artistic and engineering 3D models. |

The [coordinator rules](framework/profile-runtime/default.md) explain how to assign work. See the [limits of authority](framework/profile-runtime/scope.md), [routing rules](framework/profile-runtime/routing.md) and [profile catalog](framework/profile-runtime/catalogue-descriptions.json) for how roles map to individual profiles.

## Why use a model policy?

[MODEL_POLICY.md](framework/MODEL_POLICY.md) is an example to adapt, not a required set of models. It is the template’s single source for model assignments. You can change a model in one place without rewriting the specialist’s responsibilities. The file itself does not configure Hermes.

In the JSON block, each role has one base route in `role_overrides`. Only roles in `hard_roles` get an additional profile from `tiers.hard`. In this example, `software` handles a complete specification with a known edit area and predefined checks. `software-hard` handles complex implementation. These are two profiles for one role, not two roles or a failover mechanism.

If a route is unavailable, the coordinator stops dispatch. The rules prohibit automatic fallback to another model, provider or profile. For independent review, verify that the author and reviewer actually used different model IDs. Changing `effort` on the same model gives a second opinion, not an independent review.

Choose models, providers, hosts, reasoning effort (`effort`) and permissions to suit your project. Model names and availability change. Compare the policy with your profile settings and check which model actually responded. The example grants no permissions in your environment.

## What you need in Hermes

The external `advanced-delegation` plugin supplies the `profile_routes` backend for Hermes Agent’s native `delegate_task`. It is not part of Hermes core and needs separate setup. This workflow does not use `model_map`. Specialists cannot delegate further: `delegation.max_spawn_depth=1`, `delegation.orchestrator_enabled=false`. These limits are not an operating system sandbox.

## Which skills to add

The 19 shared skills in `skills/` include [citation verification](skills/research/citation-verifier/SKILL.md), [document coauthoring](skills/productivity/doc-coauthoring/SKILL.md) and [browser verification](skills/software-development/browser-verification/SKILL.md).

**Your own project skill is often the most useful one.** In `.claude/skills/<name>/SKILL.md`, record how to run and test the project, where its data lives and which pitfalls to watch for. For example, explain how to distinguish a test run that found no tests from one that passed. Include the skill and project rules explicitly in the brief. A native child agent does not inherit the coordinator’s `skills.auto_load` or context files.

## Diagrams

Labels and detail cards are in Russian, as in the original workflow rules. Download each interactive HTML file and open it in a browser. To rebuild the diagrams with Archify, use the editable JSON specifications in `docs/diagrams/*.json`.

**Architecture.** The coordinator assigns work across 15 roles and 16 specialist profiles. The independent tester checks the submitted version without changing it. [Interactive architecture diagram](docs/diagrams/architecture.html)

![Coordinator, specialist profiles and independent review](docs/images/architecture.png)

**Process.** Follow a task from agreement through author checks and review. The verdict determines whether to accept the result, return it for corrections or stop. [Interactive process diagram](docs/diagrams/process.html)

![Task stages, review decisions and returns for corrections](docs/images/process.png)

**Synchronization example.** See how several machines can share one set of rules. The example does not install or run synchronization for you. [Interactive synchronization diagram](docs/diagrams/sync-topology.html)

![Example of sharing workflow rules across machines](docs/images/sync-topology.png)

## License

Original materials are licensed under [MIT](LICENSE). See [third-party notices](THIRD_PARTY_NOTICES.md) for additional terms and sources.
