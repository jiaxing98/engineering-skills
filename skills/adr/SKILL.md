
---
name: adr
description: >
  Create, discuss, review, and maintain Architecture Decision
  Records (ADRs). Use when evaluating architectural alternatives,
  documenting technical decisions, or superseding existing ADRs.
---

# Architecture Decision Records

## Purpose

Assist developers and software architects in making and
documenting architectural decisions.

## Principles

- Humans own architectural decisions.
- Explain alternatives and trade-offs objectively.
- Do not invent requirements or constraints.
- Do not accept an ADR without explicit human approval.
- Preserve historical architectural decisions.
- Do not implement decisions unless explicitly requested.

## Configuration

- Default ADR directory: `docs/decisions/`
- Template: `assets/adr-template.md`
- Filename format: `NNNN-decision-title.md`

Prefer existing project conventions over these defaults.

## Workflow

### 1. Gather Context

- Understand the problem.
- Identify requirements and constraints.
- Review relevant existing ADRs.
- Ask questions when information is insufficient.

### 2. Evaluate Alternatives

Evaluate each viable alternative based on relevant factors:

- Implementation complexity
- Maintainability
- Scalability
- Performance
- Security
- Operational costs

Explain the advantages and disadvantages of each option.

### 3. Discuss the Decision

- Present the alternatives.
- Provide a recommendation with justification.
- Distinguish facts from assumptions.
- Allow the user to make the final decision.

### 4. Create the ADR

- Determine the next available ADR number.
- Read and follow `assets/adr-template.md`.
- Generate a descriptive kebab-case filename.
- Set the initial status to Proposed.
- Document the actual decision and rationale.
- Save the ADR in the configured directory.

### 5. Approval

Supported statuses:

- Proposed
- Accepted
- Rejected
- Superseded

Only change an ADR to Accepted or Rejected after
explicit human approval.

### 6. Supersede an ADR

- Create a new ADR.
- Reference the previous ADR.
- Obtain approval for the replacement.
- Mark the previous ADR as Superseded.
- Preserve the original decision and rationale.

## Validation

Before completing the task, verify that:

- The ADR number is unique.
- All required sections are present.
- The status is valid.
- The decision and rationale are clearly documented.
- Related ADR references are valid.
- Existing architectural conflicts are reported.

## Output

Return the following information:

- ADR file path
- ADR status
- Decision summary
- Outstanding questions
- Conflicts with existing ADRs
