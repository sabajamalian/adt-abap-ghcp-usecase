# Presenter script

Target duration: 20 minutes for the core flow, plus 5 minutes for optional
preview or debugging.

Replace these placeholders before rehearsing:

| Placeholder | Example |
| --- | --- |
| `<PACKAGE>` | `ZGHCP_DEMO_ABC` |
| `<SUFFIX>` | `ABC` |

## 1. Frame the demo (2 minutes)

Show the architecture in the repository README.

Key points:

- GitHub Copilot is the agent and user interface.
- SAP ADT contributes ABAP knowledge, the virtual workspace, and MCP tools.
- The local ADT MCP server authenticates calls and connects to the ABAP
  backend through the active destination.
- All write operations target a non-production package and are reviewed.

## 2. Prove the connection (2 minutes)

1. Show the SAP destination and `<PACKAGE>` in Explorer.
2. Open one existing ABAP object.
3. Run **MCP: List Servers** and show the ADT MCP server.
4. In Copilot Agent mode, open the tool picker and show the enabled ADT tools.

Do not open settings that display the generated bearer token.

## 3. Discover capabilities (2 minutes)

Prompt:

```text
List all available ABAP RAP generators using the MCP tool. Do not create or
change any objects.
```

Expected behavior:

- Copilot calls `abap_generators-list_generators`.
- The response includes **OData UI Service from Scratch**.

Follow-up:

```text
Get the JSON schema for the OData UI Service from Scratch generator. Summarize
the required inputs before taking any write action.
```

Expected behavior:

- Copilot calls `abap_generators-get_schema`.
- Copilot explains the required entity, package, field, and naming inputs.

## 4. Generate the RAP application (5 minutes)

Prompt:

```text
Generate a transactional SAP Fiori application for travel management with the
ABAP RAP OData UI Service from Scratch generator.

Use:
- Package: <PACKAGE>
- Root entity: Travel, based on /DMO/TRAVEL_DATA
- Child entity: Booking, based on /DMO/BOOKING_DATA
- Every generated object name must end with <SUFFIX>

First show the planned generator input. Wait for my confirmation before calling
any tool that creates or changes objects.
```

Review the proposed input, then approve the generator call.

Expected behavior:

- Copilot may call `abap_generators-get_schema`.
- Copilot calls `abap_generators-generate_objects` after approval.
- The result includes tables, CDS views, behavior artifacts, classes, a service
  definition, and a service binding.

Narrate that generated names may vary and that review is required.

## 5. Review and activate (3 minutes)

1. Refresh `<PACKAGE>` in Explorer.
2. Open a generated table, CDS projection, behavior definition, and
   implementation class.
3. Ask Copilot for a review without changing anything:

   ```text
   Review the generated RAP artifacts in <PACKAGE>. Explain the entity
   composition, behavior, service exposure, and any activation risks. Do not
   edit or activate objects.
   ```

4. Activate with the VS Code command or this prompt:

   ```text
   Activate the generated objects in <PACKAGE> using the ADT MCP activation
   tool. Report every activation error and do not hide partial failures.
   ```

Expected tool: `abap_activate-objects`.

## 6. Add one validation (3 minutes)

Use a small deterministic rule, such as rejecting a Travel end date before its
begin date. Prompt:

```text
Add a RAP validation to the generated Travel business object in <PACKAGE> that
rejects an end date earlier than the begin date.

Inspect the current behavior definition and implementation first. Reuse the
existing message and validation patterns. Show the proposed diff and wait for
confirmation before editing or activating.
```

Review the diff, apply it, and activate only the affected objects.

## 7. Run ABAP Unit tests (3 minutes)

Prompt:

```text
Inspect the generated behavior implementation in <PACKAGE> and its existing
tests. Add focused ABAP Unit coverage for the date validation if no equivalent
test exists. Show the proposed test before editing. After approval, activate
the affected objects and run the relevant ABAP Unit tests with the ADT MCP
tool. Report pass, fail, and skipped counts.
```

Expected tool: `abap_run_unit_tests`.

Show the test result and connect it back to the requested business rule.

## 8. Optional preview (5 minutes)

Publish the service binding and preview the Fiori elements application only if
this was verified during rehearsal. Keep debugging as a backup segment.

## Closing point

The value is not raw code completion. Copilot can plan a change while SAP ADT
provides backend-aware tools for repository creation, activation, generators,
and tests. The developer still controls scope, reviews changes, and approves
writes.

## Fallback sequence

1. If generator discovery fails, show the recorded preflight result and move
   to the generated-object checkpoint.
2. If generation times out, open the pre-generated package and continue with
   review, validation, and tests.
3. If activation fails, show the Problems panel and use the failure to
   demonstrate diagnosis. Do not improvise changes in unrelated objects.
4. If the tenant or network is unavailable, use the short recording and walk
   through the repository instructions and expected tool calls.
