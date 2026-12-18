<h1 align='center'>Programming Languages</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

## Compiled Vs Interpreted Languages

### Compiled Languages

Compiled languages are translated ahead of time into machine code that the processor runs directly. As a result, they tend to run faster and use fewer resources than interpreted languages. Lower-level ones, like C, C++, and Rust, also give the developer more control over hardware, such as memory management. Compiled languages need a build step: you must recompile the program after every change.

Examples:
- C
- C++
- Rust
- Go: compiles to a single native binary, usually statically linked.

### Interpreted Languages

In interpreted languages, the hardware doesn't run the source code directly. Instead, another program, called an interpreter, reads and runs it statement by statement. This makes development and debugging more flexible, but traditionally runs slower than compiled code. Modern runtimes often use just-in-time (JIT) compilation to narrow the speed gap.

Popular interpreted languages:
- Python
- JavaScript
- Ruby
- PHP

### Languages that are both Compiled and Interpreted

Many languages are first compiled to an intermediate form (bytecode), which a virtual machine then interprets or JIT-compiles. Whether a language counts as "compiled" or "interpreted" often depends on the implementation, not the language itself.

For example:
 - **Python** (CPython) compiles source code to bytecode (`.pyc` files), which the Python virtual machine then interprets.
 - **Java** compiles source code to bytecode, which the Java Virtual Machine (JVM) interprets or JIT-compiles to machine code.
 - **C#** compiles to Intermediate Language (IL), which the .NET runtime JIT-compiles to machine code.
 - **Kotlin** compiles to JVM bytecode, JavaScript, WebAssembly, or native machine code (Kotlin/Native), depending on the target platform.

## Library Vs Package Vs Dependency

- **Library:** A collection of pre-written code that programs import and call to reuse functionality.
- **Package:** A unit that groups related modules or libraries, usually distributed together. In some languages, packages also provide namespaces.
- **Dependency:** Any external code (library, package, framework) that a project needs to work. Dependencies must be declared and installed for the project to run.

### Python Virtual Environment

A virtual environment isolates a Python project's dependencies from the system-wide installation and from other projects. Python includes the `venv` module for this.

```sh
# Create a virtual environment in the .venv folder
$ python3 -m venv .venv
# Activate it (on Windows: .venv\Scripts\activate)
$ source .venv/bin/activate
# Install dependencies inside it
$ pip install -r requirements.txt
# Deactivate it
$ deactivate
```
