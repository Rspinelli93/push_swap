# Push Swap

An integer-sorting program that emits operations for two stacks. The implementation uses target selection and rotation costs to choose moves, with dedicated handling for small stacks.

**42 Common Core · Rank 02** · [Curriculum hub](https://github.com/Rspinelli93/42-Common-Core) · [All projects](https://github.com/Rspinelli93/Rspinelli93/blob/main/PROJECTS.md)

## Build and run

Requirements: C compiler and Make. Python 3 is useful for the supplied helper scripts.

```bash
git clone https://github.com/Rspinelli93/push_swap.git
cd push_swap
make
./push_swap 4 67 3 87 23
```

The executable prints stack operations, one per line. It does not print the sorted numbers.

## Using the project

The algorithm assigns targets and calculates rotation costs before selecting a move. The main areas are `operations/`, `srcs/cost_calc.c`, `srcs/set_targets.c`, and the stack-sorting routines.

| Operations | Meaning |
| --- | --- |
| `sa`, `sb`, `ss` | Swap the top two elements |
| `pa`, `pb` | Push the top element to the other stack |
| `ra`, `rb`, `rr` | Move the top element to the bottom |
| `rra`, `rrb`, `rrr` | Move the bottom element to the top |

Combined operations act on both stacks. A useful smoke check is an already sorted input (`./push_swap 1 2 3`), which should require no moves. Python helpers are in `python_test/`.

## Build cleanup

Use `make clean` to remove object files, `make fclean` to remove build products, and `make re` to rebuild.
