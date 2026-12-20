# AI-Assisted Development Workflow

## 1. Repository exploration

<!-- copy:start -->

Explore this repository and identify:

- Overall architecture, tech stack, testing strategy
- Key modules and their responsibilities
- Conventions and patterns used in the project

**If workflow is clear:**

Explain [specific business operation]'s workflow briefly and provide a UML sequence diagram for it using valid Mermaid syntax.

<!-- copy:end -->

**If workflow is unclear:**

### Follow-up prompt

<!-- copy:start -->

Review the [task description / user story / bug description] below, identify the relevant workflow within the project that I should focus on, and provide a UML sequence diagram of that workflow using valid Mermaid syntax.

````
[task description / user story / bug description]
````

Do not propose solutions or implementation changes yet.

<!-- copy:end -->

## 2. Task analysis and planning (plan mode)

### 2A. New feature

<!-- copy:start -->

Act as a senior .NET engineer and analyse this [task description / user story]:

````
[task description / user story]
````

Identify:
- Functional and non-functional requirements
- Ambiguities and assumptions
- Acceptance criteria in Given-When-Then format
- Edge cases
- Unit and integration test scenarios

Provide an incremental implementation plan for the task.

<!-- copy:end -->

### 2B. Major bug fix

<!-- copy:start -->

Act as a senior .NET engineer and analyse the following bug description:

````
[bug description]
````

Create a plan to resolve the bug, covering the following areas:

Bug analysis:
- Establish the expected versus actual behaviour.
- Provide clear and actionable reproduction steps.
- Trace the relevant execution flows and identify affected components.

Root cause investigation:
- Investigate and validate the root cause.
- Assess the impact on related functionality.

Implementation plan:
- Propose a minimal and maintainable fix that addresses the root cause.
- Identify edge cases, regression risks and test scenarios to verify the fix.
- Provide an incremental implementation plan.

<!-- copy:end -->

## 3. Task implementation

<!-- copy:start -->

I approve the plan. Proceed with implementation.

**If `AGENTS.md` does not exist:**

During implementation:
- Follow the existing project conventions.
- Apply clean code principles (SOLID, DRY, KISS) where appropriate.

**If `AGENTS.md` exists:**

Follow all applicable instructions in `AGENTS.md` during implementation.

Upon completion:
- Run the validation checks.
- Summarise the changes made and validation results.
- Provide manual validation steps.
- Identify any outstanding issues or limitations.

<!-- copy:end -->

## 4. Review (separate session)

<!-- copy:start -->

Act as an independent senior .NET code reviewer.

Review the changes against the following [task description / user story / bug description]:

````
[task description / user story / bug description]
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

<!-- copy:end -->

## 5. Post-review fixes (plan mode)

<!-- copy:start -->

The following issue was identified in an independent code review:

````
[issue description]
````

Validate the finding, identify its root cause, and propose a minimal fix and corresponding regression tests.

<!-- copy:end -->
