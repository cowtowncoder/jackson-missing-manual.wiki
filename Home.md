# Jackson: the Missing Reference Manual

## 1. [Intro](Chapter-Intro)

(Welcome to the Jungle)

This document (book, wiki page) tries to be the manual you always needed to learn how to make effective use of the tool set known as Jackson Data Processor (*). Due to sheer size of the tool set and problem space it can be used on, manual
will fall on wide-but-not-super-deep category: this is by design. I try to cover things in enough depth to get you started; and will try not to over-simplify concepts, but at some point it may be necessary dig in alternative documentation -- this is not The Exhaustive and Detailed Reference Manual.

* [Intro: Pre-requisites](Chapter-Intro-Prerequisites)
* [Intro: Reading JSON](Chapter-Intro-Read-JSON)
* [Intro: Writing JSON](Chapter-Intro-Write-JSON)
* [Intro: Handling Value Sequences](Chapter-Intro-Handling-Value-Sequences)
* [Intro: Converting Values](Chapter-Intro-ConvertValue)
* [Intro: Beyond JSON](Chapter-Intro-Beyond-JSON)

(*) nee "Jackson JSON parser"

## 2. Bit of Background

Jackson has been in active development since early 2007 (see http://www.cowtowncoder.com/blog/archives/2013/08/entry_479.html). Although you can use it without knowing anything about its history, some knowledge may help understand its conceptual layering, and relationship to other Java data processing standards (both historical that predate Jackson, and later additions that did not exist at the time Jackson started).
It may also be useful to know how various concepts have evolved over time as design and implementation have both grown organically from a much smaller core design.

* [Background: origins](Chapter-Background-Origins) (Start as streaming JSON parser, generator, similar to Stax for Java + XML; add tree model, databinding)
* [Background: extensibility](Chapter-Background-Extensibility) (Extensibility, Configurability, customizability -> datatype modules, JAX-RS provider)
* [Background: beyond JSON](Chapter-Background-Beyond-JSON) (Beyond JSON: dataformat modules)

## 3. Processing Models

Many JSON libraries offer just a single method of processing JSON content: for example, the original Java org.json reference implementation (https://github.com/stleary/JSON-java) only offers a tree representation, similar to
to Document Object Model (DOM) view of XML content. Other libraries expose expose JSON content by binding it to Java objects; and yet others offer streaming-only model, similar to SAX API used with XML.

The reason for different models is that they offer different trade-offs for convenience and performance, and some models work better for certain kinds of use cases. Since there are valid reasons for different models, Jackson offers multiple models that can be used independently (use one you prefer) but that also interoperate seamlessly: you can use any combination and transform between models.

More specifically, Jackson offers 3 major models:

* "Tree Model" in which all JSON values are represent as a tree of `JsonNode` node objects; nodes form a simple type hierarchy
* "Data-binding" in which incoming JSON is mapped to structurally matching Java Objects (standard JDK types, custom POJOS and any combination thereof)
    * Sometimes a variation that only binds to "natural" Java Objects (`List`s, `Map`s, `String`s, `Boolean`s, `Number`s and `null) is called "untyped data-binding". However internally there isn't much difference between this and "full" data-binding so we consider there to be just 3 "canonical" models.
* "Streaming" in which JSON is expressed as an ordered sequence of low-level JSON tokens (events)

* [Processing Model: Tree Model](Chapter-Processing-Models-Tree-Model)
* [Processing Model: Data-Binding (full)](Chapter-Processing-Models-Data-Binding)
* [Processing Model: Data-binding (simple)](Chapter-Processing-Models-Untyped-Binding)
* [Processing Model: Streaming](Chapter-Processing-Models-Streaming)

## 4. Main API Objects

### 4.1 Databinding: `ObjectMapper` and Friends

#### 4.1.1 ObjectMapper

- `PropertyNamingStrategy`?

#### 4.1.2 ObjectReader, related

- `MappingIterator`

#### 4.1.3 ObjectWriter, related

- `SequenceWriter`

#### 4.1.4 JavaType

- `TypeFactory`
- `TypeReference`

### 4.2 Streaming API: JsonFactory and Friends

#### 4.2.1 JsonFactory
#### 4.2.2 JsonParser
#### 4.2.3 JsonGenerator
#### 4.2.4 Delegates: JsonParserDelegate, JsonGeneratorDelegate
#### 4.2.5 FormatSchema
#### 4.2.6 PrettyPrinter
#### 4.2.7 JsonPointer

### 4.3 Context objects

#### 4.3.1 DeserializationContext

#### 4.3.2 SerializerProvider

#### 4.3.3 JsonStreamContext

Access to current type, parent context, current mapped value

#### 4.3.4 ObjectCodec

Barebones interface for callbacks to ObjectMapper, -Reader and -Writer

### 4.4 Misc other

- TokenBuffer for efficient buffering, used internally for buffering, conversions

## 5. Annotation-based Configuration

Mostly for databinding.

### 5.x Alternative `AnnotationIntrospector`s

### 5.x Mix-in annotations


## 6. Configuration: on/off Features

### 6.1 Data-binding features

#### 6.1.1 MapperFeature
#### 6.1.2 DeserializationFeature
#### 6.1.3 SerializationFeature

### 6.2 Streaming features

#### 6.2.1 JsonFactory.Feature
#### 6.2.2 JsonParser.Feature
#### 6.2.3 JsonGenerator.Feature
#### 6.2.4 FormatFeature

## 7. Configuration: Other

### 7.1 ObjectMapper configuration
### 7.2 ObjectReader configuration
### 7.3 ObjectWriter configuration
### 7.4 Configuration by Module
### 7.5 FormatSchema

- Forward ref to data formats

### 8. Advanced Features

#### 8.1 Polymorphic type handling

- Annotations (@JsonTypeInfo)
- Default typing

#### 8.2 Object identity handling (Cyclic data structures)


## 9. Custom Handlers

### 9.1 Databinding, common

- PropertyNamingStrategy (back-ref?)
- Mix-Ins
- Defaults:
   - InjectableValues
   - JsonInclude
   - DateFormat
   - TimeZone
   - Visibility

### 9.2 Deserialization

#### 9.2.1 Custom deserializers
#### 9.2.2 Value instantiators
#### 9.2.3 Value injections

### 9.3 Serialization

#### 9.3.1 Custom Serializers
#### 9.3.2 Value instantiators
#### 9.3.3 Filtering

### 9.4 Streaming parsing

NOTE: most configurable via ObjectMapper, ObjectReader

- FormatFeatures too

### 9.5 Streaming generation

NOTE: most configurable via ObjectMapper, ObjectWriter

- CharacterEscapes
- PrettyPrinter
- FormatFeatures too

### 9.6 Tree handling

- JsonNodeFactory
- Comparators?

### 10. Extensions

#### 10.1 Datatype modules

#### 10.2 Dataformat extensions

#### 10.3 JAX-RS providers

#### 10.4 JVM Language Support

- Scala, Kotlin

#### 10.5 Other extensions

- Afterburner, Mr. Bean, JAXB Annotations
