# Get Next Line

A buffered line-reading function in C developed as part of the 1337 / 42 Network curriculum. The function reads text from a file descriptor and returns one line per call, allowing callers to process files incrementally without loading the entire file into memory.

## API

```c
char *get_next_line(int fd);
```

A returned line must be freed by the caller. Repeated calls continue reading from the descriptor; a null result indicates that no further line can be returned.

## Source files

| File | Purpose |
| --- | --- |
| `get_next_line.c` | Main line-reading implementation |
| `get_next_line_utils.c` | Supporting string and buffer operations |
| `get_next_line.h` | Interface and declarations |
| `get_next_line_bonus.c` and related bonus files | Bonus implementation for working with multiple descriptors |

## Build an example

```bash
git clone https://github.com/abouabba/get_next_line.git
cd get_next_line
```

Create a separate test program that includes `get_next_line.h` and calls the function with an open file descriptor. Compile it with the mandatory sources:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 example.c get_next_line.c get_next_line_utils.c -o example
```

For the bonus version, compile the bonus sources and include the bonus header instead.

## Skills practiced

File descriptors, buffered I/O, persistent state, memory ownership, string manipulation and handling end-of-file conditions.

## Author

[Abdessamad Bouabbadi](https://github.com/abouabba) — 1337 / 42 Network.
