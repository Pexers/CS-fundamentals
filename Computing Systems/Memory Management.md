<h1 align='center'>Memory Management</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

## Virtual Memory

Virtual memory is an abstraction that gives each process its own private address space. Programs use _virtual addresses_, which the CPU's MMU (Memory Management Unit) translates to _physical addresses_ in RAM, using tables managed by the OS. This has several benefits:
- **Isolation**: a process can't read or overwrite the memory of another process or of the kernel.
- **Simplicity**: each process sees a large, contiguous address space, even if its data is scattered across RAM.
- **More memory than RAM**: rarely used pages can be moved to disk (see [Swap Space](#swap-space)), so processes can use more memory than is physically available.

### Paging

Most operating systems implement virtual memory with _paging_:
- **Page**: a fixed-size block of virtual memory, usually 4KB. Physical RAM is divided into _frames_ of the same size.
- **Page table**: a per-process table that maps each virtual page to a physical frame. The CPU caches recent translations in the TLB (Translation Lookaside Buffer) to avoid reading the page table on every access.
- **Page fault**: an exception raised when a process accesses a page that isn't in RAM. The OS loads the page (e.g., from swap or from a file), updates the page table and resumes the process. If the address is invalid, the OS stops the process instead (a _segmentation fault_ on Linux).

### Swap Space

Swap space is an area of disk (a swap partition or file on Linux, the page file on Windows) that backs virtual memory. When RAM is full, the OS moves inactive pages from RAM to swap. If a process accesses one of these pages again, a page fault brings it back to RAM.

Disk is much slower than RAM, so swapping slows the system down. If the system spends most of its time moving pages between RAM and disk, it's called _thrashing_.

## Stack Vs Heap Memory

The examples below use Java, where every thread has its own _stack_ and all threads share the _heap_.

The _stack_ stores method calls in LIFO (Last-In-First-Out) order. Each method call creates a new block (stack frame) that holds its local variables and arguments. Primitive values are stored directly in the frame. For objects, the frame only holds the reference, not the object itself. When the method returns, its frame is freed. The stack is fast but small; too many nested calls (e.g., infinite recursion) throw a `StackOverflowError`.

The _heap_ stores all objects, including their fields (both primitive and non-primitive), and static variables. Objects on the heap outlive the method that created them, as long as something still references them. The heap is much larger than the stack and is managed by the [garbage collector](#garbage-collection). When it's full, the JVM throws an `OutOfMemoryError`.

### _Practical example_

```java
public class Memory {
	public static int counter = 0;  // Heap, static variable

	public static void main(String[] args) {  // Stack, main method block
		int i = 1;  // Stack
		Memory mem = new Memory();  // 'mem' reference in Stack, object in Heap
		Object obj = new Object();  // 'obj' reference in Stack, object in Heap
		mem.foo(obj);  // New Stack block created for foo method
	}  // Method block becomes free in Stack

	private void foo(Object param) {  // Stack, foo method block
		String str = param.toString();  // 'str' reference in Stack, String object in Heap
		String greeting = "Hello";  // 'greeting' reference in Stack, String literal in the String pool (part of the Heap)
		System.out.println(greeting + " " + str);
	}  // Method block becomes free in Stack
}
```

## Garbage Collection

In Java, heap memory is freed automatically by the garbage collector (GC). The GC finds objects that can no longer be reached from any _GC root_, such as local variables on thread stacks or static variables, and reclaims their memory.

Most JVM collectors are _generational_. New objects are allocated in the _young generation_, which is collected often and quickly, since most objects die young. Objects that survive several collections are moved to the _old generation_, which is collected less often. G1 is the default collector in the HotSpot JVM.

Garbage collection prevents dangling pointers and most memory leaks, but not all of them: objects that are still referenced but no longer needed (e.g., entries that are never removed from a static `Map`) are never collected.
