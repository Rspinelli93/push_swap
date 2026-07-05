# Push_swap

A sorting algorithm project for 42.

## Description

This project involves sorting data on a stack, with a limited set of instructions, using the lowest possible number of actions. You have two stacks (`a` and `b`) and must calculate and output the most efficient sequence of moves (like `sa`, `pb`, `ra`, `rra`) to sort the integers in stack `a` in ascending order.

The learning objectives of this project are rigor, use of C, and use of basic algorithms — especially their complexity.

Allowed functions: `malloc`, `free`, `exit`, `write`, `read`.

## Norminette

- Each function can't have more than 25 lines of code.
- All variables are declared and aligned at the top of each function.
- Only allowed functions can be used, otherwise it's considered cheating.

## Usage

Compile the project:

```
make
```

Run the program with a list of integers as arguments:

```
./push_swap 4 67 3 87 23
```

The program outputs the list of instructions required to sort the stack.

## Operations List

All numbers start in stack `a`, and stack `b` is empty.

| Code | Operation | Action |
|------|-----------|--------|
| sa | swap a | swaps the 2 top elements of stack a |
| sb | swap b | swaps the 2 top elements of stack b |
| ss | swap a + swap b | both sa and sb |
| pa | push a | moves the top element of stack b to the top of stack a |
| pb | push b | moves the top element of stack a to the top of stack b |
| ra | rotate a | shifts all elements of stack a from bottom to top |
| rb | rotate b | shifts all elements of stack b from bottom to top |
| rr | rotate a + rotate b | both ra and rb |
| rra | reverse rotate a | shifts all elements of stack a from top to bottom |
| rrb | reverse rotate b | shifts all elements of stack b from top to bottom |
| rrr | reverse rotate a + reverse rotate b | both rra and rrb |

## Algorithm

I used the **Turk algorithm**. Short description:

1. Push nodes from stack `a` to stack `b` until only 3 numbers remain in `a`.
2. Sort those 3 numbers in `a`.
3. For each node in `b`, find its **target node** in `a`: the smallest value in `a` that is still bigger than it. If no such value exists, the node is the biggest and its target is the smallest value in `a`.
4. Calculate the **cost** to bring each node (in `a` and `b`) to the top, using its index:
   - if index ≤ size / 2 → cost = index (rotate)
   - else → cost = size - index (reverse rotate)
5. Sum both costs to get the total cost of pushing a node from `b` to `a`. Pick the node with the lowest total cost.
6. Execute the rotate/reverse-rotate + push operations for that node.
7. Repeat from step 3 until `b` is empty.
8. Once `b` is empty, `a` is nearly sorted — rotate the smallest number to the top to finish.

For more details, see this [video](https://www.youtube.com/watch?v=wRvipSG4Mmk).
You can also visualize the algorithm with this [visualizer](https://codepen.io/ahkoh/full/bGWxmVz).
