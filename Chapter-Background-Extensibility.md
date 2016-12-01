## Jackson Manual: Background - Extensibility

Alongside development of making Jackson a fully-featured JSON processing library I kept on thinking of how to achieve one thing that I really wanted to achieve: not having to implement everything for everyone. By "having to" I do not mean any particular obligation to do this, but rather that if the overall design does not either allow or support extensibility, then the library has to implement all features within its own code base. This is a particularly challenging problem in data-binding for one main reason: while general support for POJOs helps tackle most user-level problems (where users can often design their objects to work well with data-binding), it does not help with third-party datatypes.

A good example is the popular [Joda](https://github.com/JodaOrg/joda-time) date/time library: it is well-designed, widely used replacement for original JDK date/time datatypes. But while its value objects work well for intended usage, they are not designed to be serializable as POJOs (for good reason): instead, custom handlers are needed.
This means that someone has to add support for reading and writing values of these types: in Jackson terms, we need custom `JsonSerializer`/`JsonDeserializer` implementations.

This in itself is not a problem: however, who should write such integration code? Obvious candidates would be:

* User that wants to use Jackson and Joda
* Maintainers of Jackson
* Maintainers of Joda
* Other developers with experience with both Jackson and Joda

Of these, most libraries have chosen to use some combination of the first two: some of the most widely used 3rd party libraries may be supported by data-binding library; but for majority users are expected to implement such integration code ("glue code") themselves.
While this works (as long as library allows use of custom handlers -- most do), it has obvious problems, including:

1. Users need to do extra work for which they may not have much experience (writing good serializers/deserializers can be surprisingly challenging)
2. Amount of work over all users is sizable, and most effort is wasted when there are hundreds of custom implementations
3. Inter-operability tends to suffer when actual JSON representations vary based on preferences and ideas of various implementors

To solve these problems it seems beneficial to have just one standard implementation of extensions.
At first it may seem natural that authors of Jackson would be on hook for adding support, but this hits immediate and obvious scalability problems: there are many, many more useful Java libraries than there is time by any individual (or small team) developer to write (and especially maintain) support for.
Besides, developers of the databinding library may not be in optimal position either: while they know the details of serialization, deserialization, they may not be experts in usage of the datatype library (in fact, not only would datatype library authors be experts; many of their users may be as well).

Our third choice seems bit more promising: 

-----

(Extensibility, Configurability, customizability -> datatype modules, JAX-RS provider)
