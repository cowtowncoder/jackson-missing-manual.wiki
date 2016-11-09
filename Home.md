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

Jackson has been in active development since early 2007 (see http://www.cowtowncoder.com/blog/archives/2013/08/entry_479.html). Although you can use it without knowing anything about its history, some knowledge may help understand its conceptual layering, and relationship to other Java data processing standards. It can also be useful to know how various concepts have evolved over time.

* [Background: origins](Background-Origins) (Start as streaming JSON parser, generator, similar to Stax for Java + XML; add tree model, databinding)
* [Background: extensibility](Background-Extensibility) (Extensibility, Configurability, customizability -> datatype modules, JAX-RS provider)
* [Background: beyond JSON](Background-Beyond-JSON) (Beyond JSON: dataformat modules)

## 3. Processing Models

One fundamental concept with Jackson is its ability to expose JSON content using different models:

* At lowest level a stream (ordered sequence) of tokens, without construction of separate value objects
* Above streaming level as one of 3 alternate object model views:
    * As JSON Tree
    * As arbitrary POJOs
    * As simple "untyped" JDK Objects (Lists, Maps, wrappers)

### 3.1 Tree Model (JsonNode)

### 3.2 POJOs (data-binding / mapping)

### 3.3 Streaming

### 3.4 "Untyped" Java objects (Lists, Maps)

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
