<h1 align='center'>Memory Management</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

## Virtual Memory

Virtual memory is an area of a computer system's secondary memory storage space, such as an HDD or SSD, that acts as if it were a part of the system's RAM or primary memory.

## Swap Space

Like virtual memory, swap space is a secondary memory. It's used by the OS when there is no physical memory (RAM) available for further execution of the processes. If the OS faces a situation when it needs memory, but the RAM is full, it moves the inactive pages from RAM to swap memory. If these pages are needed in the future, the OS can move them again from swap space to RAM.
It offers a slower access time compared to RAM since it is located in the disk memory. Swap space is actually a part of the virtual memory.

## Stack Vs Heap Memory

If we have a variable which is intended to outlive the execution of the method that created it, it needs to be on the _heap_. This applies both to primitive and non-primitive data types.

If a variable is intended to go out of scope shortly after its creation – say, at the end of the method in which it's created, or even earlier – then it's appropriate for that variable to be created on the _stack_. Local variables and method arguments fit this criterion; if they are primitives, the actual value will be on the _stack_, and if they are references to the object (but not the object itself) it will be on the _stack_ as well.

_Stack_ memory is always referenced in LIFO (Last-In-First-Out) order. Whenever a method is invoked, a new block is created in the _stack_ memory for the method to hold local primitive values and reference to other objects. As soon as the method ends, the block becomes unused and becomes available for the next method. _Stack_ memory size is very less compared to _heap_ memory.

### _Practical example_

```java
public class Memory {
	public static int counter = 0;  // Heap, global variable

	public static void main(String[] args) {  // Stack, main method block
		int i = 1;  // Stack
		Memory mem = new Memory();  // 'mem' reference in Stack, object in Heap
		Object obj = new Object();  // 'obj' reference in Stack, object in Heap
		mem.foo(obj);  // New Stack block created for foo method
	}  // Method block becomes free in Stack

	private static void foo(Object param) {  // Stack, foo method block
		String str = param.toString();  // 'str' reference in Stack, String object in Heap (within the String pool)
		System.out.println(str);
	}  // Method block becomes free in Stack
}
```
