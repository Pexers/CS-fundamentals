<h1 align='center'>Data Serialization Languages</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Data serialization languages are formats that encode data structures or objects so they can be stored, sent, and rebuilt later. Systems use them to exchange data, for example in APIs and configuration files.

## Common Data Serialization Languages

### BSON (Binary JSON)

- Binary encoding of JSON-like documents.
- Adds types that JSON lacks, such as dates and binary data.
- Used by MongoDB to store and query documents efficiently.

BSON is binary and not human-readable. Conceptually, a document looks like JSON:
```javascript
{
	name: "John Doe",
	age: 30,
	languages: ["Python", "JavaScript", "Go"]
}
```

### JSON (JavaScript Object Notation)

- Lightweight, human-readable, and easy to parse.
- Commonly used in web APIs and configuration files.
- Supports objects, arrays, numbers, strings, booleans, and null.

```json
{
	"name": "John Doe",
	"age": 30,
	"languages": ["Python", "JavaScript", "Go"]
}
```

### Protocol Buffers (protobuf)

- Language-neutral, platform-neutral, extensible binary format developed by Google.
- Requires a schema definition. Used for high-performance communication between services (e.g., gRPC).

**Schema (person.proto):**
```proto
syntax = "proto3";

message Person {
	string name = 1;
	int32 age = 2;
	repeated string languages = 3;
}
```

The `protoc` compiler generates classes from the schema for a target language (e.g., Java). These classes serialize `Person` objects to a compact binary format that isn't human-readable.

### TOML (Tom's Obvious, Minimal Language)

- Minimal, human-readable configuration file format.
- Supports hierarchical data using tables and arrays.
- Popular in Rust and Python projects for configuration (e.g., `Cargo.toml`, `pyproject.toml`).

```toml
name = "John Doe"
age = 30
languages = ["Python", "JavaScript", "Go"]
```

### XML (eXtensible Markup Language)

- Text-based, hierarchical, and self-descriptive.
- Widely used for document storage and data interchange.
- Verbose but highly flexible.

```xml
<person>
	<name>John Doe</name>
	<age>30</age>
	<languages>
		<language>Python</language>
		<language>JavaScript</language>
		<language>Go</language>
	</languages>
</person>
```

### YAML (YAML Ain't Markup Language)

- Human-friendly, indentation-based format.
- Supports complex data structures and multiple documents.
- Commonly used for configuration files (e.g., Docker Compose, Kubernetes).

Three dashes (`---`) mark the start of a document. They're optional for a single document, but let one file hold multiple documents.

```yaml
---
name: John Doe
age: 30
languages:
  - Python
  - JavaScript
  - Go
```
