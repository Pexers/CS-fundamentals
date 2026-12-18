<h1 align='center'>Data Structures</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Data structures store and organize data. [Algorithms](Algorithms.md) read and change them. Each data structure suits some kinds of data and operations better than others.

## Array

<sup>Also called: static array</sup>  
An array organizes items sequentially, one after another in memory. Each position in the array has an index, starting at 0.

|        | Worst-case |
| ------ | :--------: |
| space  |   _O(n)_   |
| lookup |   _O(1)_   |
| append |   _O(1)_   |
| insert |   _O(n)_   |
| delete |   _O(n)_   |

### _Usage_

```java
int[] arr = new int[5];
```

### _Strengths_

- **Fast lookups**. Retrieving an item at a given index takes _O(1)_ time, regardless of the length of the array. The item's memory address is computed directly from the index.
- **Cache-friendly**. Arrays place items right next to each other in memory, making efficient use of caches.
- **Fast appends**. Adding a new item at the end of the array takes _O(1)_ time, if the array has space.

### _Weaknesses_

- **Fixed size**. We need to specify how many items the array will hold when we create it (unless we use a [dynamic array](#array-list)).
- **Costly inserts/deletes**. We have to _shift_ the remaining items to fill in (insert) or close (delete) gaps. Inserting or deleting at index _k_ shifts _n - k_ items, so it takes _O(n)_ time in the worst case (_k_ = 0).

#### _Insert using_ `copyOf`

When the array is full, copy it to a larger one first. This example appends the new item at the end:

```java 
int[] newArray = Arrays.copyOf(arr, arr.length + 1);
newArray[newArray.length - 1] = newItem;
```

#### _Insert manual copy_

```java
public static int[] insert(int[] arr, int pos, int num) {
    int[] result = new int[arr.length + 1];
    for (int i = 0; i < pos; i++)  // Copy left items
        result[i] = arr[i];
    result[pos] = num;  // Insert number
    for (int i = pos + 1; i < result.length; i++)  // Copy rest of the items (right)
        result[i] = arr[i - 1];
    return result;
}
```

### _Operations_ (`java.util.Arrays`)

- `void sort(int[] a)`
- `int binarySearch(int[] a, int key)`
- `int compare(T[] a, T[] b)`
- `T[] copyOf(T[] original, int newLength)`
- `T[] copyOfRange(T[] original, int from, int to)`

## Array List

<sup> Also called: dynamic array, mutable array, resizable array</sup>  
Unlike an array, an array list grows as we add items, so we don't need to set its size ahead of time. Internally, it's backed by a regular array. When that array is full, the array list copies all items to a bigger one (Java's `ArrayList` grows by 50%). Array lists usually don't shrink automatically, to avoid extra copies.

|        | Average | Worst-case |
| ------ | :-----: | :--------: |
| space  | _O(n)_  |   _O(n)_   |
| lookup | _O(1)_  |   _O(1)_   |
| append | _O(1)_  |   _O(n)_   |
| insert | _O(n)_  |   _O(n)_   |
| delete | _O(n)_  |   _O(n)_   |

### _Usage_

```java
ArrayList<String> arr = new ArrayList<>();
```

### _Strengths_

- **Fast lookups**. Just like arrays, retrieving an item at a given index takes _O(1)_ time, regardless of the length of the array.
- **Cache-friendly**. Just like arrays, array lists place items right next to each other in memory, making efficient use of caches.
- **Mutable size**. We can add as many items as we want, and the array list will expand to hold them.

### _Weaknesses_

- **Slow worst-case appends**. Usually, adding a new item at the end of the array list takes _O(1)_ time. But if the array list doesn't have enough room for the new item, it'll need to expand, which takes _O(n)_ time.
- **Costly inserts/deletes**. We have to _shift_ the remaining items to fill in (insert) or close (delete) gaps, which takes _O(n)_ time in a worst-case scenario.

### _Operations_ (`java.util.ArrayList`)

- `T get(int index)`
- `boolean add(T e)`
- `void clear()`
- `Object clone()`
- `boolean contains(Object o)`
- `int indexOf(Object o)`
- `boolean remove(Object o)`
- `T remove(int index)`

## Linked List

A linked list organizes items sequentially, with each item storing a pointer to the next one. An item in a linked list is called a node. The first node is called the head. The last node is called the tail.

<p align="center">
  <img alt="Linked list diagram" src="https://user-images.githubusercontent.com/47757441/209192116-fc771a7a-ba6e-404e-9e3c-02bb805378d3.png" width="400">
</p>

|         | Worst-case |
| ------- | :--------: |
| space   |   _O(n)_   |
| lookup  |   _O(n)_   |
| append  |   _O(1)_   |
| prepend |   _O(1)_   |
| insert  |   _O(n)_   |
| delete  |   _O(n)_   |

### _Usage_

```java
LinkedList<String> list = new LinkedList<>();
```

### _Strengths_

- **Fast operations at the ends**. Adding new items at either end of a linked list takes _O(1)_ time. Removing the head also takes _O(1)_ time (and the tail too, in a doubly linked list like Java's `LinkedList`).
- **Flexible size**. There's no need to set the size ahead of time. We can keep adding items as long as the machine has memory.

### _Weaknesses_

- **Slow lookups**. To access or edit the _k<sup>th</sup>_ item, we have to walk from the head of the list, which takes _O(k)_ time.
- **Slow worst-case inserts/deletes**. To insert or delete at the _k<sup>th</sup>_ position, we also have to walk there first, which takes _O(k)_ time. The insert or delete itself only takes _O(1)_.
- **Not cache-friendly**. Nodes can be anywhere in memory, so walking the list makes poor use of caches.

### _Operations_ (`java.util.LinkedList`)

- `boolean add(T e)`
- `void add(int index, T element)`
- `T get(int index)`
- `void clear()`
- `Object clone()`
- `boolean contains(Object o)`
- `int indexOf(Object o)`
- `T remove()`
- `boolean remove(Object o)`
- `T remove(int index)`

## Queue

A queue stores items in a first-in, first-out (FIFO) order. Common use cases: (i) [_breadth-first search_](Algorithms.md#breadth-first-search-bfs) uses a queue to track the nodes to visit next; (ii) web servers queue requests and handle them in the order they arrive; (iii) processes wait in the CPU scheduler's queue for their turn to run.

<p align="center">
  <img alt="Queue (FIFO) diagram" src="https://user-images.githubusercontent.com/47757441/209433555-c0ac93c8-2213-4794-b2ec-625d5cdcae48.png" width="400">
</p>

|         | Worst-case |
| ------- | :--------: |
| space   |   _O(n)_   |
| peek    |   _O(1)_   |
| enqueue |   _O(1)_   |
| dequeue |   _O(1)_   |

### _Usage_

```java
// LinkedList implements Queue interface
Queue<Integer> queue = new LinkedList<>();
```

### _Strengths_

- **Fast operations**. All queue operations take _O(1)_ time.

### _Weaknesses_

- **Slow lookups**. To access or edit the _k<sup>th</sup>_ item, we have to walk from the head of the queue, which takes _O(k)_ time.

### _Operations_ (`java.util.Queue`)

On failure (full or empty queue), `add`, `remove` and `element` throw an exception, while `offer`, `poll` and `peek` return `false` or `null`.
- `T peek()` / `T element()`
- `boolean offer(T e)` / `boolean add(T e)`
- `T poll()` / `T remove()`

## Stack

A stack stores items in a last-in, first-out (LIFO) order. Common use cases: (i) the _call stack_ tracks function calls in a program – when a function returns, the program pops back to the function that called it; (ii) [_depth-first search_](Algorithms.md#depth-first-search-dfs) uses a stack (sometimes the _call stack_) to track the nodes to visit next.

<p align="center">
  <img alt="Stack (LIFO) diagram" src="https://user-images.githubusercontent.com/47757441/209434267-e1b5f7f8-3e12-4f52-b7f8-636d447831cf.png" width="400">
</p>

|       | Worst-case |
| ----- | :--------: |
| space |   _O(n)_   |
| peek  |   _O(1)_   |
| push  |   _O(1)_   |
| pop   |   _O(1)_   |

### _Usage_

```java
Stack<String> stack = new Stack<>();
// Preferred: Deque has the same push/pop/peek methods
Deque<String> deque = new ArrayDeque<>();
```

`Stack` is a legacy, synchronized class. The Java docs recommend `ArrayDeque` instead.

### _Strengths_

- **Fast operations**. All stack operations take _O(1)_ time.

### _Weaknesses_

- **Slow lookups**. To access or edit the _k<sup>th</sup>_ item, we have to walk from the top of the stack, which takes _O(k)_ time.

### _Operations_ (`java.util.Stack`)

- `T peek()`
- `T push(T item)`
- `T pop()`
- `int search(Object o)`

## Hashing

A hash map stores key-value pairs. A _hash function_ turns each key into an index of an underlying array, where the value is stored. Java provides:

- `HashMap<K,V>`. Stores key-value pairs. Allows one `null` key and any number of `null` values. Methods aren't synchronized, so it isn't thread-safe.
- `Hashtable<K,V>`. Every method is synchronized, so only one thread can use it at a time. This makes it thread-safe. Keys and values can't be `null` (it throws a `NullPointerException`). It's a legacy class; prefer `ConcurrentHashMap` for thread-safe maps.
- `HashSet<E>`. Stores unique values only, not key-value pairs. It's backed by a `HashMap`. Allows one `null` value.

|        | Average | Worst-case |
| ------ | :-----: | :--------: |
| space  | _O(n)_  |   _O(n)_   |
| lookup | _O(1)_  |   _O(n)_   |
| insert | _O(1)_  |   _O(n)_   |
| delete | _O(1)_  |   _O(n)_   |

### _Usage_

```java
HashMap<String, Integer> map = new HashMap<>();
```

### _Strengths_

- **Fast lookups**. Lookups take _O(1)_ time on average.

### _Weaknesses_

- **Unordered**. Keys aren't stored in any order. To find the smallest key, the largest key, or all keys in a range, we have to check every key.
- **Slow worst-case lookups**. When two keys map to the same index (a _hash collision_), they share a bucket. If many keys collide, lookups in that bucket take _O(n)_ time. To keep collisions rare, the hash map grows its underlying array when it gets too full. This means allocating a larger array and _rehashing_ every key into it, which takes _O(n)_ time. Java's `HashMap` turns large buckets into balanced trees, which caps lookups in them at _O(log n)_ when the keys have different hash codes or are `Comparable`.
- **Not cache-friendly**. Many hash map implementations store colliding items in linked lists, which don't put data next to each other in memory.
- **Single-directional lookups**. Looking up the value for a key takes _O(1)_ time, but finding the keys for a given value means looping through every entry, which takes _O(n)_ time.

### _Operations_ (`java.util.HashMap`)

- `V get(Object key)`
- `V put(K key, V value)`
- `void clear()`
- `boolean containsKey(Object key)`
- `boolean containsValue(Object value)`
- `Set<Map.Entry<K,V>> entrySet()`

## Trees

A tree organizes values hierarchically. Each entry in the tree is called a node, and every node links to zero or more child nodes. The top node is the _root_.

_Leaf_ nodes are nodes with no children. Each node has a _depth_: the number of links from the root to the node. A tree's _height_ is the number of links from its root to the furthest leaf (the maximum node depth). The _degree_ of a node is its number of children.

### Definitions

- **Binary Tree**: A tree where every node has at most two children.
- **Binary Search Tree (BST)**: A binary tree where, for every node, all left descendants have lower values and all right descendants have greater values. Searching takes _O(log n)_ time on average. In the worst case, an unbalanced BST behaves like a linked list, and a search may walk from the root to the farthest leaf in _O(n)_ time.
- **Perfect Binary Tree**: A binary tree where every level is full. We can't add nodes without increasing its height.
- **Balanced Binary Tree**: A binary tree whose height is small relative to its number of nodes, usually _O(log n)_. This keeps searches at _O(log n)_ instead of _O(n)_.
- **Red-Black Tree**: A self-balancing BST where each node has an extra bit, interpreted as a color (red or black). The colors are used to keep the tree balanced during inserts and deletes, which keeps searches, inserts, and deletes at _O(log n)_.
- **B-Tree**: A self-balancing search tree where each node can hold many keys and have many children. This keeps the tree shallow, which reduces disk reads. Databases and file systems use B-Trees for indexes.

<p align="center">
  <img alt="Balanced vs unbalanced binary tree" src="https://user-images.githubusercontent.com/47757441/209688234-4accb8dd-95fc-44cc-9f78-2687b7e436ed.png" width="400">
</p>

### _Usage_

```java
TreeSet<String> treeSet = new TreeSet<>();
TreeMap<String,Integer> treeMap = new TreeMap<>();
```

- `TreeSet` implements `SortedSet` (through `NavigableSet`). It doesn't allow duplicates and keeps items sorted in ascending (natural) order.

- `TreeMap` implements `SortedMap` (through `NavigableMap`). Each node stores a key and its value. Keys are unique and sorted in their natural order (or by a given `Comparator`); values can repeat.

Both `TreeSet` and `TreeMap` use a Red-Black Tree internally, so lookups, inserts, and deletes take _O(log n)_ time.

## Graphs

A graph organizes items as a network. Each item is a node (also called a _vertex_), and nodes connect to each other through _edges_. A [tree](#trees) is a special kind of graph: it's connected and has no cycles.

Two nodes connected by an edge are _adjacent_ (or _neighbors_). The _degree_ of a node is its number of edges. A _path_ is a sequence of nodes connected by edges. A _cycle_ is a path that starts and ends at the same node.

### Definitions

- **Directed Graph**: Edges have a direction (A → B doesn't imply B → A). In an **undirected graph**, edges go both ways.
- **Weighted Graph**: Each edge has a value (weight), such as a distance or cost.
- **Cyclic / Acyclic Graph**: A cyclic graph has at least one cycle; an acyclic graph has none. A directed acyclic graph is called a **DAG** (e.g., task dependencies).
- **Connected Graph**: An undirected graph with a path between every pair of nodes.

### _Representations_

- **Adjacency list**: Each node stores a list of its neighbors. Uses little memory for sparse graphs (few edges).
- **Adjacency matrix**: A _V_ × _V_ grid where cell _[i][j]_ marks an edge from node _i_ to node _j_. Checks for an edge in _O(1)_ time, but uses _O(V<sup>2</sup>)_ space even when there are few edges.

|               | Adjacency list |  Adjacency matrix  |
| ------------- | :------------: | :----------------: |
| space         |   _O(V + E)_   | _O(V<sup>2</sup>)_ |
| check edge    |     _O(d)_     |       _O(1)_       |
| get neighbors |     _O(d)_     |       _O(V)_       |

<sup>_V_ is the number of nodes (vertices), _E_ the number of edges, and _d_ the node's degree.</sup>

### _Usage_

Java has no built-in graph class. An adjacency list is usually built with a map:

```java
Map<Integer, List<Integer>> graph = new HashMap<>();
graph.computeIfAbsent(1, k -> new ArrayList<>()).add(2);  // Edge 1 -> 2
```

To explore a graph, see [BFS](Algorithms.md#breadth-first-search-bfs) and [DFS](Algorithms.md#depth-first-search-dfs).
