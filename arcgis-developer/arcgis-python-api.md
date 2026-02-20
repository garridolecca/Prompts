# ArcGIS Developer: ArcGIS Python API Prompts

Prompts for GIS object, content management, spatial dataframes, analysis, and cloning items.

---

### Prompt 1: Getting Started with the ArcGIS Python API

```prompt
I'm beginning to use the ArcGIS Python API for geospatial automation. I want to learn the basics: connecting to ArcGIS Online, accessing content, querying feature layers, and understanding the core GIS object. This is my first time using the Python API.

Guide me through:
1. Installing the ArcGIS Python API
2. Authentication (connecting to ArcGIS Online or Enterprise)
3. Understanding the GIS object
4. Accessing items (maps, layers, apps)
5. Basic querying of feature layers
6. Working with spatial dataframes
7. Simple scripting patterns
8. Debugging and error handling

Provide complete code examples with explanations.
```

---

### Prompt 2: Querying and Analyzing Feature Data with Spatial Dataframes

```prompt
I have a large feature layer with property data (10+ million records) that I want to analyze: statistical summaries, filtering subsets, and spatial operations. The ArcGIS Python API's spatial dataframes make this accessible using Python and pandas.

Help me:
1. Loading feature layers into spatial dataframes
2. Filtering and subsetting data (WHERE clauses)
3. Statistical operations (groupby, aggregation)
4. Spatial operations (buffer, clip, intersect)
5. Merging and joining dataframes
6. Exporting results
7. Performance optimization for large datasets
8. Integration with pandas and other libraries

Provide code examples for data analysis workflows.
```

---

### Prompt 3: Automating Content Management in ArcGIS Online

```prompt
I'm managing a large ArcGIS Online organization with hundreds of items (maps, layers, apps). I want to automate content management tasks: organizing items into groups, updating descriptions and tags, sharing items with specific teams, and cleaning up outdated content. The Python API enables programmatic content management.

Walk me through:
1. Listing and searching items
2. Updating item properties (title, description, tags)
3. Creating and managing groups
4. Adding items to groups
5. Sharing and permissions management
6. Batch operations on multiple items
7. Content governance workflows
8. Cleanup and archival

Provide code examples for content management automation.
```

---

### Prompt 4: Publishing Data Layers and Web Maps Programmatically

```prompt
I'm receiving updated data weekly that needs to be published as web layers and maps in ArcGIS Online. Currently, this is manual and time-consuming. I want to automate publishing: upload data, create a feature layer, configure it, create a web map using the layer, and share it—all through Python scripting.

Guide me through:
1. Uploading data (CSV, shapefile, file geodatabase)
2. Publishing feature layers
3. Configuring published layers (fields, symbology)
4. Creating web maps programmatically
5. Configuring web map properties
6. Sharing maps and layers
7. Error handling and logging
8. Scheduling scripts for recurring publishes

Provide complete publishing automation example.
```

---

### Prompt 5: Cloning and Duplicating Items Across Environments

```prompt
I'm setting up a test environment for ArcGIS Online and want to clone items from production (maps, layers, feature layers, applications) to test without affecting production. The Python API allows cloning items with their configuration and data.

Help me:
1. Understanding item cloning capabilities
2. Cloning maps and their associated layers
3. Cloning feature layers (with data or schema only)
4. Cloning applications
5. Handling dependencies (what layers does a map depend on)
6. Updating references after cloning
7. Selective cloning (some items, not everything)
8. Bulk cloning operations

Provide cloning code examples for common scenarios.
```

---

### Prompt 6: Performing Spatial Analysis with the Python API

```prompt
I want to perform spatial analysis on features: determine which parcels are within a flood zone, find schools near residential properties, or calculate market areas based on travel distance. The ArcGIS Python API includes spatial analysis tools.

Walk me through:
1. Available analysis tools
2. Buffer analysis
3. Overlay analysis (intersect, union, erase)
4. Proximity analysis
5. Summarize within tool
6. Enrichment data
7. Hot spot analysis
8. Chaining analysis operations

Provide analysis code examples and interpretation guidance.
```

---

### Prompt 7: Batch Processing and Automation Workflows

```prompt
I have 500 source files that need to be processed: imported into a consistent format, validated, analyzed, and published as web layers. The Python API enables batch processing to handle this at scale without manual intervention.

Guide me through:
1. Automating imports from various sources
2. Data validation and cleaning
3. Batch feature analysis
4. Creating output batches
5. Publishing results
6. Error handling and retry logic
7. Monitoring and logging progress
8. Scheduling recurring batch jobs

Provide batch processing code patterns.
```

---

### Prompt 8: Administering ArcGIS Online with Python Scripts

```prompt
I need programmatic control over my ArcGIS Online organization: creating users, assigning licenses, managing groups, controlling sharing, and generating usage reports. The Python API provides admin capabilities for automation.

Help me:
1. User management (create, delete, update roles)
2. License assignment
3. Group management and membership
4. Sharing and permission management
5. Security and authentication settings
6. Usage analytics and reporting
7. Bulk operations
8. Automation and scheduling

Provide admin scripting examples and best practices.
```

