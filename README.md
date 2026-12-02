# get_next_line

A C function that reads a file descriptor one line at a time. Built for the 42 curriculum.

```c
char *get_next_line(int fd);
```

- Returns the next line including the trailing `\n`, or `NULL` at end of file or on error
- Works with files, standard input and any readable file descriptor
- Buffer size is set at compile time with `-D BUFFER_SIZE=n`
- Bonus: handles several file descriptors at the same time

## Usage

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
```

## What I learned

Static variables, buffered reads with `read()`, dynamic memory management and avoiding leaks.
