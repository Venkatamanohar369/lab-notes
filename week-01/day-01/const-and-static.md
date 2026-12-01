
# const and static in C

## 1. const Keyword

`const` is a type qualifier used to prevent modification of an object through a particular access path.

### Pointer to constant data

```c
const int *ptr;
```

- Data cannot be modified through ptr.
- Pointer can point to another address.

### Constant pointer

```c
int value = 10;
int *const ptr = &value;
```

- Pointer cannot point to another address.
- Data can be modified through ptr.

### Constant pointer to constant data

```c
int value = 10;
const int *const ptr = &value;
```

- Pointer cannot point elsewhere.
- Data cannot be modified through ptr.

## 2. static Keyword

The meaning of static depends on where it is used.

### Static local variable

```c
void counter(void)
{
    static int count = 0;
    count++;
}
```

A static local variable:
- Retains its value between function calls.
- Has static storage duration.
- Has block scope in this example.

### Static global variable

```c
static int device_count = 0;
```

At file scope, static gives the variable internal linkage.

It can be accessed by name only within that source file.

### Static function

```c
static void initialize_device(void)
{
    /* Initialization code */
}
```

A static function at file scope has internal linkage.

It can be called by name only within that source file.

## 3. Important Terms

### Scope
The region of the program where an identifier can be used.

### Lifetime
The period during program execution when an object exists.

### Linkage
Determines whether declarations in different scopes or source files can refer to the same entity.

## 4. Embedded Systems Applications

- const can help protect configuration tables and lookup data from modification.
- static can retain state between function calls.
- File-scope static can keep internal functions and variables private to a source file.
