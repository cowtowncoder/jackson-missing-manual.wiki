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

```
```


