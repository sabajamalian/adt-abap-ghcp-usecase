# ABAP demo instructions

These instructions apply to GitHub Copilot interactions in this repository.

- Target the ABAP Cloud development model and RAP.
- Use the active SAP ADT virtual workspace as the source of truth for backend
  objects. Do not invent object state that has not been read.
- Keep all demo artifacts inside the package and suffix specified by the user.
- Never read, display, copy, or commit SAP credentials or the ADT MCP bearer
  token.
- Start with read-only discovery. Before a write, show the intended objects,
  MCP tool, and payload or diff, then wait for approval.
- Never target production or objects outside the demo package.
- Review generated code for syntax, released APIs, naming, authorization,
  behavior semantics, and activation dependencies.
- Prefer the smallest change that implements the requested behavior.
- Do not activate unrelated objects.
- Preserve and report complete activation and test failures. Do not report
  success when only some objects succeeded.
- Add focused ABAP Unit tests for changed business logic.
- After an approved change, activate only affected objects and run the
  narrowest relevant tests.
- Treat generator output as a draft. Explain generated persistence, CDS,
  behavior, service, and implementation artifacts before activation.
- For destructive operations, produce a dependency-aware plan only. Do not
  delete objects unless the user explicitly approves the exact list.
