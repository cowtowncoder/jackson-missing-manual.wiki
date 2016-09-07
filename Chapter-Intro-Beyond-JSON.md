## Jackson Manual: Introduction - Beyond JSON

As briefly mentioned earlier, Jackson suite also offers other backends (called "dataformat modules", or "dataformats" for short): while JSON was the first backend implemented, it has not been the only one for years now.

We will look into the full(er) list of existing dataformat modules, but let's show case couple of
backends to now give an idea of both usage, and possibilities this opens.

### Reading XML

To read and write XML data, you will need to use a `XmlMapper` -- a sub-class of `ObjectMapper` -- for all access. But this is about the only immediately obvious difference.
Using the `Point` class definition we saw earlier on, expected XML format could look like this: (*)

```xml
<point>
  <x>1</x>
  <y>4</y>
  <z>6</z>
</point>
```

or:

```xml
<point x="1" y="4" z="6" />
```

and reading code would look like:

```java
XmlMapper xmlMapper = new XmlMapper();
Point p = xmlMapper.readValue(new File("coord.xml"), Point.class);
```

Code to write out XML in same format is left (for now!) as an exercise to the reader.

(*) one way to see what expected structure would look like you can try constructing object instance and writing it out -- Jackson focuses on making sure that it can read back what it writes -- and this lets you see if there are unexpected differences between structure you have, and output you got. 

### Writing CSV


