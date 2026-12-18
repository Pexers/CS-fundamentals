<h1 align='center'>Algorithms</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

An algorithm is a set of well-defined steps that solves a problem. Algorithms are used throughout mathematics and computer science, for example to process data and to drive automated systems.

## Big-O Notation

Big-O notation describes how an algorithm's cost grows as the input size grows. We use it to compare algorithms by how they perform on large inputs.

We can express the _best_, _average_, and _worst-case_ complexity of an algorithm. Most discussions of Big-O focus on the upper bound, that is, the worst case.

### Time complexity

The exact runtime of an algorithm depends on the processor, what else the computer is running, etc. So instead of measuring runtime directly, we use Big-O notation to describe _how quickly the runtime grows_.

| Notation<br><sup>:arrow_down:+Time</sup> |     Meaning      | Description                                                                                                                                                                                                                                                                                                                                                                        |
| :-------------------------------------------: | :--------------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                    _O(1)_                     |  Constant Time   | The runtime is constant, regardless of the size of the input.<br/><sub>E.g. indexing an array, fetching from hash map given a key, returning a value from a function, etc.</sub>                                                                                                                                                                                                   |
|           _O(log&nbsp;n)_&nbsp;[^1]           | Logarithmic Time | The runtime grows with the logarithm of the input size: it increases by roughly a constant amount each time the input doubles.<br/><sub>E.g. binary search, finding the largest/smallest number in a balanced binary search tree, etc.</sub>                               |
|                    _O(n)_                     |   Linear Time    | The runtime grows linearly with the number of input elements _n_. If _n_ doubles, the time roughly doubles too. "Roughly" because the time may also include lower-order terms that the notation omits.<br/><sub>E.g. forEach / map / reduce over a whole collection, comparing two strings, checking for a palindrome, etc.</sub> |
|            _O(n&nbsp;log&nbsp;n)_             | Log-linear Time  | A combination of linear and logarithmic complexity, also called _linearithmic_. Efficient comparison sorts that use a _divide-and-conquer_ strategy fall here.<br/><sub>E.g. merge sort, heap sort, etc.</sub>                                                                                                                                                                                                  |
|              _O(n<sup>2</sup>)_               |  Quadratic Time  | The runtime grows with the square of the number of input elements.<br/><sub>E.g. selection sort, bubble sort, insertion sort, two nested loops over {1.._n_}, etc.</sub>                                                                                                                                                                                                                      |
|                    _O(n!)_                    |  Factorial Time  | Each time _n_ increases by 1, the runtime is multiplied by roughly _n_.<br/><sub>E.g. solving the traveling salesman problem via brute force, generating all permutations of a set, etc.</sub>                                                                                                                                                        |

<p align="center">
  <img alt="Big-O complexity chart" src="https://user-images.githubusercontent.com/47757441/209826182-d619af3d-45ec-477b-87a5-a4e157d215e6.png" width="500">
</p>

#### _Calculation_

- **Dropping constants**. The below code snippet takes _O(1 + n/2 + 100)_ time to complete, but we simplify it to _O(n)_.
```java
public static void printStuff(int[] items) {
	System.out.println(items[0]);  // O(1)

	int middleIdx = items.length / 2;  // O(1)
	int idx = 0;  // O(1)

	while (idx < middleIdx) {  // O(n/2)
		System.out.println(items[idx]);  // O(1)
		idx++;  // O(1)
	}

	for (int i = 0; i < 100; i++) {  // O(100)
		System.out.println("Hello world!");  // O(1)
	}
}
```
- **Dropping less significant terms**. The below code snippet takes _O(n + n<sup>2</sup>)_ time to complete, but we simplify it to _O(n<sup>2</sup>)_.
```java
public static void printAllNumbersThenAllPairSums(int[] numbers) {
	for (int i : numbers) {  // O(n)
		System.out.println(i);  // O(1)
	}

	for (int first : numbers) {  // O(n^2)
		for (int second : numbers) {  // O(n)
			System.out.println(first + second);  // O(1)
		}
	}
}
```
- **Distinguishing unknown input sizes**. The below code snippet takes _O(n + m)_ time to complete, where _n_ represents the size of `arr1` and _m_ the size of `arr2`.
```java
public static void printTwoArrays(int[] arr1, int[] arr2) {
	for (int i : arr1) {  // O(n)
		System.out.println(i);  // O(1)
	}

	for (int i : arr2) {  // O(m)
		System.out.println(i);  // O(1)
	}
}
```

### Space complexity

Sometimes we want code to use less memory, not just less time. Space complexity works like time complexity: we look at the total size of the new variables we allocate, relative to the size of the input.

#### _Calculation_

| Data&nbsp;type<br><sup>:arrow_down:+Size</sup> | Size    | Description                                                                            |
| :-------------------------------------------------: | ------- | -------------------------------------------------------------------------------------- |
|                      `boolean`                      | JVM-dependent (usually 1 byte) | Stores true or false values.                                    |
|                       `byte`                        | 1 byte  | Stores whole numbers from -128 to 127.                                                 |
|                       `char`                        | 2 bytes | Stores one UTF-16 code unit. Some characters, such as most emoji, need two.            |
|                       `short`                       | 2 bytes | Stores whole numbers from `-32,768` to `32,767`.                                       |
|                        `int`                        | 4 bytes | Stores whole numbers from `-2,147,483,648` to `2,147,483,647`.                         |
|                       `float`                       | 4 bytes | Stores fractional numbers. Sufficient for storing 6 to 7 decimal digits.               |
|                       `long`                        | 8 bytes | Stores whole numbers from `-9,223,372,036,854,775,808` to `9,223,372,036,854,775,807`. |
|                      `double`                       | 8 bytes | Stores fractional numbers. Sufficient for storing 15 decimal digits.                   |

- **Dropping constants**. Counting the input array, the below code snippet has a total memory usage of _O(4*n + 4 + 4 + 4)_, but we simplify it to _O(n)_. The extra space it allocates, without the input, is _O(1)_.
```java
public static int sumArray(int[] array) {  // 4B*n
	int size = array.length;  // 4B
	int sum = 0;  // 4B
	for (int i : array) {  // 4B iterator
		sum += i;
	}
	return sum;
}
```

> [!TIP]
> To understand where variables live in memory (_Heap_ vs _Stack_), see [Memory Management](../Computing%20Systems/Memory%20Management.md#stack-vs-heap-memory).

### Recursive Vs Iterative solutions

Recursion is usually more expensive (slower and uses more memory) than iteration. Each function call is stored on the _call stack_ so the program can _return_ to the caller. Each call may also need its own memory for local variables.

The main reasons to use recursion are:
- It can be more intuitive when it mirrors how we think about the problem.
- Some data structures, such as trees, are easier to explore with recursion.
- Recursion is closely related to _reduction_ (solving a problem by reducing it to smaller instances of itself), which is central to many algorithms.

## Searching Algorithms

Searching algorithms find one or more elements in a dataset. If the data is unsorted, we need a sequential search. If it's sorted (or organized in a structure like a tree), other techniques can reduce the complexity.

### Linear Search

<sup>**Time complexity**: _O(n)_</sup>  
Linear Search is the simplest search algorithm. It checks each element in order, from the start of the collection to the end, until it finds a match. It's a sequential search algorithm.

### Binary Search

<sup>**Time complexity**: _O(log n)_ || **Space complexity**: _O(1)_ – iterative Or _O(log n)_ – recursive</sup>  
Binary Search finds an element in a **sorted array** by repeatedly halving the search interval. It uses the sorted order to beat the _O(n)_ time of Linear Search.

Binary Search is often called a D&C (_divide-and-conquer_) algorithm, but it's more precisely _decrease-and-conquer_: each step makes one recursive call on one half. True D&C algorithms, like Quick Sort, split the problem and solve both parts.

#### _Iterative approach_

```java
public static int binarySearchIter(int arr[], int target) {
	int mid, left = 0, right = arr.length - 1;
	while (left <= right) {
		mid = left + ((right - left) / 2);  // Find the ~middle index
		if (arr[mid] == target) {  // Check if 'target' is present at mid
			return mid;
		}
		if (arr[mid] < target) left = mid + 1;  // If 'target' greater, ignore left half
		else right = mid - 1;                   // If 'target' smaller, ignore right half
	}
	return -1;  // 'target' was not found
}
```

#### _Recursive approach_

```java
public static int binarySearch(int arr[], int left, int right, int target) {
	if (left <= right && left <= arr.length - 1) {
		int mid = left + ((right - left) / 2);  // Find the ~middle index
		if (arr[mid] == target) {  // Check if 'target' is present at mid
			return mid;
		}
		if (arr[mid] < target)  // If 'target' greater, ignore left half
			return binarySearch(arr, mid + 1, right, target);
		else                // If 'target' smaller, ignore right half
			return binarySearch(arr, left, mid - 1, target);
	}
	return -1;  // 'target' was not found
}
```
The space complexity of Binary Search, without considering inputs, is _O(1)_ in the iterative approach, while for the recursive implementation is _O(log n)_, due to the need for extra function calls.

### Breadth-First Search (BFS)

<sup>**Time complexity**: _O(n)_ || **Space complexity**: _O(n)_</sup>  
A method for exploring a **tree or graph**. BFS first visits all nodes one step away, then all nodes two steps away, and so on. In a tree, this means visiting every node on one level before moving to the next level. On a graph, the time complexity is _O(V + E)_ (nodes plus edges), and we must track visited nodes to avoid looping forever on cycles.

BFS uses a _Queue_ to track the nodes to visit next, so it works on the FIFO principle. When the target is **close to the source**, BFS performs better than DFS.

The worst case happens when the target is the last node visited, or isn't there at all: BFS then visits every node.

|                                                              (1)                                                              |                                                              (2)                                                              |                                                              (3)                                                              |                                                              (4)                                                              |
| :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: |
| <img alt="BFS traversal step 1" src="https://user-images.githubusercontent.com/47757441/210258444-7ad2bb4f-2c1b-4ba1-ba67-36df5682b72c.png" width="200"> | <img alt="BFS traversal step 2" src="https://user-images.githubusercontent.com/47757441/210258446-14278afb-1b46-44b5-847c-ec13f38f8ae4.png" width="200"> | <img alt="BFS traversal step 3" src="https://user-images.githubusercontent.com/47757441/210258449-f3339634-bdd3-48bb-9c35-708a8eb5bf41.png" width="200"> | <img alt="BFS traversal step 4" src="https://user-images.githubusercontent.com/47757441/210258440-00be8878-4789-40b4-b758-d2ebcc7d8953.png" width="200"> |

#### _Node class_

```java
public class Node {
	private int value;
	List<Node> children;

	public int getValue() {
		return value;
	}
}
```

#### _Iterative approach_

```java
public static Node breadthFirstSearchIter(Node root, int target) {
    Queue<Node> queue = new LinkedList<>();
    Node current;
    queue.add(root);

    while (!queue.isEmpty()) {
        current = queue.remove();
        if (current.getValue() == target) return current;
        else queue.addAll(current.children);
    }
    return null;  // Target node not found
}
```
Because the queue is FIFO, the loop only checks a node's children after it has checked every other node on the same level.

#### _Strengths_

- In an unweighted graph, BFS finds the shortest path from the starting node to any other reachable node.

#### _Weaknesses_

- BFS keeps a whole level in the queue at once, so on a binary tree it generally uses more memory than DFS.

### Depth-First Search (DFS)

<sup>**Time complexity**: _O(n)_ || **Space complexity**: _O(h)_, where _h_ is the tree height (_O(n)_ for a fully unbalanced tree)</sup>  
A method for exploring a **tree or graph**. DFS goes as deep as possible down one path before backing up and trying another. On a graph, the time complexity is _O(V + E)_, and we must track visited nodes to avoid looping forever on cycles.

DFS uses a _Stack_ (explicitly, or implicitly through the call stack when recursive), so it works on the LIFO principle. When the target is **far from the source**, DFS is often preferable to BFS.

The worst case happens when the target is the last node visited, or isn't there at all: DFS then visits every node.

|                                                              (1)                                                              |                                                              (2)                                                              |                                                              (3)                                                              |                                                              (4)                                                              |                                                              (5)                                                              |
| :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: | :---------------------------------------------------------------------------------------------------------------------------: |
| <img alt="DFS traversal step 1" src="https://user-images.githubusercontent.com/47757441/210252635-650140ea-1aef-4229-b62e-2597f43fe86c.png" width="200"> | <img alt="DFS traversal step 2" src="https://user-images.githubusercontent.com/47757441/210252637-f59b3ea1-a753-4a7b-9550-dc2609dd64e2.png" width="200"> | <img alt="DFS traversal step 3" src="https://user-images.githubusercontent.com/47757441/210252638-0265bbf8-98e4-4f15-a7a4-5efdd07ed8eb.png" width="200"> | <img alt="DFS traversal step 4" src="https://user-images.githubusercontent.com/47757441/210252641-f885806b-0b14-4c18-9bac-ac74cd2a1d52.png" width="200"> | <img alt="DFS traversal step 5" src="https://user-images.githubusercontent.com/47757441/210252629-e6d976b6-0b6f-4ed6-9e92-b6483ba126f3.png" width="200"> |

#### _Node class_

```java
public class Node {
	private int value;
	Node left;
	Node right;

	public int getValue() {
		return value;
	}
}
```

#### _Recursive approach_

```java
public static void depthFirstSearch(Node node) {
	if (node != null) {
		System.out.println(node.getValue());    // Pre-order traversal
		depthFirstSearch(node.left);
		// System.out.println(node.getValue()); // In-order traversal
		depthFirstSearch(node.right);
		// System.out.println(node.getValue()); // Post-order traversal
	}
}
```

#### _Iterative approach_ (pre-order)

```java
public static void depthFirstSearchIter(Node root) {
	if (root == null) return;
	Stack<Node> stack = new Stack<>();
	Node current;
	stack.push(root);

	while (!stack.isEmpty()) {
		current = stack.pop();
		System.out.println(current.getValue());  // Pre-order traversal
		// Push right first so that left is processed first
		if (current.right != null) {
			stack.push(current.right);
		}
		if (current.left != null) {
			stack.push(current.left);
		}
	}
}
```
Iterative in-order and post-order traversals need different logic than pre-order.

#### _Strengths_

- DFS on a binary tree generally requires less memory than BFS.
- DFS can be easily implemented with recursion.

#### _Weaknesses_

- DFS doesn't necessarily find the shortest path to a node, while BFS does.

## Sorting Algorithms

A sorting algorithm arranges the elements of an array or list in a specific order.

|                |          Best          |        Average         |       Worst-case       |
| :------------: | :--------------------: | :--------------------: | :--------------------: |
| Selection Sort |   _O(n<sup>2</sup>)_   |   _O(n<sup>2</sup>)_   |   _O(n<sup>2</sup>)_   |
|  Bubble Sort   |         _O(n)_         |   _O(n<sup>2</sup>)_   |   _O(n<sup>2</sup>)_   |
| Insertion Sort |         _O(n)_         |   _O(n<sup>2</sup>)_   |   _O(n<sup>2</sup>)_   |
|   Heap Sort    | _O(n&nbsp;log&nbsp;n)_ | _O(n&nbsp;log&nbsp;n)_ | _O(n&nbsp;log&nbsp;n)_ |
|   Merge Sort   | _O(n&nbsp;log&nbsp;n)_ | _O(n&nbsp;log&nbsp;n)_ | _O(n&nbsp;log&nbsp;n)_ |
|   Quick Sort   | _O(n&nbsp;log&nbsp;n)_ | _O(n&nbsp;log&nbsp;n)_ |   _O(n<sup>2</sup>)_   |

<sup>_Quick Sort is usually the fastest in practice. See [why](#why-is-quick-sort-usually-faster-in-practice)._</sup>

### Selection / Bubble / Insertion Sort

- **Selection Sort**. Repeatedly selects the smallest element from the unsorted part of the array and moves it to the front.
<p align="center">
  <img alt="Selection Sort illustration" src="https://user-images.githubusercontent.com/47757441/211066328-a80139a7-c2cf-4d45-811b-8f4bba20e501.png" width="275">
</p>

- **Bubble Sort**. Repeatedly compares adjacent elements and swaps them if they're in the wrong order. Like air bubbles rising to the surface, the largest remaining element moves to the end on each pass. It can stop early when a pass makes no swaps, which gives its _O(n)_ best case.
<p align="center">
  <img alt="Bubble Sort illustration" src="https://user-images.githubusercontent.com/47757441/211066330-59a4af6c-e9ce-4470-a29e-5c60d0678ec9.png" width="275">
</p>

- **Insertion Sort**. Builds a sorted section at the start of the array, one item at a time. Each iteration takes the next unsorted element and inserts it at its correct place in the sorted section.
<p align="center">
  <img alt="Insertion Sort illustration" src="https://user-images.githubusercontent.com/47757441/211066324-ef45864a-f287-4991-bab4-1ca40d18f191.png" width="275">
</p>

All three algorithms have quadratic worst-case time complexity, so they're slow on large datasets.

### Heap / Merge / Quick Sort

- **Heap Sort**. Similar to Selection Sort: it repeatedly selects the largest item and moves it to the end of the array. But instead of scanning the whole array to find the largest item, it first turns the array into a _max-heap_ to speed things up. A _max-heap_ is a complete binary tree where each node's value is greater than or equal to its children's values.  
<sup>_No need to know Heap Sort by heart_</sup>

- **Merge Sort**. Splits the array in half, recursively sorts each half, then merges the two sorted halves into one sorted array.
```java
public static int[] mergeSort(int[] arr) {
	if (arr.length <= 1) return arr;  // Base case: single element array
	// Split the input in half
	int middleIndex = arr.length / 2;
	int[] left = Arrays.copyOfRange(arr, 0, middleIndex);
	int[] right = Arrays.copyOfRange(arr, middleIndex, arr.length);

	// Sort each half
	int[] leftSorted = mergeSort(left);
	int[] rightSorted = mergeSort(right);

	return mergeArrays(leftSorted, rightSorted);  // Merge the sorted halves
}

private static int[] mergeArrays(int[] arr1, int[] arr2) {
	int arrOneIdx = 0;
	int arrTwoIdx = 0;
	int mergedArrIdx = 0;
	int[] mergedArray = new int[arr1.length + arr2.length];

	// Both arrays to merge have some items left in them
	while (arrOneIdx < arr1.length && arrTwoIdx < arr2.length) {
		// Pick the smaller element and add it to the merged array
		if (arr1[arrOneIdx] <= arr2[arrTwoIdx]) {
			mergedArray[mergedArrIdx] = arr1[arrOneIdx];
			arrOneIdx++;
		} else {
			mergedArray[mergedArrIdx] = arr2[arrTwoIdx];
			arrTwoIdx++;
		}
		mergedArrIdx++;
	}

	// Copy remaining elements of 'arr1', if any
	while (arrOneIdx < arr1.length) {
		mergedArray[mergedArrIdx] = arr1[arrOneIdx];
		mergedArrIdx++;
		arrOneIdx++;
	}

	// Copy remaining elements of 'arr2', if any
	while (arrTwoIdx < arr2.length) {
		mergedArray[mergedArrIdx] = arr2[arrTwoIdx];
		mergedArrIdx++;
		arrTwoIdx++;
	}

	return mergedArray;
}
```

- **Quick Sort**. Picks a _pivot_ element and partitions the array: smaller items go to its left and larger items to its right. Then it recursively sorts both sides.
```java
/**
* Sorts [arr] from [start] index to [end] index.
*/
public static void quickSort(int[] arr, int start, int end) {
	if (start < end) {
		int partitionIdx = partition(arr, start, end);  // Divide the array into two smaller sub-arrays
		// Recursively sort each sub-array
		quickSort(arr, start, partitionIdx - 1);
		quickSort(arr, partitionIdx + 1, end);
	}
}

private static int partition(int[] arr, int start, int end) {
	int mid = start + (end - start) / 2;
	swap(arr, mid, end);  // Use the middle element as pivot to avoid the worst case on sorted input
	int pivotIdx = end;
	int pivot = arr[pivotIdx];
	int i = start - 1;

	for (int j = start; j < end; j++) {
		if (arr[j] <= pivot) {
			i++;
			// Swap element at 'i' for element at 'j'
			swap(arr, i, j);
		}
	}
	// Swap the pivot element with the greater element at position 'i + 1'
	swap(arr, i + 1, pivotIdx);
	return i + 1;  // Return the position from where partition is done
}

private static void swap(int[] arr, int i, int j) {
	int temp = arr[i];
	arr[i] = arr[j];
	arr[j] = temp;
}
```

Quick Sort and Merge Sort are **_divide-and-conquer_** algorithms. They split a problem into smaller sub-problems, solve each one recursively, then combine the results to solve the original problem.

#### Why is Quick Sort usually faster in practice?

Quick Sort sorts in place, makes few unnecessary swaps, and reads memory sequentially, which is cache-friendly. Heap Sort swaps elements even when the data is already sorted, and jumps around memory. Merge Sort copies every element to a secondary array and back, even when the data is already sorted.

Quick Sort's performance depends mainly on how it picks the pivot. Ideally, the pivot is picked at random. The implementation above uses the middle element.

Early versions of Quick Sort picked the leftmost (or rightmost) element as the pivot. These inputs caused the worst case:
- The input is **already sorted**, and the pivot is the **leftmost** element. Each partition splits the array into two very unbalanced parts: one with 0 elements and one with _n - 1_.
- The input is **reverse sorted**, and the pivot is the **rightmost** element. Again, each partition creates parts of size 0 and _n - 1_.
- All elements **are the same**. With a two-way partition like the one above (Lomuto), each partition creates a sub-array of length _n - 1_, regardless of the pivot.

Another way to avoid the worst case is to randomly shuffle the input before sorting. Real-world input is often nearly sorted, so many languages use _Tim Sort_ (a hybrid of Merge Sort and Insertion Sort that runs in _O(n)_ on sorted input) by default. Python's `list.sort` (with Powersort's merge policy) and V8's `Array.prototype.sort` use it. Java uses it for objects, and a Dual-Pivot Quick Sort for primitive arrays.

[^1]: In computer science, logarithms usually come from repeatedly halving the input, as in _divide-and-conquer_ algorithms or binary values. So we use base _2_ by default, and write _log<sub>2</sub> n_ as _log n_.
