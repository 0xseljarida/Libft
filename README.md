# Libft

My own C library, built from scratch for working with strings, memory, numbers, and linked lists.

## Usage

```sh
git clone https://github.com/0xseljarida/libft.git && cd libft
make
```

Run `make bonus` after `make` to add linked list functions to `libft.a`.

Save this as `main.c` in the project directory.

```c
#include "libft.h"

int main(void)
{
    ft_putendl_fd("Hello from Libft!", 1);
    return (0);
}
```

```sh
cc -Wall -Wextra -Werror main.c libft.a -o demo
./demo
```
