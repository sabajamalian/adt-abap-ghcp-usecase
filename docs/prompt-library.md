# Prompt library

Replace `<PACKAGE>`, `<SUFFIX>`, and object names before use. Start with
read-only prompts, then approve the smallest required write.

## Environment check

```text
Use only read-only ADT MCP tools. Identify the connected ABAP destinations,
confirm that <PACKAGE> is accessible, and report which RAP generators are
available. Do not create, edit, activate, or transport anything.
```

## Generator discovery

```text
List all available ABAP RAP generators using the MCP tool. For each generator,
give its name and purpose. Do not create or change objects.
```

## Schema inspection

```text
Get the JSON schema for the OData UI Service from Scratch generator. Summarize
required and optional fields, naming constraints, and entity relationship
inputs. Do not run the generator.
```

## RAP generation

```text
Generate a transactional SAP Fiori application with the ABAP RAP OData UI
Service from Scratch generator.

Use:
- Package: <PACKAGE>
- Root entity: Travel, based on /DMO/TRAVEL_DATA
- Child entity: Booking, based on /DMO/BOOKING_DATA
- Suffix: <SUFFIX>

Validate the package, source structures, and generator inputs first. Show the
final generator payload and wait for confirmation before creating objects.
```

## Read-only architecture review

```text
Review the RAP artifacts in <PACKAGE> without changing them. Trace the root and
child entities from persistence through CDS projections, behavior definitions,
implementation classes, service definition, and service binding. Flag missing
objects, naming inconsistencies, and likely activation errors.
```

## Activation

```text
Use the ADT MCP activation tool to activate only the generated objects in
<PACKAGE>. Preserve the complete error output for failed objects and report
partial success explicitly.
```

## Validation

```text
Add a RAP validation that rejects a Travel end date earlier than its begin
date. Inspect existing behavior and message patterns first. Make the smallest
change, show the diff, and wait for confirmation before editing or activation.
```

## Unit tests

```text
Add focused ABAP Unit tests for the Travel date validation if equivalent tests
do not already exist. Cover one valid interval and one invalid interval. Show
the proposed test before editing. After approval, activate the affected objects
and run only the relevant tests with the ADT MCP tool.
```

## Failure diagnosis

```text
Analyze these activation or test failures using the current objects in
<PACKAGE>. Identify the first root-cause error, affected dependencies, and the
smallest corrective change. Do not edit or activate until I approve the plan.
```

## Cleanup planning

```text
List every object created for suffix <SUFFIX> in <PACKAGE>. Produce a
dependency-aware cleanup plan, but do not delete or change any object.
```
