# Useful functions

* ```void irg_walk_blkwise_dom_top_down```

* /include/libfirm/irgmod.h:23: ```FIRM_API void exchange(ir_node *old, ir_node *nw);```

* * Exchanges two nodes by conserving edges leaving old (i.e.,
  pointers pointing to old).
  The nodes op will be changed to op_Deleted and you must not do anything with
  the node anymore except testing its op.
 
* Decide whether to use ```get_irn_link/set_irn_link``` or custom map implementation

# Things to optimize

## on FIRM graph
* care for: https://docs.google.com/spreadsheets/d/1mJmqPHsHgl0Up5pk6viozo1RmfIqJtXCJR6krrYpP2g/edit?usp=sharing
* Div: 0/x -> 0 (or undef if x == 0), x/x -> 1 (or undef if x == 0), x/1 -> x, x/-1 -> -x, x/0 -> undef
* Mod: 0%x -> 0 (or undef if x == 0), x%x -> 0 (or undef if x == 0), x%1 -> 0, x%-1 -> 0, x%0 -> undef
 * NOTE: No need to special case division by zero: From spec: "Das Verhalten in Situationen wie [...] Division durch 0 ist nicht spezifiziert."
* Common sub-expression elimination: For any pair of nodes, if both have the op and the same predecessors in the same order (except Add, Mul) (excluding memory chain if Div, Mod), replace the later one (higher node number?) by the earlier one
* Load/Store optimization:
 * Load after Store: may use value that has been stored
 * Load after Load: may use value produced on first Load
 * Store after Store: first Store is obsolete

 Do not optimize across function calls (excluding calloc and println), except for static things (function addresses, System, Out)
* Inlining
 * a function called only once (excluding tail recursion) may be inlined
* TODO: Resolving tail recursion on FIRM graph feasible?

## During Code generation

* Tail recursion: Calls to the current function immediately preceding a return (Proj nodes in between are fine) may be replaced by a jump (skipping stack setup)
 * more fancy: to this for any function call before a return, only adjusting the stack as necessary.
* Inlining:
 * a function may be inlined if we have enough registers to do so (doing this on FIRM level might allow further optimizations, possibly saving registers...)

## Somewhere
* Dead Code:
 * no need to emit functions that are never called