# Engineering Skills

A small collection of reusable Agent Skills for common engineering
workflows. Each skill is self-contained and includes the instructions
and reusable resources it needs.

## Available Skills

| Skill | Purpose | Included resources |
| --- | --- | --- |
| [adr](skills/adr/SKILL.md) | Create, review, and maintain Architecture Decision Records. | [ADR template](skills/adr/assets/adr-template.md) |
| [git-practice](skills/git-practice/SKILL.md) | Prepare, validate, create, and amend focused Git commits. | [Commit-message template](skills/git-practice/assets/git-practice-template.md); [issue-tracker reference](skills/git-practice/reference/issue-tracker-references.md) |

## Repository Structure

```text
engineering-skills/
|-- README.md
`-- skills/
    |-- adr/
    |   |-- SKILL.md
    |   `-- assets/
    |       `-- adr-template.md
    `-- git-practice/
        |-- SKILL.md
        |-- assets/
        |   `-- git-practice-template.md
        `-- reference/
            `-- issue-tracker-references.md
```

## Using a Skill

Install skills from a target project with the
[Skills CLI](https://skills.sh). It installs the selected skill and
its supporting `assets/` and `reference/` directories together.

The CLI requires Node.js 22.20 or newer. To choose skills and a coding
agent interactively, run:

```bash
npx skills add jiaxing98/engineering-skills
```

To install a specific skill for Codex without the interactive selector:

```bash
npx skills add jiaxing98/engineering-skills --skill adr -a codex
npx skills add jiaxing98/engineering-skills --skill git-practice -a codex
```

Run the commands from the target project. Omit `--skill` to choose from
all skills in this repository, or use the CLI's agent selector for an
agent other than Codex. Add `-g` only when the skills should be
available across projects.

## Skill Notes

### ADR

The ADR skill defaults to `docs/decisions/` and uses the filename
pattern `NNNN-decision-title.md`. It provides a template for proposed
decisions and preserves the requirement for human approval.

### Git Practice

The Git Practice skill supports Conventional Commit-style messages,
commit review, creation, and amendment. It keeps issue references
platform-aware for GitHub, GitLab, Azure DevOps, Jira, and other
configured trackers. The included commit-message template uses comment
placeholders, making it suitable for Git's normal commit-template
cleanup.

Project-specific rules, such as issue-reference formats and branch
conventions, belong in the target project's `AGENTS.md` or equivalent
agent configuration.

## Adding Skills

Add each new skill beneath `skills/` with a `SKILL.md` file containing
valid Agent Skills frontmatter and task-specific instructions. Add
templates under `assets/` and supporting, on-demand documentation under
`reference/` only when they directly support the skill. Update the
Available Skills table and repository tree when the on-disk structure
changes.

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [Skills CLI](https://github.com/vercel-labs/skills)
- [Git documentation](https://git-scm.com/doc)
