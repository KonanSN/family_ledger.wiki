# TODO Plan:
 
* _Use one connection to db for session vs. distinct connection on each operation_ (**done**)
* Add reject list (date, item, price)


# Family (Business) Requirements.

## My (business) need. 
I want to know if I earn enough for our family. 
I want to know if we could afford credit for new flat, car, etc.
I want to plan annual income-expense balance.
I want to know how much money i can risk.

earn enough - support family requests, balance between accepted and rejected (too expensive)
  
## Functional req.

|id|description| |
|---+---+---|
|category.display|'List categories' shall display categories as hierarchy tree.| |

Category hierarchy tree:
     id, Parent
          -> id, child_1
          -> id, child_2
                     -> id, child2_child1
                     -> id, child2_child2
 
