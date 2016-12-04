## Chapter: Processing Models

Many JSON libraries offer just a single method of processing JSON content: for example, the original Java org.json reference implementation (https://github.com/stleary/JSON-java) only offers a tree representation, similar to
to Document Object Model (DOM) view of XML content. Other libraries expose JSON content by binding it to Java objects; and yet others offer streaming-only model, similar to SAX API used with XML.
At high level it is possible to differentiate 3 major models:

* "Tree Model" in which all JSON values (structured values like Objects and Arrays, and scalar values like Strings, Numbers and Booleans)are represented as node objects, forming a tree structure that can be traversed.
* "Data-binding" in which incoming JSON is mapped to structurally matching Java Objects (standard JDK types, custom POJOS and any combination thereof)
    * Sometimes a variation that only binds to "natural" Java Objects (`List`s, `Map`s, `String`s, `Boolean`s, `Number`s and `null) is called "untyped ". However internally there isn't much difference between this and "full" data-binding so we consider there to be just 3 "canonical" models.
* "Streaming" in which JSON is expressed as an ordered sequence of low-level JSON tokens (events)

The reason for different models is that they offer different trade-offs for convenience and performance, and some models work better for certain kinds of use cases. Since there are valid reasons for different models, Jackson offers multiple models that can be used independently (use one you prefer) but that also interoperate seamlessly: you can use any combination and transform between models.

Jackson supports all 3 canonical processing models.
We will cover models in this order as it tends to be the most intuitive order for new users:

* [Processing Model: Tree Model](Chapter-Processing-Models-Tree-Model)
* [Processing Model: Data-Binding (full)](Chapter-Processing-Models-Data-Binding)
* [Processing Model: Data-binding (untyped)](Chapter-Processing-Models-Untyped-Binding)
* [Processing Model: Streaming](Chapter-Processing-Models-Streaming)
