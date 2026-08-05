# GitHub Copilot for SAP ABAP Demo

This repository contains a demo kit for using GitHub Copilot Agent with
[ABAP Development Tools for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=SAPSE.adt-vscode).
The SAP extension runs a local ADT Model Context Protocol (MCP) server. GitHub
Copilot can call its tools to create, inspect, activate, and test ABAP Cloud
artifacts on a connected SAP system.

The scenario follows SAP's
[RAP130 workshop](https://github.com/SAP-samples/abap-platform-rap130): generate
a Travel and Booking application with the ABAP RESTful Application Programming
Model (RAP), review the generated objects, add a validation, and run ABAP Unit
tests.

## Recommended environment

Use two environments for the lowest-cost reliable setup:

1. Use an SAP BTP trial account to learn ABAP Environment onboarding and
   practice the HTTP destination setup.
2. Use a workshop, partner, customer, or paid SAP BTP ABAP Environment tenant
   with **SAP Joule for Developers, ABAP AI capabilities enabled** for the live
   MCP generator demo.

Do not assume the standard BTP trial includes the Joule entitlement. Confirm
the entitlement and generator availability before scheduling the demo.

SAP BTP is a managed SAP service. You do not deploy the ABAP system into your
own Azure subscription. If SAP currently offers an Azure-backed BTP region, you
can select that region during provisioning, but SAP controls region and
hyperscaler availability.

## Get the tenant and presenter credentials

There are three setup paths. The first path is the fastest way to reproduce the
complete demo. The second path gives an organization its own durable tenant.
The third path is self-service and free, but it may stop before the
Joule-backed generator call.

### Path A: SAP workshop or partner tenant

Use this path for the shortest route to the complete live demo.

1. Create a free [SAP Universal ID](https://account.sap.com).
2. Register for an SAP CodeJam, ABAP Developer Day, SAP workshop, or a partner
   workshop based on
   [SAP RAP130](https://github.com/SAP-samples/abap-platform-rap130).
3. Ask the organizer for a system with all of these capabilities:
   - SAP BTP ABAP Environment, SAP S/4HANA Cloud Public Edition, or SAP
     S/4HANA Cloud Private Edition 2025
   - SAP Joule for Developers, ABAP AI capabilities enabled
   - ABAP Flight Reference Scenario imported
   - A personal developer user
   - Permission to create or use a package, create repository objects,
     activate objects, run RAP generators, and run ABAP Unit tests
4. The organizer should provide:
   - The HTTPS ABAP system URL
   - The identity used for browser sign-in
   - A package or naming convention
   - A transport request, if the system requires one
   - A unique three-character participant suffix
5. Sign in through the browser once, add the destination to VS Code, and run
   the [MCP hard gate](docs/preflight.md#mcp-hard-gate).

SAP's RAP130 repository says SAP-led events provide a dedicated system and
access details. This is the only publicly documented no-cost path that
explicitly provides the prepared Joule-enabled system used by the workshop.

### Path B: Your own SAP BTP enterprise tenant

Use this path when the demo must remain available after an event.

1. Ask your SAP BTP global account administrator to provide an enterprise
   account with commercial or Pay-As-You-Go access. Start from the
   [SAP BTP trial and enterprise account guidance](https://www.sap.com/products/technology-platform/trial.html)
   and the
   [SAP BTP cockpit](https://cockpit.btp.cloud.sap).
2. In the BTP cockpit, create or select a subaccount in a region where
   **SAP BTP ABAP Environment** is available. Confirm current regions and plans
   in the
   [SAP Discovery Center](https://discovery-center.cloud.sap/serviceCatalog/abap-environment?region=all).
3. Add the ABAP Environment entitlement and provision an ABAP system by
   following SAP's current initial setup or booster flow.
4. Obtain the separate entitlement for **SAP Joule for Developers, ABAP AI
   capabilities**. Ask the SAP account team or SAP partner to confirm that the
   entitlement is enabled for this exact ABAP system. Public trial onboarding
   material does not guarantee it.
5. Have the ABAP system administrator create a personal developer business
   user. The user must be able to:
   - Open the ABAP system URL and complete browser authentication
   - Create or use a development package
   - Create, edit, and activate ABAP repository objects
   - Use RAP generators
   - Run ABAP Unit tests
   - Create or select a transport request when required
6. Import the
   [ABAP Flight Reference Scenario](https://github.com/SAP-samples/abap-platform-refscen-flight)
   with the procedure documented by that repository.
7. Pre-create a package such as `ZGHCP_DEMO_ABC`. SAP RAP130 currently uses
   Eclipse ADT for package creation, so treat Eclipse as a preparation tool.
8. Give the presenter the system URL and personal user identity through the
   organization's normal credential channel. Do not create a shared password
   or commit credentials to this repository.
9. Complete every item in [the preflight checklist](docs/preflight.md).

If the ABAP Environment or Joule entitlement is missing from the BTP cockpit,
the repo cannot add it. The BTP global account administrator, SAP account team,
or SAP partner must grant the commercial entitlement.

### Path C: SAP BTP trial

Use the trial to practice ABAP onboarding and validate the ADT connection.

1. Create an [SAP Universal ID](https://account.sap.com).
2. Open the [SAP BTP trial cockpit](https://cockpit.hanatrial.ondemand.com).
3. Create a trial account and choose a region that currently offers ABAP
   Environment. Region availability changes, so follow the choices shown in
   the cockpit rather than relying on a saved region list.
4. Run the **Prepare an Account for ABAP Trial** booster or follow SAP's
   [ABAP Environment trial onboarding tutorial](https://developers.sap.com/tutorials/abap-environment-trial-onboarding.html).
5. Complete the booster-created developer user activation and open the ABAP
   system URL.
6. Install SAP ADT for VS Code, create an HTTP destination, and authenticate
   with that user.
7. Enable the ADT MCP server and run:

   ```text
   List all available ABAP RAP generators using the MCP tool.
   ```

8. Continue with the generator demo only when the response includes
   **OData UI Service from Scratch**. If it is absent, the trial is still useful
   for manual ABAP development, but it does not satisfy this demo's hard gate.

This repository does not claim that a normal BTP trial includes Joule for
Developers. SAP's current public RAP130 material requires a system with the
capability enabled and separately provides one at SAP-led events.

### GitHub presenter account

1. Create a [GitHub account](https://github.com/signup).
2. Obtain access to GitHub Copilot. An individual Copilot plan is the simplest
   self-service path.
3. If the presenter uses Copilot Business or Enterprise, ask the GitHub
   organization or enterprise administrator to enable the
   **MCP servers in Copilot** policy. GitHub documents this policy as disabled
   by default for managed plans.
4. Install the current stable VS Code and sign in to GitHub from the Accounts
   menu.
5. Open GitHub Copilot Chat and confirm Agent mode is available.

The presenter needs four values at rehearsal time:

| Value | Source | Storage rule |
| --- | --- | --- |
| ABAP system HTTPS URL | SAP tenant administrator or workshop organizer | VS Code destination |
| SAP developer identity | SAP Universal ID or tenant-provided identity | Browser sign-in only |
| Demo package and suffix | SAP administrator or presenter | Safe to put in prompts |
| GitHub identity with Copilot | GitHub individual or managed account | VS Code account session |

The SAP ADT extension registers its local MCP server automatically. Do not add
SAP passwords or service keys to `.vscode/mcp.json`. The extension generates
its own local bearer token after `adt.mcpServer.enabled` is turned on.

## Requirements

### Workstation

- Windows, macOS, or Linux.
- Visual Studio Code 1.105.1 or later. SAP ADT for VS Code 1.1.1 declares
  `^1.105.1`.
- [SAP ABAP Development Tools for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=SAPSE.adt-vscode).
- GitHub Copilot access, with the presenter signed in to GitHub in VS Code.
- GitHub Copilot Chat running in Agent mode.
- For Copilot Business or Enterprise, the **MCP servers in Copilot** policy
  enabled by the organization or enterprise administrator.
- Browser access for SAP HTTP authentication.
- Local port `2236` available, or another port from `1024` to `65535`.
- HTTPS access to the SAP tenant and loopback access to
  `http://localhost:<port>/mcp`.

### SAP system

- Preferred: SAP BTP ABAP Environment through an HTTP destination.
- Also supported by SAP's current RAP130 material:
  - SAP S/4HANA Cloud Public Edition
  - SAP S/4HANA Cloud Private Edition 2025
- SAP Joule for Developers, ABAP AI capabilities enabled.
- A non-production development user authorized to create, read, change,
  activate, and test ABAP repository objects.
- Permission to use a development package and a transport request when the
  system requires one.
- A dedicated `Z*` package and unique three-character suffix for demo objects.
- The
  [ABAP Flight Reference Scenario](https://github.com/SAP-samples/abap-platform-refscen-flight),
  including `/DMO/TRAVEL_DATA` and `/DMO/BOOKING_DATA`.
- The **OData UI Service from Scratch** RAP generator exposed through ADT MCP.

SAP's current RAP130 exercise creates the package in Eclipse ADT because package
creation in VS Code is still listed as coming soon. Pre-create the package so
the presentation remains entirely in VS Code.

## Architecture

```mermaid
flowchart LR
    User[Presenter] --> Copilot[GitHub Copilot Agent]
    Copilot --> MCP[Local ADT MCP server]
    MCP --> ADT[SAP ADT extension]
    ADT -->|HTTPS destination| ABAP[SAP BTP ABAP Environment]
```

The MCP server listens only on the local machine and generates a bearer token
when it starts. Never commit or display that token.

## Setup

1. Complete one of the tenant paths above.
2. Confirm the Joule entitlement with the actual presenter user.
3. Import the Flight Reference Scenario.
4. Create a dedicated package such as `ZGHCP_DEMO_ABC`.
5. Install Visual Studio Code, GitHub Copilot, and SAP ADT for VS Code.
6. Run **ABAP: New Destination**, choose **HTTP**, and enter the ABAP Environment
   URL.
7. Run **ABAP: Add Destination as Folder to Workspace** and authenticate.
8. Enable the ADT MCP server. This repository includes the safe setting:

   ```json
   {
     "adt.mcpServer.enabled": true
   }
   ```

9. Run **MCP: List Servers** and confirm the ADT MCP server is running.
10. Open GitHub Copilot Chat in Agent mode, open **Configure Tools**, and enable
   the ADT MCP tools.
11. Complete [the preflight checklist](docs/preflight.md).

## Presentation

The
[GitHub Pages presentation](https://sabajamalian.github.io/adt-abap-ghcp-usecase/)
walks through the architecture, provisioning paths, credentials, preflight,
demo prompts, and safety gates. Use the arrow keys to move through the deck and
press `N` to show presenter notes.

## Demo materials

- [Preflight checklist](docs/preflight.md)
- [Presenter script](docs/demo-script.md)
- [Prompt library](docs/prompt-library.md)
- [Repository Copilot instructions](.github/copilot-instructions.md)
- [GitHub Pages slide deck](docs/index.html)

## Security and safety

- Use a disposable development tenant or isolated namespace, never production.
- Review every generated change before activation.
- Require confirmation for write and activation tool calls.
- Do not commit SAP credentials, destination secrets, tenant-specific private
  information, or the generated MCP bearer token.
- Prepare a generated-object checkpoint and a short recording in case the
  tenant, entitlement, or network is unavailable during the presentation.

## Sources

- [SAP ADT for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=SAPSE.adt-vscode)
- [SAP RAP130 workshop](https://github.com/SAP-samples/abap-platform-rap130)
- [GitHub Copilot MCP prerequisites](https://docs.github.com/en/copilot/how-tos/provide-context/use-mcp-in-your-ide/extend-copilot-chat-with-mcp)
- [SAP BTP ABAP Environment trial onboarding](https://developers.sap.com/tutorials/abap-environment-trial-onboarding.html)
