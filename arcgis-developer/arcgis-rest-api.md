# ArcGIS Developer: ArcGIS REST API Prompts

Prompts for REST queries, feature editing, token auth, service admin, and geometry operations.

---

### Prompt 1: Querying Feature Services with the REST API

```prompt
I have a feature service published from ArcGIS Server that contains parcel data. I want to query it from my web application to find parcels matching specific criteria: parcels in a certain area (spatial query), owned by specific person (attribute query), or within a certain price range. I'll use the ArcGIS REST API to make these queries.

Guide me through:
1. Understanding the Query operation of the REST API
2. Basic query syntax (WHERE clause)
3. Spatial queries (geometry parameter)
4. Returning specific fields
5. Sorting and ordering results
6. Pagination (limiting results)
7. Output formats (JSON, GeoJSON)
8. Error handling

Provide REST API query URL examples and response interpretation.
```

---

### Prompt 2: Editing Features Through the REST API

```prompt
I'm building an application where users can create and edit features in a service. A user might add a new problem report (location, description, photo), or update an existing report with a status change. I need to use the REST API's edit capabilities to manage this.

Help me:
1. Understanding the addFeatures, updateFeatures, and deleteFeatures operations
2. Feature geometry (creating feature locations)
3. Attribute values
4. Adding attachments with features
5. Error handling and validation
6. Transactional editing (all-or-nothing)
7. Conflict resolution
8. Audit trails (tracking who changed what)

Provide REST API editing code examples with error handling.
```

---

### Prompt 3: Token-Based Authentication for REST API Calls

```prompt
I have secured feature services that only authenticated users can access. My application needs to obtain a token from ArcGIS and include it in REST API requests. I want to understand token generation, refresh, and expiration.

Walk me through:
1. Token generation (login operation)
2. Token structure and claims
3. Token expiration and refresh
4. Storing tokens securely in your application
5. Including tokens in API requests
6. Error handling for expired tokens
7. Logout and token cleanup
8. Best practices for token management

Provide authentication code examples.
```

---

### Prompt 4: Administrative Operations on Feature Services

```prompt
I publish a feature service that my organization maintains, and I need programmatic control over the service: enabling/disabling editing, managing who can access it, viewing usage statistics, and managing field definitions. The REST API provides admin operations for this.

Guide me through:
1. Service admin endpoints and authentication
2. Modifying service configuration
3. Managing user permissions
4. Enabling/disabling capabilities (editing, query)
5. Viewing service statistics and logs
6. Field management (adding/removing fields)
7. Index management
8. Service restart and maintenance

Provide admin API examples and use cases.
```

---

### Prompt 5: Geocoding and Reverse Geocoding

```prompt
I want to integrate geocoding into my application: users enter an address, and the application finds the corresponding coordinates (geocoding), or users click a map and the application finds the address at that location (reverse geocoding). The ArcGIS REST API provides these services.

Help me:
1. Geocoding service endpoints
2. Single address geocoding
3. Batch geocoding (many addresses)
4. Address parsing
5. Reverse geocoding (coordinates to address)
6. Rooftop vs. street-level accuracy
7. Handling ambiguous or unmatched addresses
8. Performance and caching

Provide geocoding code examples and handling ambiguous results.
```

---

### Prompt 6: Geometric Operations and Spatial Analysis

```prompt
I need to perform geometric operations in my application: buffering (create area around point), intersecting features, clipping, and other spatial operations. Rather than downloading data and processing locally, I can use the REST API's geometry service.

Walk me through:
1. Geometry service operations
2. Buffer operation
3. Intersect operation
4. Clip operation
5. Convex hull and simplification
6. Distance calculations
7. Projection operations
8. Batch processing

Provide geometry operation examples and parameters.
```

---

### Prompt 7: Consuming ArcGIS Online Web Maps via REST API

```prompt
I want to access web maps published in ArcGIS Online through my custom application. I need to query the web map to find out what layers it contains, their symbology, and other properties, and then potentially recreate parts of it in my application.

Guide me through:
1. Web map REST endpoints
2. Getting web map properties
3. Extracting layer information
4. Symbology details
5. Pop-up definitions
6. Basemap configuration
7. Using web map data in custom applications
8. Performance optimization

Provide REST API examples for accessing web map properties.
```

---

### Prompt 8: Building a Custom API Integration

```prompt
I need to integrate ArcGIS data with a third-party system: my CRM system needs to see customer locations on a map, or my business intelligence system needs to query polygon layers for analytical purposes. I'm building an integration layer using REST APIs.

Help me:
1. Planning REST API integration
2. Error handling and retry logic
3. Rate limiting and performance
4. Caching strategies
5. Data transformation
6. Security considerations (tokens, HTTPS)
7. Monitoring and logging
8. Testing integration

Provide integration architecture guidance and code patterns.
```

