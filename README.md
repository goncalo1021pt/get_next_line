# get_next_line

> Reading a line from a file descriptor, one call at a time.

**Final grade: 125%**

A function that returns the next newline-terminated line from a file
descriptor, however large the file and whatever the read buffer size. State is
carried between calls in a static buffer, so repeated calls walk the file line
by line without re-reading it.

The bonus version tracks multiple file descriptors simultaneously with a single
static variable.

## Build

There is no Makefile — compile the sources directly and set the buffer size at
compile time:

```sh
cc -D BUFFER_SIZE=42 get_next_line.c get_next_line_utils.c main.c
```

The implementation is correct for any `BUFFER_SIZE` greater than zero.

## Usage

```c
#include "get_next_line.h"

char *line;
while ((line = get_next_line(fd)) != NULL)
{
    // ... use line ...
    free(line);
}
```

Returns `NULL` on EOF or error. The caller owns the returned string.

## Bonus

`get_next_line_bonus.c` handles several file descriptors at once — interleaved
calls on different fds each keep their own position.
