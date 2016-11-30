## Jackson Manual: Background - Origins

### First There Was Streaming API

The very first version of Jackson, released in August of 2007, only contained implementation of the Streaming API: ability to create `JsonParser`s for reading JSON as a sequence of `JsonToken`s, and `JsonGenerator`s for writing JSON using write methods that correspond to tokens as well. Design itself was very similar to the standata Java "pull-parser" API, [Stax](https://en.wikipedia.org/wiki/StAX) which I had implemented for [Woodstox](https://github.com/FasterXML/woodstox) XML parser. My original idea was to write an efficient, production-quality streaming processing library, so that others could write higher layers for actual data-binding and perhaps other processing layers.

### Sapling of Tree Model

What ended happening, however, was that while there was some adoption, most users just used streaming API as is; or in some cases wrote converters to use existing XML tools for higher-level operation. So, after couple of months I added a simple Tree model (which is the basis of later full Tree Model), as well as "untyped" (sometimes also called "simple") data-binding into `List`s, `Map`s and other "natural" JDK types.
These additions were well-received, but I did not see anyone working on actual data-binding, similar to how JAXB had been written for XML -- this seemed strange to me considering how much simpler writing such a library for JSON would be, compared to complexities of XML that are mostly due to impedance between OO models and hierarchic data model of XML.

### No One Built It so I Had To

After about a year the core library was quite mature and relatively widely used (from what I could tell by feedback), and I started toying with the idea of writing actual data-binding functionality. At first I considered this more of a proof-of-concept -- to show what is doable, to egg someone else to do it better, a more complete implementation -- but after adding pieces (for writing, as that was easier to do; then reading), getting feedback, I started considering possibility that maybe this could be production-ready implementation. And over time it grew to be one.

### More Reading

If you are interested in a more complete historical overview, check out [Brief History of Jackson the JSON processor](http://www.cowtowncoder.com/blog/archives/2013/08/entry_479.html).
