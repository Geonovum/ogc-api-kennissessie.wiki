[**OGC API - Features**](https://ogcapi.ogc.org/features/) is the modern, standards-based successor to the classic OGC Web Feature Service (WFS). It provides a simple, RESTful interface for accessing, querying, and managing vector geospatial data over the web. Built on open web technologies such as HTTP, JSON, and OpenAPI, it makes feature data accessible in a developer-friendly way while ensuring interoperability across platforms and tools.  

At its core, **OGC API - Features** exposes *collections* of features through resource-oriented endpoints. Clients can:  
- retrieve metadata about available collections,  
- query individual features by identifier, or  
- filter subsets of data using spatial, temporal, and attribute filters.  

Responses are typically encoded in **GeoJSON**, though the specification allows for other encodings, making integration straightforward with modern web applications, cloud-native environments, and data science workflows.  

The specification is modular, with a **core** that defines fundamental functionality and **extensions** that add capabilities such as advanced filtering, sorting, and CRS support. This design allows implementers to adopt the level of functionality that best suits their use case—from lightweight data services to enterprise-scale deployments.  

For the FOSS4G community, **OGC API - Features** represents a shift toward APIs that align with mainstream web practices, making geospatial services easier to build, consume, and scale in open source ecosystems.

> AI generated blurb. Prompt: give me a 200 words description of OGC API Features for a technical audience at the FOSS4G meeting.

## OGC API Features

#### Key aspects
- **Collection** – A collection of datasets.  
- **Items** – All items (records) of 1 dataset.  
- **Feature** – a single feature/item of the items.  

```js
// The server SHALL support the HTTP GET operation at the path /collections/{collectionId}.
router.get("/collections/:collectionId", getCollection);

// For every feature collection identified in the feature collections response (path /collections),
// the server SHALL support the HTTP GET operation at the path /collections/{collectionId}/items.
router.get("/collections/:collectionId/items", getItems);

// For every feature in a feature collection (path /collections/{collectionId}),
// the server SHALL support the HTTP GET operation at the path /collections/{collectionId}/items/{featureId}.
router.get("/collections/:collectionId/items/:featureId", getFeature);
```

📎 [View source on GitHub](https://github.com/Geonovum/ogc-api-kennissessie/blob/969f9111220723699bb0265ac1365f0b89f802fc/src/routes/ogcapiFeaturesPart1.js#L26-L35)
