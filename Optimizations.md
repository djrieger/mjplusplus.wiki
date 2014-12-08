# Useful functions

* ```void irg_walk_blkwise_dom_top_down```

* /include/libfirm/irgmod.h:23: ```FIRM_API void exchange(ir_node *old, ir_node *nw);```

* * Exchanges two nodes by conserving edges leaving old (i.e.,
  pointers pointing to old).
  The nodes op will be changed to op_Deleted and you must not do anything with
  the node anymore except testing its op.
 
* Decide whether to use ```get_irn_link/set_irn_link``` or custom map implementation