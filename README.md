*This project has been created as part of the 42 curriculum by mojarone*

# ft_printf

## Description

The `ft_printf` project is about recreating the behavior of the standard C `printf()` function.

The goal is to understand how formatted output works in C and how variadic functions handle a variable number of arguments. The project implements a custom `ft_printf()` function that reads a format string, identifies conversion specifiers, retrieves the corresponding arguments, and prints the requested values.

The implementation supports the following conversions:

- `%c` — print a character.
- `%s` — print a string.
- `%p` — print a pointer address.
- `%d` and `%i` — print a signed decimal integer.
- `%u` — print an unsigned decimal integer.
- `%x` — print an unsigned integer in lowercase hexadecimal.
- `%X` — print an unsigned integer in uppercase hexadecimal.
- `%%` — print a percent sign.

The function returns the number of characters printed, or `-1` when an output error is detected. The exact behavior for invalid format strings should follow the rules implemented in the source code.

## Instructions


### Using the ft_printf
To use `ft_printf()` 
**1. Compile the library**

First, compile the ft_printf project:

```bash
make
```
This should generate the static library `libftprintf.a` if the Makefile is configured with that target.

Create a C file (for example, main.c) and include ft_printf.h:

**Example (`main.c`)**

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Hello, %s!\n", "World");
    ft_printf("Age: %d\n", 25);
    ft_printf("Hexadecimal: %x\n", 255);

    return (0);
}
```


### Makefile rules

The usual rules are:

- `make` — compile the library.
- `make clean` — remove object files.
- `make fclean` — remove object files and the compiled library.
- `make re` — clean and rebuild the library.

Use only the rules that are actually present in your Makefile.

## Algorithm and Data Structures

### Algorithm

The main algorithm processes the format string from left to right, one character at a time.

1. Initialize a `va_list` with `va_start` so the function can access the arguments passed after the format string.
2. Read each character of the format string.
3. If the character is not `%`, write it directly to standard output and increment the printed-character count.
4. If the character is `%`, inspect the next character to determine the conversion specifier.
5. Retrieve the next argument with `va_arg`, using the type required by that conversion.
6. Call the appropriate helper function to print the value. For example, `%s` uses string output, `%d` and `%i` use signed integer output, and `%x` and `%X` use hexadecimal output.
7. Add the number of characters successfully written to the total count.
8. Finish accessing the variadic arguments with `va_end`.
9. Return the total number of printed characters. If a write operation fails, propagate the error according to the project's implementation.

sier to read, test, and maintain.This approach is suitable because it processes the format string sequentially and handles each conversion independently. Separating conversions into helper functions keeps the main function ea

### Data Structures

The implementation mainly uses the following C types:

- `va_list`: maintains the state required to access the variable arguments. It is initialized with `va_start`, advanced with `va_arg`, and cleaned up with `va_end`.
- `char *` or `const char *`: points to the format string and allows the function to inspect its characters sequentially. String conversions also read character arrays.
- Integer types such as `int` and `unsigned int`: store values retrieved for numeric conversions and the number of characters printed.
- `unsigned long`: can be used to represent a pointer value when converting it to hexadecimal for `%p`.

- `va_list` provides the mechanism for accessing the arguments.

## Resources

The following resources are useful for understanding the C language features used in this project:

- `printf` — documentation of the standard formatted-output function.
- `stdarg.h` — documentation for `va_list`, `va_start`, `va_arg`, and `va_end`.
- `write` — documentation of the system call used to write output.
- `youtube` -- the best useful resource for understanding t variadic functions .

### AI usage

AI tools were used as learning and support tools during the project:

- To explain variadic functions and the purpose of `va_list`, `va_start`, `va_arg`, and `va_end`.
- To help understand compiler errors, test results, and possible bugs.
- To review parts of the implementation and explain concepts when debugging.
