**In Gearbox** :gear:, we rely on **Radix Tree algorithm** for routing. 

When user starts service, gearbox constructs a tree of prefixes by splitting each registered path by slash "/". 
Each node in tree represents a URL part (Keyword) and contains all information needed for routing (e.g. is this node will be used for match all, available methods and user registered handlers, middlewares, etc.).
/Users/ab/Downloads/Example-of-a-radix-tree-with-the-structure-of-a-simple-web-application.png

**Using maps is not efficient** in general cases to match a keyword while matching route process, that's why we are using Ternary search tree to build our custom map that will be efficient in our case to help us in better lookup as 
- it doesn't have to allocate much memory like maps to avoid collisions
- it avoids cost of complex hashing calculations

### References
- [Ternary Search Tree](https://en.wikipedia.org/wiki/Ternary_search_tree)
- [Radix Tree](https://en.wikipedia.org/wiki/Radix_tree)