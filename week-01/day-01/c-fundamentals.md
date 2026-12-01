
# C Programming Fundamentals

## 1. What is C?

C is a general-purpose programming language widely used in embedded systems. It provides efficient execution and allows low-level memory access.

## 2. Compiler

A compiler converts source code into machine code.

GCC (GNU Compiler Collection) is a commonly used C compiler.

Example:

```bash
gcc program.c -o program
```

## 3. First C Program

```c
#include <stdio.h>

int main(void)
{
    printf("Hello, World!\n");
    return 0;
}
```

### Explanation

- `#include <stdio.h>`: Includes standard input/output functions.
- `int`: Specifies the return type.
- `main()`: Starting point of program execution.
- `void`: Indicates no parameters.
- `printf()`: Displays output.
- `\n`: Moves output to a new line.
- `return 0`: Indicates successful execution.
- `;`: Terminates a statement.

## 4. Variables and Data Types

A variable is a named memory location used to store a value.

| Data type | Purpose |
|---|---|
| int | Integer values |
| char | Character values |
| float | Single-precision floating-point |
| double | Double-precision floating-point |
| uint8_t | Unsigned 8-bit integer |
| uint32_t | Unsigned 32-bit integer |

Fixed-width integer types are available through `<stdint.h>`.

## 5. Operators

Arithmetic: `+`, `-`, `*`, `/`, `%`

Relational: `==`, `!=`, `>`, `<`, `>=`, `<=`

Logical: `&&`, `||`, `!`

Bitwise: `&`, `|`, `^`, `~`, `<<`, `>>`

## 6. Integer Division

When both operands are integers, division discards the fractional part.

Example: `15 / 4 = 3`

## 7. Strict GCC Compilation

```bash
gcc -std=c11 -Wall -Wextra -Werror -pedantic program.c -o program
```

## 8. Embedded Systems Applications

- Microcontroller programming
- Firmware development
- Hardware register access
- Device drivers
- Memory management
- Real-time systems
