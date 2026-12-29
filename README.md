# AI Factory Core

Shared engineering references for human contributors and software agents.

## Using this guidance

1. Read the project's AGENTS.md and approved scope. Runtime restrictions and owner approvals govern execution. Project rules take precedence over shared defaults. If instructions conflict over authority or scope, pause and ask the owner.
2. Cover the [documentation essentials](patterns/standard_project_docs.md) using existing files. Compare [architecture patterns](patterns/architectural_patterns.md) and the [technology radar](knowledge/technology_radar.md) with project constraints.
3. Select relevant [roles](roles/roles_and_personas.md) and [skills](skills/required_skills.md). These describe expertise and grant no permissions. The optional [v2 role example](patterns/agent_configuration_template.yaml) replaces model assignments with profile names. Existing v1 consumers need an adapter before switching.
4. Follow the [delivery and approval workflow](patterns/agentic_work_patterns.md) and [engineering standards](patterns/hygiene_and_standards.md). Builders commit locally. Independent reviewers return findings. The human owner handles publication and merge.

## Maintaining shared knowledge

Propose reusable, sanitized lessons through reviewed changes. Keep credentials, private project details and operational records out of this public repository. Consumers should pin an approved commit, expose only selected files read-only and record the revision with each job. Updating this repository does not update deployed snapshots.
