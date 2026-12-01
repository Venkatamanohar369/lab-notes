
# Volatile Keyword in C

## 1. What is volatile?

`volatile` is a type qualifier in C.

It tells the compiler that accesses to an object must be treated as observable according to the C volatile access rules.

The value may change for reasons outside the normal flow of the program.

## 2. Simple Example

```c
volatile unsigned int status = 0;

while (status == 0)
{
    /* Wait for status to change */
}
```

The compiler must respect the volatile accesses to status.

## 3. Hardware Register Example

```c
#include <stdint.h>

#define STATUS_REGISTER \
    (*(volatile uint32_t *)0x40000000u)
```

This illustrates how a memory-mapped hardware register might be accessed.

The address is only an example. Real addresses depend on the microcontroller.

## 4. What volatile Does

- Makes accesses to volatile objects observable according to C rules.
- Prevents the compiler from treating a volatile object like an ordinary value that cannot change unexpectedly.
- Is commonly used for memory-mapped hardware registers.

## 5. What volatile Does NOT Do

volatile does not:
- Make operations atomic.
- Provide thread safety.
- Automatically synchronize multiple threads.
- Guarantee correct hardware register addresses.
- Replace proper synchronization mechanisms.

## 6. Embedded Systems Applications

Common uses include:
- Hardware registers.
- Status flags updated by hardware.
- Variables shared with interrupt service routines, where appropriate for the platform and compiler.

## 7. Remember

Use volatile when the program must perform the required volatile accesses.

Do not use it as a general solution for every shared variable.
