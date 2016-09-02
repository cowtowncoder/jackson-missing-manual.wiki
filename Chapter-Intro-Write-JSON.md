## Jackson Manual: Introduction - Write JSON

The other common task, after (or possibly instead of) reading JSON is that of writing
JSON. Typically you start by having a set of Java Objects that represent data, and you
would like to produce JSON that contains that data. Sometimes there is a straight one-to-one
mapping between Objects you have and JSON you want to produce; sometimes you will generate
data on the fly.

### Write from... ?

As with reading, there are some choices to be made regarding approach to take.
However, your main choices are down to two:

1. Ask Jackson to "serialize" a Java Object (*)
2. Explicitly instruct Jackson to write JSON by specifying step-by-step writes

### Writing Java Objects

If you already have an Object that represents the data -- a POJO, `Map`, `List`, array, or about any other structured Java Object -- it is simple to produce matching JSON from it:

```
final ObjectMapper mapper = new ObjectMapper();
User user = new User(...);
String json = mapper.writeValueAsString(user);
```

Mapping itself is direct and based on properties similar to when reading: `public` getters (like `getValue()` for property `value`) or fields are used to access data to write, and contents are hierarchically accessed as necessary: POJOs may have further structured values.

(*) or a sequence of Objects, as we shall see in a later chapter

### Write as ... ?

Although examples above produced a Java `String` that contains JSON to write, it is more common that what you really want is to write JSON into a `File` or send it over the network as a response or a request.
Most commonly needed output targets are directly supported, similar to how many input sources are supported.
Here are some simple examples:

```java
User user = new User(...);
byte[] asBytes = mapper.writeValueAsBytes(user);
mapper.writeValue(new File("result/result1.json"), user);
OutputStream out = ....;
mapper.writeValue(out, user);
Writer w = ...;
mapper.writeValue(w, user);
DataOutput dataOut = ....; // by Hadoop, for example
mapper.writeValue(dataOut, user);
// and so on, you get the idea!
```

and as you can see the API is quite uniform: target is the first argument, Object to write as JSON second argument.
