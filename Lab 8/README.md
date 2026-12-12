Part 1 — Graph Representation
Section 1.1 — Edge list
Edge	Connected nodes
a	U — V

b	V — Z

c	V — V (self-loop)

d	Z — W

e	Z — X

f	W — X

g	U — W

h	W — Y

j	U — Y

Section 1.2 — Adjacency list and degree
For the undirected graph, each ordinary edge appears in both endpoint lists. The self-loop contributes two incidences to V's degree.
Node	Neighbors	Degree
U	V, W, Y	3

V	U, V, V, Z	4

W	U, X, Y, Z	4

X	W, Z	2

Y	U, W	2

Z	V, W, X	3

Java implementation:

public static Map<String, List<String>> buildGraph() {
    Map<String, List<String>> graph = new HashMap<>();

    for (String node : new String[]{"U", "V", "W", "X", "Y", "Z"}) {
        graph.put(node, new ArrayList<>());
    }

    graph.get("U").add("V");
    graph.get("V").add("U");

    graph.get("V").add("Z");
    graph.get("Z").add("V");

    graph.get("V").add("V");
    graph.get("V").add("V");

    graph.get("Z").add("W");
    graph.get("W").add("Z");

    graph.get("Z").add("X");
    graph.get("X").add("Z");

    graph.get("W").add("X");
    graph.get("X").add("W");

    graph.get("U").add("W");
    graph.get("W").add("U");

    graph.get("W").add("Y");
    graph.get("Y").add("W");

    graph.get("U").add("Y");
    graph.get("Y").add("U");

    return graph;
}

Reflection 1.2: The adjacency list requires O(V+E) space. Each ordinary undirected edge appears twice because both endpoints must store the other as a neighbor. A self-loop appears twice in V's list under the incidence convention used here.

Section 1.3 — Adjacency matrix
Node indexes: U=0, V=1, W=2, X=3, Y=4, Z=5.
	U	V	W	X	Y	Z
U	0	1	1	0	1	0
V	1	1*	0	0	0	1
W	1	0	0	1	1	1
X	0	0	1	0	0	1
Y	1	0	1	0	0	0
Z	0	1	1	1	0	0
The 1 at V,V represents the self-loop in the diagram. If your instructor requires diagonal entries to be zero, remove this entry and omit edge c.
Java implementation:
public static int[][] buildMatrix() {
    int[][] matrix = new int[6][6];

    int[][] edges = {
        {0, 1}, {1, 5}, {1, 1}, {5, 2},
        {5, 3}, {2, 3}, {0, 2}, {2, 4}, {0, 4}
    };

    for (int[] edge : edges) {
        int u = edge[0];
        int v = edge[1];

        matrix[u][v] = 1;
        matrix[v][u] = 1;
    }

    return matrix;
}

Reflection 1.3:
•	Total cells: 66=36.
•	Non-zero cells: 17, including the self-loop.
•	An adjacency list is generally preferable for sparse graphs because it uses less space when there are relatively few edges.

Section 1.4 — List versus matrix
Operation	Adjacency list	Adjacency matrix
Space	O(V+E)	O(V2)
Check if edge exists	O((u))	O(1)
List all neighbors	O((u))	O(V)
Full traversal	O(V+E)	O(V2)
Reflection 1.4: Checking one edge costs O((u)) on an adjacency list and O(1) on a matrix. Listing neighbors costs O((u)) on a list and O(V) on a matrix. An adjacency list is preferable for a sparse graph because it stores only existing edges rather than reserving space for every possible edge.

Section 1.5 — Integer-node adjacency list
Given:
int[][] edges = {
    {0, 1}, {0, 2}, {1, 3}, {2, 3}, {4, 5}
};
int n = 6;
Adjacency list:
Node	Neighbors	Degree
0	1, 2	2
1	0, 3	2
2	0, 3	2
3	1, 2	2
4	5	1
5	4	1
Java implementation:
public static Map<Integer, List<Integer>> buildGraph(int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();

    for (int i = 0; i < 6; i++) {
        graph.put(i, new ArrayList<>());
    }

    for (int[] edge : edges) {
        int u = edge[0];
        int v = edge[1];

        graph.get(u).add(v);
        graph.get(v).add(u);
    }

    return graph;
}
Knowledge check:
1.	putIfAbsent prevents replacing an existing neighbor list with a new empty list.
2.	Calling graph.get(node).add(x) when the node is absent throws a NullPointerException.
3.	getOrDefault returns a temporary default list when the key is absent; it does not insert that list into the map.
Part 2 — BFS Traversal
Section 2.2 — Prediction exercise
Graph:
1 — 2 — 3
    |
    4
1.	
BFS starting at node 1: 1, 2, 3, 4
2.	Degrees:
o	Node 1: 1
o	Node 2: 3
o	Node 3: 1
o	Node 4: 1
3.	Node 2 has the highest degree.
4.	BFS starting at node 3: 3, 2, 1, 4. The order is different because BFS begins at a different starting vertex.

Section 2.3 — BFS trace exercise
BFS from node 1:
Step	Dequeue	Neighbors enqueued	Queue after step
Init	            —	              —	           [1]
1	            1	             2	          [2]
2                 	            2	            3, 4	        [3, 4]
3	           3	           None	          [4]
4	           4	          None	           []
Traversal order: 1, 2, 3, 4
BFS from node 0 using the Section 1.5 graph:
Step	Dequeue	Neighbors enqueued	Queue after step
Init	—	—	[0]
1	0	1, 2	[1, 2]
2	1	3	[2, 3]
3	2	None	[3]
4	3	None	[]
Traversal order: 0, 1, 2, 3
Nodes 4 and 5 are never visited because they belong to a disconnected component that has no path to node 0.

Section 2.4 — BFS Java implementation
public static void bfs(
    Map<Integer, List<Integer>> graph, int start) {

    if (!graph.containsKey(start)) return;

    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();

    visited.add(start);
    queue.add(start);

    while (!queue.isEmpty()) {
        int current = queue.poll();
        System.out.print(current + " ");

        for (int neighbor :
             graph.getOrDefault(current, new ArrayList<>())) {

            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.add(neighbor);
            }
        }
    }
}

Section 2.5 — Debugging exercise
Bug 1: Without a visited set, nodes are repeatedly added to the queue. A graph containing a cycle can cause an infinite loop.
Bug 2: graph.get(current) throws a NullPointerException when current is not a key in the map.
Corrected version:
public static void bfs(
    Map<Integer, List<Integer>> graph, int start) {

    if (!graph.containsKey(start)) return;

    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();

    visited.add(start);
    queue.add(start);

    while (!queue.isEmpty()) {
        int current = queue.poll();

        for (int neighbor :
             graph.getOrDefault(current, new ArrayList<>())) {

            if (visited.add(neighbor)) {
                queue.add(neighbor);
            }
        }
    }
}

Section 2.6 — BFS on an adjacency matrix
Representation	How BFS finds neighbors	Total BFS time
Adjacency list	Iterates through graph.get(current)	O(V+E)
Adjacency matrix	Checks every entry in matrix[current] for a 1	O(V2)
For a matrix, the loop becomes:
for (int neighbor = 0; neighbor < matrix.length; neighbor++) {
    if (matrix[current][neighbor] == 1) {
        // Process neighbor
    }
}

Section 2.7 — Complexity and reflection
Metric	Value	Explanation
Time	O(V+E)	Each vertex is visited once and each edge is examined.
Space	O(V)	The queue and visited set store at most the vertices.
Reflection 2.7: BFS marks nodes as visited when they are enqueued to prevent the same node from entering the queue multiple times. If nodes are marked only when dequeued, duplicate entries can be added, causing unnecessary processing and increasing memory usage.
Coding Quiz — Page 9–10
Question 1 — Adjacency matrix
Java code:
public static int[][] buildMatrix(int[][] edges, int n) {
    int[][] matrix = new int[n][n];

    for (int[] edge : edges) {
        int u = edge[0];
        int v = edge[1];

        matrix[u][v] = 1;
        matrix[v][u] = 1;
    }

    return matrix;
}

public static int degree(int[][] matrix, int node) {
    int count = 0;

    for (int j = 0; j < matrix.length; j++) {
        count += matrix[node][j];
    }

    return count;
}
Running time of degree: O(V), because it checks every entry in the selected row.
Question 2 — Adjacency list
Java code:
public static Map<Integer, List<Integer>> matrixToList(
    int[][] matrix) {

    Map<Integer, List<Integer>> graph = new HashMap<>();

    for (int i = 0; i < matrix.length; i++) {
        graph.put(i, new ArrayList<>());

        for (int j = 0; j < matrix.length; j++) {
            if (matrix[i][j] == 1) {
                graph.get(i).add(j);
            }
        }
    }

    return graph;
}
Running time: O(V2), because every cell in the adjacency matrix must be checked, even if the graph contains very few edges.

