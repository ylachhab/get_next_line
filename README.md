# Get Next Line

A C line reader that returns the next line from an open file descriptor.
It keeps unread bytes across calls so a small read buffer can serve lines
of different lengths.

For a caller that includes [`get_next_line.h`](get_next_line.h):

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 -I. example.c \
  get_next_line.c get_next_line_utils.c -o example
```

Call `get_next_line(fd)` repeatedly and free each returned line. The
function returns `NULL` when no line is available or an error occurs.
The [bonus implementation](get_next_line_bonus.c) tracks state per file
descriptor.
