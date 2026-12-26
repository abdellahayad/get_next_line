# get_next_line

A C function that returns the next line from a file descriptor, one call at a time. Built as part of the 42 curriculum at 1337 to practise static variables, buffered reads and memory management.

```c
char *get_next_line(int fd);
```

It returns the line, including its `\n` when there is one, or `NULL` at the end of the file or on error. The caller frees the returned string.

## Files

- `get_next_line.c`, `get_next_line_utils.c`: mandatory version
- `*_bonus.c`, `*_bonus.h`: bonus version

## Usage

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd = open("file.txt", O_RDONLY);
    char    *line;

    while ((line = get_next_line(fd)))
    {
        printf("%s", line);
        free(line);
    }
    return (0);
}
```

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o demo
```

`BUFFER_SIZE` sets how many bytes are read at a time.
