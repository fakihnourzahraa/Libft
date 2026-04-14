# Libft

A custom C standard library built from scratch as part of the 42 school curriculum. It reimplements a selection of libc functions along with additional utility functions not found in the standard library.

---

## About

The goal of libft is to build a personal toolkit in C that can be reused across future 42 projects. Every function is written without relying on the standard library (except `malloc`, `free`, and `write`), following strict 42 norm compliance.

The library is compiled into a static archive `libft.a` that can be linked into any project.

---

## Build

```bash
make        # Build libft.a (mandatory functions)
make bonus  # Build libft.a including linked list functions
make clean  # Remove object files
make fclean # Remove object files and libft.a
make re     # Full rebuild
```

---

## Functions

### Character checks

| Function | Description |
|----------|-------------|
| `ft_isalpha` | Returns true if character is alphabetic |
| `ft_isdigit` | Returns true if character is a digit |
| `ft_isalnum` | Returns true if character is alphanumeric |
| `ft_isascii` | Returns true if character is in ASCII range |
| `ft_isprint` | Returns true if character is printable |
| `ft_toupper` | Converts a character to uppercase |
| `ft_tolower` | Converts a character to lowercase |

### Memory

| Function | Description |
|----------|-------------|
| `ft_memset` | Fills memory with a constant byte |
| `ft_bzero` | Zeros out a block of memory |
| `ft_memcpy` | Copies memory from source to destination |
| `ft_memmove` | Copies memory safely handling overlapping regions |
| `ft_memchr` | Searches for a byte in a memory block |
| `ft_memcmp` | Compares two memory blocks |
| `ft_calloc` | Allocates zero-initialized memory |

### Strings

| Function | Description |
|----------|-------------|
| `ft_strlen` | Returns the length of a string |
| `ft_strlcpy` | Copies a string with size bound, returns src length |
| `ft_strlcat` | Appends a string with size bound, returns total length |
| `ft_strchr` | Finds the first occurrence of a character in a string |
| `ft_strrchr` | Finds the last occurrence of a character in a string |
| `ft_strncmp` | Compares two strings up to n characters |
| `ft_strnstr` | Finds a substring within a bounded string |
| `ft_strstr` | Finds a substring in a string |
| `ft_strdup` | Duplicates a string with a fresh allocation |
| `ft_substr` | Extracts a substring from a string |
| `ft_strjoin` | Concatenates two strings into a new allocation |
| `ft_strtrim` | Trims characters from both ends of a string |
| `ft_split` | Splits a string by a delimiter into an array |
| `ft_strmapi` | Applies a function to each character, returns new string |
| `ft_striteri` | Applies a function to each character in place |

### Conversion

| Function | Description |
|----------|-------------|
| `ft_atoi` | Converts a string to an integer |
| `ft_itoa` | Converts an integer to a string |

### Output

| Function | Description |
|----------|-------------|
| `ft_putchar_fd` | Writes a character to a file descriptor |
| `ft_putstr_fd` | Writes a string to a file descriptor |
| `ft_putendl_fd` | Writes a string followed by newline to a file descriptor |
| `ft_putnbr_fd` | Writes an integer to a file descriptor |

### Linked lists (bonus)

| Function | Description |
|----------|-------------|
| `ft_lstnew` | Creates a new list node |
| `ft_lstadd_front` | Adds a node at the front of a list |
| `ft_lstadd_back` | Adds a node at the back of a list |
| `ft_lstsize` | Returns the number of nodes in a list |
| `ft_lstlast` | Returns the last node of a list |
| `ft_lstdelone` | Deletes a single node using a given function |
| `ft_lstclear` | Deletes and frees an entire list |
| `ft_lstiter` | Applies a function to each node's content |
| `ft_lstmap` | Creates a new list by applying a function to each node |

---

## Usage

Link `libft.a` and include `libft.h` in your project:

```bash
cc -Wall -Wextra -Werror main.c -L. -lft -o my_program
```

```c
#include "libft.h"

int main(void)
{
    char *s = ft_strdup("hello");
    ft_putendl_fd(s, 1);
    free(s);
    return (0);
}
```

---

*Made with lots of coffee and debugging at 42 Beirut*
