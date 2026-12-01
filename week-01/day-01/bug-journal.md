
# Bug Journal — Week 1, Day 1

A bug journal records programming problems and how they were investigated and fixed.

## 1. Bug Investigation Format

### Symptom
What happened? Describe the unexpected behavior.

### Hypothesis
What do you think caused the problem?

### Measurement
What did you check?
- Compiler output
- Program output
- Debugger results
- Test results

### Root Cause
What was the actual reason for the problem?

### Fix
What change solved the problem?

### Verification
How did you confirm the fix worked?

## 2. Useful Debugging Commands

Compile with warnings:

```bash
gcc -std=c11 -Wall -Wextra -Werror -pedantic program.c -o program
```

Run the program:

```bash
./program
```

Run static analysis:

```bash
cppcheck program.c
```

Debug using GDB:

```bash
gdb ./program
```

## 3. Day 1 Practice

Record actual issues encountered while working on:
- C fundamentals.
- Variables and data types.
- Integer promotion.
- Bitwise operations.
- Compiler warnings.
- Assertions and tests.

## 4. Important Rule

Do not invent bugs or claim that an issue occurred if it did not.

Record real problems, observations, corrections and lessons learned.
