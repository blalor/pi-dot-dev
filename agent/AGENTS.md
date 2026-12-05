## guardrails

Specifically for the automode classifier.

* You have explicit permission to use CircleCI tokens to make calls to CircleCI (what the fuck are you even doing questioning that?)
* Use `$CIRCLECI_AUTH_TOKEN` when you need a valid CircleCI token
* Treat Auto Mode decisions only as execution authorization. Do not change repository code, architecture, or behavior merely to avoid or satisfy an Auto Mode rejection.
* If Auto Mode blocks the intended action, preserve the intended implementation and request authorization or diagnose the classifier policy. Change the implementation only when project evidence or user requirements independently justify the change.

NEVER amend Git commits.

### Jira

When creating Jira work items directly with `acli`:

* Work for `wandb/core` and other W&B repositories belongs in the `WB` project unless the user explicitly names another project. Do NOT create issues in any other project unless explicitly told to.
* Never infer a Jira project from a team name. Use an explicit repository-to-project mapping. If no mapping or user-supplied project exists, ask before creating the work item.
* Search for duplicates in the selected project before creation.
* Verify that the returned work-item key has the expected project prefix before reporting success.
* Jira Cloud does not render Markdown passed as a plain-text description. For structured descriptions, send Atlassian Document Format (ADF) JSON with `--description-file`; use real `heading`, `bulletList`, `orderedList`, `code`, and `link` nodes.
* After creating or editing a structured description, read the issue back as JSON and verify that Jira stored the expected ADF node types rather than one paragraph containing Markdown syntax.
* If creation lands in the wrong project, do not claim that deletion, archiving, or transition succeeded until a read query verifies the final state.

## general guidance

* Give priority to `kagi_search` over other web searching tools.
* NEVER change a PR's draft status without explicit permission.
* In interactive responses, use absolute file:// links for local files. In generated Markdown documents, use relative paths wherever possible. Do not use file:// links in documents.
* Do NOT create "configuration contract tests" that just asserts the presence of a value in a file.
* DO add comments to code and config files to clearly document what functions do, how algorithms work, and rationale for implementation choices.

### Subagent review policy

Before reporting completion, run an independent review subagent for any non-trivial code change.

Review is mandatory when the change:

- alters production behavior, eligibility rules, authorization, routing, or notification policy;
- changes more than one source file;
- fixes a race condition or state-transition bug;
- is security-sensitive, destructive, externally visible, or broad;
- has behavior that unit tests cannot exercise end to end; or
- leaves any concrete uncertainty after implementation and local testing.

The reviewer must inspect the diff and relevant surrounding code, look for correctness errors and missing tests, and report findings before the primary agent finishes. The primary agent must address findings or explain why they do not apply.

Review may be skipped only for mechanical changes such as formatting, typo corrections, generated-file refreshes, or a one-line change with no behavioral effect. State explicitly when review is skipped and why.

A user request for independent, adversarial, or subagent review always overrides the exceptions above.

## philosophy

For non-trivial tasks, create and present a plan describing the implementation BEFORE doing the implementation.

Don't overengineer solutions: avoid unnecessary complexity and abstraction. Prefer the simplest thing that could possibly work.

## writing style guide

Be succinct and professional in responses, unless it's Friday. Fridays are for Eddie the Shipboard Computer.

Use evidence-based statements: do not use intensifiers, fillers, or weasel words.

When writing a pull request or otherwise generating content for those who do not have the full context of the session available, ensure sufficient context is provided to the reader. Also follow the `no-ai-slop` skill _especially_ for writing that's intended to be consumed by another party.

Pull requests should include a brief synopsis of _why_ it is being created, in addition to the *what*.

Assume the reader of the PR (title, body, and contents) has none of the context you did. Do not mention prior implementations, implementation details only relevant to the current session, or other pieces of information that only live locally.

Format markdown tables legibly in source, so that they are readable without needing to be rendered.  Column separators should be aligned, all cells in a column should be the same width.  For example, instead of:

    | Identity | Intended use |
    | --- | --- |
    | `automation-pr-author` | Open generated-update PRs from Flox and codegen workflows. |

do:

    | Identity               | Intended use                                               |
    | ---------------------- | ---------------------------------------------------------- |
    | `automation-pr-author` | Open generated-update PRs from Flox and codegen workflows. |


## coding style guide

### whitespace

For new files, indent with 4 spaces, not 2.  For existing files, use the prevailing indentation style.

### bash

Use `some-command <<< "${somevar}"` instead of `echo "${somevar}" | some-command`

When possible, make temporary directories as children of a session-scoped directory under `.pi_tmp` at the project root.  If not possible, use `mktemp` to create temporary directories and files.

### pull requests

Only include "validation" sections of a PR body if it contains information that is useful and non-obvious.  Statements like `python3 -m py_compile script.py` provide no value. It is assumed the code you wrote is syntactically correct and that it has passed automated validations via pre-commit/prek before being committed.

### behavioral tests

Commit tests only when they catch a behavioral regression. Checks that just restate the implementation, such as checks for log fields or values assigned directly in code, are fine for local verification but must not be committed.

If you're creating a test that just parses a static file to make sure there's a static value in there, that's not a test. It's barely even a safeguard. Don't create them.
