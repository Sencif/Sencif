# [SimpleCalc] — Global Project Definition

This document establishes the cross-cutting rules of the project. Iterations must comply with it. Paths are relative to the directory containing this file.

> Sencif example project. Replace this definition and the example intention when starting your own project.

## 1. Purpose

Develop a console calculator that performs basic arithmetic operations on two integers, without requiring a graphical interface or external services.

## 2. Functional Requirements

Requirements describe the target scope; they may be completed across several iterations.

<a id="req-001"></a>
### REQ-001 — Addition

The user can enter two integers and obtain their sum.

<a id="req-002"></a>
### REQ-002 — Subtraction

The user can enter two integers and obtain the result of subtracting the second from the first.

<a id="req-003"></a>
### REQ-003 — Input Validation

The application rejects unsupported operations, non-integer operands and invocations with an incorrect number of arguments. It displays a clear message and exits with a nonzero exit code, without displaying an incorrect result.

## 3. Key Concepts

- **Operand:** integer on which an operation is performed.
- **Operation:** calculation requested by the user (addition or subtraction).
- **Result:** integer obtained by applying the operation to the two operands.

## 4. Quality and Security

- Separate calculation logic from console input and output.
- Check inputs before performing calculations.
- Cover valid cases and errors with automated tests.
- Do not execute input expressions as code or store user information.

## 5. Technology

- Python 3.10 or later.
- Python standard library, with no third-party dependencies.
- `unittest` for automated tests.
- PlantUML for architecture and implementation diagrams.

## 6. Architecture

The application will be organized into two components:

- **Presentation:** `../main.py`. Receives arguments, validates input, invokes the calculation logic and displays the result or error.
- **Calculation logic:** `../calculator.py`. Implements arithmetic operations independently of the console.

Tests will be located in `../tests/`.

Presentation depends on calculation logic, but not the reverse. The [target architecture diagram](arch.svg) represents this separation. The indicated source files are planned, not yet implemented.

## 7. Incremental Development

Development will proceed through vertical functional increments. Each increment will implement only the requested functionality and essential dependencies, add automated tests and verify that previous functionality does not break.

- First increment: add two integers and validate related inputs (REQ-001 and partial coverage of REQ-003). See the [example intention](intention-catalog/intention-example/intention-example.md).
- Subsequent increment: add subtraction (REQ-002) and complete validation of supported operations (REQ-003).

## 8. Deployment

No external deployment is required. The application will run locally from the project root using Python, for example, `python main.py add 2 3` once the first intention has been implemented. Tests will run with `python -m unittest discover -s tests`.