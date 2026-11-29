# Intention: Add two integers

## 1. Intent

Allow the user to add two integers from the console and obtain the result immediately. The aim is to provide a first functional, executable increment of SimpleCalc.

This intention covers [REQ-001](../../project-definition.md#req-001) and partially addresses [REQ-003](../../project-definition.md#req-003), according to the [global project definition](../../project-definition.md).

## 2. Domain Context

- **Operand:** each of the two integers entered by the user.
- **Addition:** operation identified by the `add` argument.
- **Result:** sum of the two operands, which may be positive, negative or zero.

## 3. Success Criteria

1. The invocation `python main.py add 2 3` displays `5` and exits with a zero exit code.
2. Negative operands and zero are supported; for example, `add -4 1` produces `-3` and `add 0 0` produces `0`.
3. If an operand is not an integer or an argument is missing or extra, a clear error message is displayed and the application exits with a nonzero exit code, without displaying a result.
4. Any operation other than `add` is rejected in a controlled manner, including `subtract`, which remains pending for the next increment.
5. Addition logic can be used and tested independently of the console.

## 4. Validation

- Run unit tests of addition logic using positive numbers, negative numbers and zero (criteria 1, 2 and 5).
- Run integration tests of the console application through actual invocations, checking output and exit codes for valid cases and the specified errors (criteria 1 through 4).
- Review that calculation logic does not depend on presentation (criterion 5).

## 5. Constraints

- Respect the technology and architecture of the global project definition.
- Implement only addition and the validations essential to this increment. Do not yet implement subtraction, other operations or graphical interfaces.

## 6. Ethical Considerations

No particular ethical risks have been identified. Tests will use only fictitious numbers and arguments, without personal data.
