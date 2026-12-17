*This project has been created as part of the 42 curriculum by oerrachi.*

# Get Next Line

## Description

`get_next_line()` returns one line from a file descriptor each time it is called.
Call it in a loop and you read the whole file, line by line, until it returns `NULL`.

```c
char *get_next_line(int fd);
```

- The line includes the final `\n`, except for a last line that has none.
- It returns `NULL` when there is nothing left to read or on error.
- It works on regular files and on standard input.
- Allowed: `read`, `malloc`, `free`. Forbidden: `libft`, `lseek()`, global variables.

The main concept is the **static variable**: it keeps its value between calls,
is initialized only once, and lives until the program ends. Declared inside a
function, it is only visible there, so you keep a state without a global variable.

A **file descriptor** is a number the kernel gives to an open file.
`0` is `STDIN`, `1` is `STDOUT`, `2` is `STDERR`, and files opened with `open()`
usually get `3`, `4`, and so on. The limit comes from `OPEN_MAX` (`ulimit -n`).

`BUFFER_SIZE` is the number of bytes asked from `read()` each time.
It is set at compile time and the function must work with any value.

## Instructions

```
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

Without `-D BUFFER_SIZE`, the default value (10) from the header is used.
Bonus: use the `_bonus` files instead of the three mandatory ones.

## Algorithm

I keep a **static linked list** (`t_list`). Each node holds one string
returned by one `read()` call. The list is the text read but not yet returned.

1. `get_next_line()` rejects a bad `fd`, a `BUFFER_SIZE <= 0`, or a failing `read()`.
2. `create_list()` reads `BUFFER_SIZE` bytes at a time and appends each buffer
   as a node. It stops as soon as a `\n` is in the list, or at end of file.
3. `get_line()` measures the length up to the first `\n` (`len_to_newline`),
   allocates it, and copies the line out of the nodes (`copy_str`).
4. `polish_list()` copies what comes after the `\n` into one new node, frees
   the old list, and keeps the new node as the list for the next call.
5. The line is returned. If the list is empty, the next call returns `NULL`.

Why a linked list: a line can be longer than `BUFFER_SIZE`, so appending nodes
avoids re-copying the string after every `read()`. The loop stops at the first
`\n`, so the file is never read all at once.

### Bonus
Same code, but the static variable is an array: `static t_list *list[4096]`.
Each file descriptor has its own list, so you can alternate between fd 3, 4
and 5 without losing the state of any of them.

## Resources

- [Codecademy: C static variables](https://www.codecademy.com/resources/docs/c/static-variables): a static variable keeps its value between calls. [roadmap.sh: C](https://roadmap.sh/c): which C topics to study and in what order.
- [Wikipedia: File descriptor](https://en.wikipedia.org/wiki/File_descriptor): an fd is a number for an open file. [YouTube: file descriptors](https://www.youtube.com/watch?v=rW_NV6rf0rM): how `read()` and the fd table work.
- [Stack Overflow: file descriptors in simple terms](https://stackoverflow.com/questions/5256599/what-are-fil-descriptors-explained-in-simple-terms): fd 0, 1 and 2 and how new fds are numbered.
- [Wikipedia: Kernel](https://en.wikipedia.org/wiki/Kernel_(operating_system)): the kernel manages files and gives fds to processes.
- APUE book, chapter 3: file I/O and the `OPEN_MAX` limit.

**AI usage:** AI helped me write and format this README. The code was written by me.
