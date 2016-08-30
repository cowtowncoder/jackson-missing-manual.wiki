## Jackson Manual: Introduction

This document (book, wiki page) tries to be the Usage Manual you always wanted to learn how to make effective use of the tool set known as Jackson Data Processor (*). Due to the sheer size of the tool set and problem domain it can be used on,
this manual will fall on wide-but-not-super-deep category: this is by design.
I try to cover things in enough depth to get you started; and will try not to over-simplify concepts, but at some point it may be necessary dig in alternative documentation -- this is not the "Exhaustive and Detailed Reference Manual".

In fact, to explain the full scope of things to cover would be worth a chapter of its; ditto for covering background
information to help understand packaging and some design decisions. Instead of digging deep right away, this chapter
focuses on getting started with the most common use case: handling JSON data, showing how to do things but without
extensive commentary.

(*) nee "Jackson JSON parser"

### [Read JSON](Chapter-Intro-Read-JSON)

### [Write JSON](Chapter-Intro-Write-JSON)

### [Conversions](Chapter-Intro-ConvertValue)

### [Beyond JSON](Chapter-Intro-Beyond-JSON)

### Use case: Read JSON from a File

Let's start with a simple JSON document; this one from [Wikipedia](https://en.wikipedia.org/wiki/JSON#Samples):

```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25,
  "address": {
    "streetAddress": "21 2nd Street",
    "city": "New York",
    "state": "NY",
    "postalCode": 10021
  },
  "phoneNumber": [
    {
      "type": "home",
      "number": "212 555-1234"
    },
    {
      "type": "fax",
      "number": "646 555-4567"
    }
  ],
  "gender": {
    "type": "male"
  }
}
```

With some libraries you would have a single way to deal with such content from Java.
With Jackson you have a choice of multiple "processing models": without going into full detail (which we shall in [Chapter X]), we have 3 immediate possibilities:

* Read as Java `Map`, where property values are "simple" types like `java.lang.Number`, `java.lang.String`, `java.lang.Boolean`, `java.util.Map` and `java.util.List`.
* Read as "Plain Old Java Object" ("POJO", sometimes referred to as "Java Bean"): class defined by you, with settable/gettable properties or public fields
* Read as Jackson-specific reads, `JsonNode`s.

All models have their benefits and drawbacks and some developers prefer one approach over others.
For now let's just have an overview how each is done; code is almost identical.

#### Read JSON as simple `Map`

Code to read above-mentioned content into `java.util.Map` is simple:

```java
ObjectMapper mapper = new ObjectMapper(); // same for all cases; reusable, construction not repeated
Map<String,Object> map = mapper.readValue(new File("stuff.json"), Map.class);
```

after which you can access values via `Map` API:

```java
String firstName = (String) map.get("firstName");
Map<String,Object> address = (Map<String,Object> map.get("streetAddress");
int postalCode = ((Number) address.get("postalCode")).intValue();
```

#### Read JSON as POJO

If we want to read JSON as a POJO, we need to have a Java class definition.
Simplest one would look like so (*):

```java
public class User {
  public String firstName, lastName;
  public int age;
  public Address address;
  public List<Phone> phoneNumber;
  public Gender gender;
}

public class Address {
  public String streetAddress;
  public String city;
  public State state;
  public int postalCode;
}
public enum State {
   NY, WA; // and probably all the rest....
}
public class Phone {
  public String type;
  public String number;
}
public class Gender {
  public String type;
}
```

and code to read JSON in would be:

```java
// presuming we have `mapper` available:
User user = mapper.readValue(new File("stuff.json"), User.class);
```

and access just like any other Java objects:

```java
String firstName = user.firstName;
// or, if you had getter:
// String firstName = user.getFirstName()
int postalCode = user.address.postalCode;
```

which is bit simpler than with `Map`, after actually creating the class structure if it did not exist.

(*) but you can do it in much more elaborate way too; add getters/setters -- here we focus on brevity and clarity

#### Read JSON as `JsonNode`

And the last way is not very different:

```java
// presuming we have `mapper` available:
JsonNode userNode = mapper.readTree(new File("stuff.json"));
```

with access more similar to `Map` case:

```java
String firstName = userNode.get("firstName").asText();
Map<String,Object> address = (Map<String,Object> map.get("streetAddress");
int postalCode = userNode.path("address").path("postalCode").asInt();
// or, with JsonPointer (spoiler alert!)
// int postalCode = userNode.at("/address/postalCode").asInt();
```

#### Read JSON as POJO

Having 

- Read, write JSON, from File, into File, as text, byte[], convert to Map
- Read JSON as JsonNode, use JsonPointer
- Write XML
- Read Avro, convert to Map

