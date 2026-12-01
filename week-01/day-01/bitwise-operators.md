
# Bitwise Operators in C

## 1. What are Bitwise Operators?

Bitwise operators perform operations directly on individual bits of integer values.

They are especially important in embedded systems.

## 2. Types of Bitwise Operators

| Operator | Name | Purpose |
|---|---|---|
| & | AND | Sets a bit if both bits are 1 |
| \| | OR | Sets a bit if either bit is 1 |
| ^ | XOR | Sets a bit if the bits differ |
| ~ | NOT | Inverts all bits |
| << | Left shift | Shifts bits to the left |
| >> | Right shift | Shifts bits to the right |

## 3. Basic Examples

### AND (&)

```c
unsigned int result = 5 & 3;
```

Binary:

```text
5 = 0101
3 = 0011
    ----
    0001 = 1
```

### OR (|)

```c
unsigned int result = 5 | 3;
```

Result: 7

### XOR (^)

```c
unsigned int result = 5 ^ 3;
```

Result: 6

### NOT (~)

```c
unsigned int result = ~5u;
```

NOT inverts all bits of the unsigned value.

### Left Shift (<<)

```c
unsigned int result = 1u << 2;
```

Result: 4

### Right Shift (>>)

```c
unsigned int result = 8u >> 2;
```

Result: 2

## 4. Common Bit Manipulation Operations

Assume `value` is a uint32_t and `n` is a valid bit position from 0 to 31.

### Set a bit

```c
value = value | (UINT32_C(1) << n);
```

Makes bit n equal to 1.

### Clear a bit

```c
value = value & ~(UINT32_C(1) << n);
```

Makes bit n equal to 0.

### Toggle a bit

```c
value = value ^ (UINT32_C(1) << n);
```

Changes bit n from 0 to 1 or from 1 to 0.

### Read a bit

```c
bool bit = (value & (UINT32_C(1) << n)) != 0;
```

Checks whether bit n is set.

## 5. Shift Safety

For a 32-bit unsigned value:

```c
UINT32_C(1) << 31
```

is valid.

Avoid:

```c
1 << 31
```

On systems with a 32-bit signed int, this can cause undefined behavior.

Always ensure the shift count is non-negative and smaller than the width of the promoted left operand.

## 6. Embedded Systems Applications

- Setting GPIO pins.
- Configuring hardware registers.
- Enabling and disabling peripheral features.
- Checking status flags.
- Controlling individual register bits.
