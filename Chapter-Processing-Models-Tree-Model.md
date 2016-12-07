## Jackson Manual: Processing model - Tree Model

`Tree Model` means a representation of JSON content (data read from JSON, or to be written as JSON) that is based on logical tree that consists of `JsonNode` nodes. It is "JSON-centric" in that it represents faithfully contents of a JSON document and provides only simplest abstraction. This makes it in some ways the most natural representation as nodes correspond to specific tokens in JSON document: but it can conversely make it less natural for actual processing of data contained.

### Example JSON

Using a simplified version of JSON document we saw in Introduction:

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25,
  "phoneNumber": [
    {
      "type": "home",
      "number": "212 555-1234"
    }
  ]
}
```

and code to read that input from a `File`:

```java
ObjectMapper mapper = new ObjectMapper();
JsonNode userNode = mapper.readTree(new File("customer.json"));
```

we would get following logical Tree Model instance:

![Diagram of sample JSON Tree](http://cowtowncoder.github.io/jackson-missing-manual/diagrams/Tree-model-example.svg)

### Basics of `JsonNode` (General)

* Singly-linked (parent to child) tree, no parent linkage
* (Scalar) Value nodes immutable; structured nodes (Object, Array) mutable
* `JsonNode` has read-access (traversal, scalar value access); for modifications need to cast

[Simplified JsonNode class diagram -- excluding some]

[Brief discussion on `MissingNode`?]

#### Basics: Creating Trees

Briefly covered in Introduction. Three main ways to get a `JsonNode`.
API accessed via `ObjectMapper`, `ObjectReader` (covered in detail later on):

* `readTree()`
* `createObjectNode()` / `createArrayNode()`
* `valueAsTree()` (specialization of `convertValue()`)

#### Basics: Accessing data

* Simple traversal: `get` / `path` / `with`
* Path with `JsonPointer`, from any node (can create `MissingNode`)
* To access contained values:
    * `asXxx()` (coercion), `isXxx()`
    * `iterator()` for child nodes of Arrays, Objects
    * `fields()` / `fieldName()` for Object properties

#### Basics: Modifying trees

* Must cast to `ObjectNode` / `ArrayNode`
* `ObjectNode`:
    * `put(name, value)`, `set()` / `replace()` / `remove(key)`, `size()`, `without()`
* `ArrayNode`:
    * `add(value)` / `insert() / `set()` / `remove()`

#### Misc: Other operations

Conversions:

* `treeToValue()`: from Tree to Databinding
* `treeAsTokens()`: from Tree to Streaming input

Equality comparisons:

* Default works as expected: can add custom comparators
* Custom tree models using `JsonNodeFactory`
