## Jackson Manual: Introduction - Pre-requisites

Jackson is a Java library (or, perhaps, framework) and to use it you need to know how to get
necessary jars that it consists of, usually by using a build system that knows how to resolve
and use dependencies, given "coordinates" of the component(s) you need.

This book does not teach you how to do that: there are many, many good tutorials for that purpose.
Appendix X does list all the necessary coordinates: for now here is the minimum that should be enough
for examples

This book covers Jackson major version 2; specifically, it is written with feature set of 2.8 in mind.

### Jackson core components

There are 3 Jackson 2.x core components: they all have `com.fasterxml.jackson.core` as the Maven Group Id;
their Artifact Ids are:

* `jackson-annotations`: jar that contains (almost) all annotations that may be used for configuration
* `jackson-core`: jar that contains streaming reader (`parser`) and writer (`generator`) abstractions, implementations for reading/writing JSON
* `jackson-databind`: jar that contains data-binding functionality, system that allows reading JSON (and other supported data formats) into Java Objects, and writing Java Objects as JSON
    * depends on `jackson-annotations` and `jackson-core`
    * contains a small set of additional annotations that rely on datatypes specified in databind package itself

You will need all of these, but it should be enough to add a dependency to `jackson-databind` as it has direct dependency declarations for other two.

Note that you do not need to use Maven for building; any other standard build system should do.
But for convenience it makes sense to access these artifacts from Maven Central, even using
different build system (like Gradle), or managing dependencies directly (downloading jars from
Maven Central to add to classpath locally).

### Version used

Although most examples work with any Jackson 2.x version, book was written specifically against
Jackson 2.8.5. Any later version will also work fine.

### Extension components

There are many extension components referenced in later chapters, but for Intro we will need 2 data format extensions.

Both have Maven Group Id of `com.fasterxml.jackson.dataformat`, and following artifact ids:

* CSV dataformat module: `jackson-dataformat-csv`
* XML dataformat module: `jackson-dataformat-xml`
