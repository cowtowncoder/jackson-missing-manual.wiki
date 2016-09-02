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

### Directly generating JSON

Another alternative is to use a lower-level API -- so-called "Streaming generator" (*), where you will directly specify JSON tokens to write. This is actually what higher level functionality (described above) also uses: for actual encoding of data, accessed from POJOs, streaming generator is always used (**).

Creation of the generator is bit more involved, but otherwise code is pretty simple:

```java
File resultFile = new File("stuff.json");
JsonGenerator gen = mapper.getFactory().createGenerator(file, JsonEncoding.UTF8);
gen.writeStartObject();
gen.writeStringField("message", "Hello world!");
gen.writeEndObject();
gen.close();
```

and this example would produce JSON

```json
{"message":"Hello world!"}
```

in File `stuff.json`.

The main drawback of this approach is simply amount of code you end up writing when writing larger
sets of data.

(*) we shall have much more to say about Streaming API in [Chapter X]
(**) while we talk about JSON generator in this case, generators exist for other formats as well; more on this in [Chapter X]

### Write as ... ?

Beyond writing JSON into a `File`, or as a `String`, Jackson directly supports other targets as well;
similar to how many input sources are supported.

Here are examples of alternate targets:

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
