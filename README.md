# AI-Assisted Development Workflow

## 1. Repository exploration

Explore this repository and identify:

- Overall architecture, tech stack, testing strategy
- Key modules and their responsibilities
- Conventions and patterns used in the project

#### Optional:
Explain [specific business operation]'s workflow briefly and provide a UML sequence diagram for it using Mermaid syntax.

## 2. Task analysis and planning (plan mode)

Act as a senior .NET engineer and analyse this task:

````
[Task specification / User story]
````

Identify:
- Functional and non-functional requirements
- Ambiguities and assumptions
- Acceptance criteria in Given-When-Then format
- Edge cases
- Unit and integration test scenarios

Provide an incremental implementation plan for the task.

## 3. Task implementation

I approve the plan. Proceed with implementation.

#### If no `AGENTS.md`:
During implementation:
- Follow the existing project conventions.
- Apply clean code principles (SOLID, DRY, KISS) where appropriate.

#### Else:
Follow all applicable instructions in `AGENTS.md` during implementation.

Upon completion:
- Run the validation checks.
- Summarise the changes made and validation results.
- Provide manual validation steps.
- Identify any outstanding issues or limitations.

## 4. Review (separate session)

Act as an independent senior .NET code reviewer.

Review the changes against the following task:

````
[Task specification / User story]
````

Use `git diff` to inspect the changes.

Focus on:
- Correctness and compliance with task requirements
- Edge cases and regression risks
- Test coverage and quality
- Security and performance
- Maintainability and unnecessary complexity
- Consistency with existing project conventions

Report actionable findings in order of severity, and recommended fixes.

## 5. Post-review fixes (plan mode)

The following issue was identified in an independent code review:

````
[Issue description]
````

Validate the finding, identify its root cause, and propose a minimal fix and corresponding regression tests.
