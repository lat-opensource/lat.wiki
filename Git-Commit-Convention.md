# LAT Git commit convention (derived from historical commits)

The following convention supplements the project history to keep changes
traceable.

## Basic title format

- **Recommended format:** `<scope>[, <type>]: <concise description>`.
- **Scope:** a module or subproject name such as `LATX`, `lat`, `KZT`, or
  `linux-user`, consistent with the path or subsystem.
- **Type:** common types are `feat` (new feature), `fix` (bug fix), and `opt`
  (optimization). Use `temporary fix` for a temporary fix and `Build(deps)` for
  dependency or CI maintenance when appropriate.
- **Subject:** a one-sentence, concise English summary in imperative or
  declarative form, without a trailing period.

## Type convention

| Type | Meaning / use | Example title fragment |
| --- | --- | --- |
| `LATX, infra` | Infrastructure, build, or CI/CD change that does not change product behavior | `LATX, infra: Add tracing for ...` |
| `LATX, feat` | Product-facing behavior or capability | `LATX, feat: introduce smc ...` |
| `LATX, fix` | Bug fix | `LATX, fix: Handle null ...` |
| `LATX, opt` | Performance or implementation optimization | `LATX, opt: Refine glue ...` |
| `LATX, refactor` | Function or feature refactoring | `LATX, refactor: Split ...` |
| `LATX, style` | Behavior-neutral formatting or comment change | `LATX, style: Reflow comments` |
| `LATX-X64, *` | Change limited to 64-bit; `*` uses the types above | `LATX-X64, fix: ...` |
| `linux-user` | linux-user work such as syscall changes | `linux-user, fix: ...` |
| `LATX, docs` | Documentation | `LATX, docs: Update convention` |
| Other historical types | Special cases can use `temporary fix` or `Build(deps)` | `Build(deps): Bump ...` |

Separate scope and type with a comma, and type and description with a colon. If
there is no type, use a colon directly, for example:
`cpus: Make {start,end}_exclusive() recursive`.

### `feat` versus `infra`

#### `feat`: product-level capability

Use `feat` when the change adds an observable translator capability or behavior.

Typical cases:

- a new API, instruction translation, or instruction support;
- a new command-line option or feature switch;
- new product logic or a user-visible behavior.

Ask: “Would users care if this appeared in the release notes?” If yes, use
`feat`.

#### `infra`: engineering infrastructure

Use `infra` for engineering environment, build systems, CI/CD, tools, or
developer-only tracing and analysis that do not change product behavior.

Typical cases:

- changes to Makefile, CMake, Meson, or Bazel;
- developer-only tracing or analysis tools.

Ask: “Can users observe a behavior change?” If not, use `infra`.

## Title examples

- `LATX, feat: Support CONFIG_LATX_GLUE_MASK in indirect jmp glue`
- `LATX, opt: Reduce thread contention in fast path`
- `Build(deps): Update meson to 1.3.0`

## Commit body requirements

1. **Keep a body when useful.** Other than `style`, `docs`, or an extremely
   simple change whose subject says everything, do not omit the body.
2. **State the fixed target for a `fix`.** Name the application, test suite, or
   Git issue being fixed so that it can be traced.
3. **Recommended body content:**
   - describe background, motivation, approach, and validation without
     overloading the subject;
   - keep one commit focused on one topic and avoid unrelated changes;
   - for a temporary fix or risk, state scope, alternatives, and follow-up work.

## Pre-commit checklist

- Keep the title reasonably short and do not end the subject with a period.
- Does the title include a scope consistent with the subsystem?
- Does the type fit the change, including `temporary fix` or `Build(deps)` when
  appropriate?
- Does the description identify the change or reason instead of using vague
  wording such as “update code” or “fix bug”?
- Does the commit have a body as described above, especially for a `fix`?
- If the change is temporary or has planned follow-up, does the body state the
  TODO or follow-up?
