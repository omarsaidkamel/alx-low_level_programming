# ALX Low-level Programming · C

C programming exercises progressing from compilation and control flow to pointers, memory management, data structures and search algorithms.

## Repository map

| Topic | Folder |
| --- | --- |
| Compilation and basic output | [Hello world](0x00-hello_world) |
| Functions and loops | [Functions](0x02-functions_nested_loops) |
| Pointers and strings | [Pointers](0x05-pointers_arrays_strings) |
| Recursion | [Recursion](0x08-recursion) |
| Dynamic allocation | [Memory](0x0B-malloc_free) |
| Linked lists | [Singly linked lists](0x12-singly_linked_lists) |
| Hash tables | [Hash tables](0x1A-hash_tables) |
| Searching | [Search algorithms](0x1E-search_algorithms) |

## Compile a standalone example

Requires Git and a C compiler such as GCC on Linux/WSL.

```bash
git clone https://github.com/omarsaidkamel/alx-low_level_programming.git
cd alx-low_level_programming
gcc -Wall -Wextra -std=c99 0x00-hello_world/4-puts.c -o /tmp/alx-puts
/tmp/alx-puts
```

Many later tasks define functions rather than `main()`. Compile only the files required by a task and provide its matching driver; compiling every exercise together will combine unrelated entry points.

---

<details>
<summary>Original project notes and attribution (historical)</summary>

README.md

</details>
