# Demo preflight

Run this checklist with the presenter account and presentation laptop. Stop at
the first failed gate.

## One week before

- [ ] A non-production SAP BTP ABAP Environment tenant is available.
- [ ] SAP Joule for Developers, ABAP AI capabilities are enabled on the tenant.
- [ ] The presenter has an ABAP development user and can authenticate through
      the browser.
- [ ] The user can create, edit, activate, and test objects in the demo package.
- [ ] A dedicated package such as `ZGHCP_DEMO_ABC` exists.
- [ ] A transport request exists if the tenant requires one.
- [ ] The three-character suffix is unique on the tenant.
- [ ] The ABAP Flight Reference Scenario is installed.
- [ ] `/DMO/TRAVEL_DATA` and `/DMO/BOOKING_DATA` can be opened.
- [ ] The full demo has been completed once on this tenant.

## Workstation

- [ ] Visual Studio Code is version 1.105.1 or later.
- [ ] SAP ADT for VS Code is installed and enabled.
- [ ] GitHub Copilot is installed and the presenter is signed in.
- [ ] GitHub Copilot Chat offers Agent mode.
- [ ] For a managed Copilot seat, the **MCP servers in Copilot** policy is
      enabled.
- [ ] The presentation network can reach GitHub and the SAP tenant over HTTPS.
- [ ] Local port `2236` is available. If it is not, configure another port from
      `1024` to `65535` with `adt.mcpServer.port`.
- [ ] Screen sharing, browser pop-ups, and SAP authentication have been tested.

## ADT connection

- [ ] **ABAP: New Destination** creates an HTTP destination successfully.
- [ ] **ABAP: Add Destination as Folder to Workspace** completes authentication.
- [ ] The SAP destination appears as a folder in Explorer.
- [ ] The demo package can be added with
      **ABAP: Add Package as Folder to Workspace**.
- [ ] An existing object opens and language features load.
- [ ] A harmless edit can be saved and activated in a scratch object.

## MCP hard gate

- [ ] `adt.mcpServer.enabled` is `true`.
- [ ] VS Code reports that the ADT MCP server is running.
- [ ] **MCP: List Servers** includes the ADT MCP server.
- [ ] GitHub Copilot Agent's tool picker includes and enables the ADT MCP tools.
- [ ] The generated MCP bearer token is not visible in the workspace or
      presentation material.
- [ ] This prompt succeeds:

  ```text
  List all available ABAP RAP generators using the MCP tool.
  ```

- [ ] The result includes **OData UI Service from Scratch**.
- [ ] This prompt returns a schema:

  ```text
  Get the JSON schema for the OData UI Service from Scratch generator.
  ```

If either generator check fails, do not continue with the live generation
segment. Check the Joule entitlement, tenant support, destination, active
workspace folder, and MCP tool selection.

## Final rehearsal

- [ ] The package is empty or reset to the expected starting checkpoint.
- [ ] All prompts contain the correct package and unique suffix.
- [ ] The presenter knows which MCP write calls require approval.
- [ ] Generation, activation, and unit-test durations have been measured.
- [ ] The generated object names have been recorded.
- [ ] The Fiori preview URL and browser authentication work, if preview is in
      scope.
- [ ] A checkpoint with generated and activated objects is available.
- [ ] A short recording or screenshots cover the generation and test results.
- [ ] Notifications, unrelated windows, and credentials are hidden.

## Pass criteria

The live demo is ready only when Copilot Agent can list the RAP generators,
retrieve the generator schema, and perform a harmless read-only ADT MCP call
against the intended tenant.
