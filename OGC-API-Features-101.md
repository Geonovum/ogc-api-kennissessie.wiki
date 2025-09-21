[**OGC API - Features**](https://ogcapi.ogc.org/features/) is the modern, standards-based successor to the classic OGC Web Feature Service (WFS). It provides a simple, RESTful interface for accessing, querying, and managing vector geospatial data over the web. Built on open web technologies such as HTTP, JSON, and OpenAPI, it makes feature data accessible in a developer-friendly way while ensuring interoperability across platforms and tools.  

At its core, **OGC API - Features** exposes *collections* of features through resource-oriented endpoints. Clients can:  
- retrieve metadata about available collections,  
- query individual features by identifier, or  
- filter subsets of data using spatial, temporal, and attribute filters.  

Responses are typically encoded in **GeoJSON**, though the specification allows for other encodings, making integration straightforward with modern web applications, cloud-native environments, and data science workflows.  

The specification is modular, with a **core** that defines fundamental functionality and **extensions** that add capabilities such as advanced filtering, sorting, and CRS support. This design allows implementers to adopt the level of functionality that best suits their use case—from lightweight data services to enterprise-scale deployments.  

For the FOSS4G community, **OGC API - Features** represents a shift toward APIs that align with mainstream web practices, making geospatial services easier to build, consume, and scale in open source ecosystems.

> AI generated blurb. Prompt: give me a 200 words description of OGC API Features for a technical audience at the FOSS4G meeting.

## OGC API Common

[**OGC API - Common**](https://ogcapi.ogc.org/common/) is the foundation of the new generation of OGC API standards. Instead of each API (Features, Coverages, Maps, Tiles, Records, etc.) defining its own way of handling core functions like landing pages, collection metadata, or conformance, OGC API - Common provides a **shared set of building blocks** .  

### Part 1 - Core

#### Key aspects
- **Landing page** – a consistent entry point for every OGC API, exposing links to capabilities, collections, and documentation.  
- **Conformance declaration** – a machine-readable statement of which OGC API parts and extensions are implemented.  
- **OpenAPI support** – standardized descriptions that can be used directly in developer tools.  

```js
// OGC API Common Part 1 - Core
router.get("/", getLandingPage);

// (OAPIF P1) Requirement 5 A: The server SHALL support the HTTP GET operation at the path /conformance
router.get("/conformance", getConformance);

// Every OGC Web API is expected to provide a definition that describes the capabilities of the
// server and which can be used by developers to understand the API, by software clients to connect
// to the server, or by development tools to support the implementation of servers and clients.
// Requirement 3 and Permission 1
router.get("/api", getAPI);
router.get("/api.:ext", getAPI);
```

📎 [View source on GitHub](https://github.com/Geonovum/ogc-api-kennissessie/blob/969f9111220723699bb0265ac1365f0b89f802fc/src/routes/ogcapiCommonCommonPart1Core.js#L23-L34)



### Part 2 - Collections Geospatial data

#### Key aspects
- **Collections** – a unified way to describe datasets (whether features, coverages, maps, or tiles) with metadata such as extent, CRS, and links.  

```js
// OGC API Common Part 2 - Collections

// (OAPIF P1) Requirement 11 A: The server SHALL support the HTTP GET operation at the path /collections.
// (OAPIC P2) Recommendation 1: An implementation of the /Collections Requirements Class SHOULD also
//            implement the Core Conformance Class defined in OGC API - Common Part 1.
// (OAPIC P2) Recommendation 2: An implementation of the /Collections Requirements Class SHOULD also
//            implement the Landing Page Conformance Class defined in OGC API - Common Part 1.
// (OAPIC P2) Requirement 2A. The API SHALL support the HTTP GET operation at the path /collections
router.get("/collections", getCollections);
```

📎 [View source on GitHub](https://github.com/Geonovum/ogc-api-kennissessie/blob/969f9111220723699bb0265ac1365f0b89f802fc/src/routes/ogcapiCommonCommonPart2Collections.js#L17-L25)


This modular approach ensures that different OGC APIs look and behave consistently. For example, a client that knows how to interact with *collections* in **OGC API - Features** will recognize the same structure in **OGC API - Coverages** or **OGC API - Maps**.  

In short, **OGC API - Common** is the **glue** that makes the OGC API family coherent, discoverable, and interoperable—helping both implementers and users integrate geospatial APIs seamlessly.

## OGC API Features

https://github.com/Geonovum/ogc-api-kennissessie/blob/969f9111220723699bb0265ac1365f0b89f802fc/src/routes/ogcapiFeaturesPart1.js#L26