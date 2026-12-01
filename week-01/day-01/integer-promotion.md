
# Integer Promotion in C

## 1. What is Integer Promotion?

Integer promotion is a rule in C where smaller integer types are converted to `int` or `unsigned int` before certain operations.

For example, `char` and `uint8_t` values are generally promoted before arithmetic.

## 2. Example: uint8_t Addition

```c
#include <stdint.h>
#include <stdio.h>

int main(void)
{
    uint8_t a = 250;
    uint8_t b = 10;

    uint8_t result = a + b;

    printf("Result: %u\n", (unsigned int)result);

    return 0;
}
```

## 3. Explanation

1. a contains 250.
2. b contains 10.
3. Both values are promoted to int before addition on a typical system.
4. Addition produces 260.
5. The result is converted back to uint8_t.
6. uint8_t stores values from 0 to 255.
7. Therefore, the stored result is 4.

## 4. Signed and Unsigned Comparison

Consider:

```c
-1 < 1u
```

The result is false.

### Why?

- -1 is a signed integer.
- 1u is an unsigned integer.
- The usual arithmetic conversions convert -1 to an unsigned value.
- That value becomes UINT_MAX.
- UINT_MAX is greater than 1.
- Therefore, the comparison is false.

## 5. Important Points

- Understand signed and unsigned integers.
- Small integer types are often promoted before arithmetic.
- Assigning a result to a smaller type can change its value.
- Be careful when mixing signed and unsigned values.

## 6. Embedded Systems Connection

Integer promotion matters when:
- Working with sensor values.
- Handling counters and timers.
- Performing arithmetic on hardware data.
- Manipulating fixed-width integer types.
