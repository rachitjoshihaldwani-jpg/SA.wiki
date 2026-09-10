# INTRODUCTION

In Artificial Intelligence, search algorithms help an agent find a path from an initial state to a desired goal. But what happens when the algorithm has no additional information about which direction is more promising?

This is where uninformed search algorithms come in.

Uninformed search, also called blind search, explores a problem space without using heuristic information to estimate which state is closer to the goal. Instead, the algorithm follows a predefined exploration strategy.

**What Are Uninformed Search Algorithms?**

An [Uninformed Search Algorithm](algorithms) only uses the information provided by the problem itself, such as:

Initial state
Available actions
Successor states
Goal state
Path cost

It does not use a heuristic function to guide the search.

Common uninformed search strategies include:

* Breadth-First Search (BFS)
* Depth-First Search (DFS)
* Depth-Limited Search (DLS)
* Uniform-Cost Search (UCS)
* Iterative Deepening Depth-First Search (IDDFS)
* Bidirectional Search

**1. Breadth-First Search (BFS)**

Breadth-First Search explores nodes level by level. It first examines the starting node, then all nodes at the next depth, and continues outward until it finds the goal.

BFS is commonly implemented using a FIFO queue.

A simplified traversal looks like:

        A
      /   \
     B     C
    / \   / \
   D   E F   G

BFS visits:

A → B → C → D → E → F → G

BFS is complete and can find the shallowest solution. When every step has the same cost, it can also produce a shortest path.




* Complete when a solution exists under the standard assumptions
* Finds the shallowest solution
* Useful for shortest paths in unweighted graphs
* Relatively straightforward to implement
* Disadvantages
* Can consume significant memory
* Becomes expensive when the search space is large
* May explore many unnecessary nodes

**2. Depth-First Search (DFS)**

Depth-First Search follows one branch as deeply as possible before backtracking and exploring another branch.

DFS is commonly implemented using a stack or recursion.

For the same tree, a possible DFS traversal is:

A → B → D → E → C → F → G

The exact traversal order depends on how successors are ordered.

**Advantages of DFS**

* Requires less memory than BFS in many tree-search settings
* Can reach a deep solution quickly when the chosen path is promising
* Simple to implement using recursion or a stack

**Disadvantages**

* Does not guarantee the shortest solution
* Can spend a long time exploring an unproductive branch
* Can encounter infinite-depth behavior without suitable safeguards

**3. Depth-Limited Search**

Depth-Limited Search (DLS) is a variation of DFS that places a maximum depth on exploration.

For example, if the depth limit is 3, the algorithm does not explore nodes beyond depth 3.

This helps prevent DFS from continuing indefinitely in very deep or infinite search spaces.

Its time complexity is commonly expressed as:

O(b^l)

where b is the branching factor, and l is the depth limit.

**4. Uniform-Cost Search**

Uniform-Cost Search (UCS) selects the path with the lowest accumulated path cost rather than simply selecting the shallowest node.

This makes UCS particularly useful when different actions have different costs.

For example:

A --2--> B
A --5--> C
B --1--> D
C --1--> D

The path:

A → B → D

has a total cost of 3, while:

A → C → D

has a total cost of 6.

UCS prioritizes the lower-cost path.

Under the standard non-negative-cost assumptions, UCS is complete and optimal.

**5. Iterative Deepening DFS**

Iterative Deepening Depth-First Search (IDDFS) combines important characteristics of BFS and DFS.

It repeatedly performs depth-limited DFS while increasing the depth limit:

Limit 0 → Search
Limit 1 → Search
Limit 2 → Search
Limit 3 → Search
...

The process continues until the goal is found.

IDDFS can provide the shallow-solution behavior of BFS while using memory closer to DFS in many tree-search scenarios.

**6. Bidirectional Search**

Bidirectional Search searches simultaneously from two directions:

Start → → → ← ← ← Goal
             ↑
          Meeting Point

One search begins at the initial state, while another begins at the goal. The algorithm attempts to make the two searches meet.

When applicable, this can substantially reduce the effective search depth compared with searching from only one side.

**Where Are Uninformed Search Algorithms Used?**

These algorithms can be useful in several computational problems, including:

AI problem solving
Graph traversal
Pathfinding
Puzzle solving
Network exploration
Robotics
Planning problems
Web graph traversal

For example, BFS can be useful for shortest-path problems in unweighted graphs, while UCS is better suited to problems where paths have different costs.

**Why Learn Uninformed Search?**

Even though modern AI systems often use heuristics and more sophisticated methods, uninformed search algorithms are fundamental to understanding AI problem-solving and graph search.

They teach important concepts such as:

* State-space exploration
* Search trees
* Branching factor
* Path cost
* Completeness
* Optimality
* Time complexity
* Space complexity

Understanding these concepts also makes it easier to learn informed algorithms such as Greedy Best-First Search and A*.

**Final Thoughts**

Uninformed search algorithms provide fundamental strategies for exploring a problem space without heuristic guidance. BFS prioritizes shallow nodes, DFS explores deeply, DLS limits depth, UCS considers path cost, IDDFS repeatedly increases the depth limit, and Bidirectional Search explores from both ends.

For anyone learning Artificial Intelligence, algorithms, or graph theory, these techniques provide an essential foundation for understanding how intelligent systems search for solutions.
