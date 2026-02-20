# ArcGIS Pro: Python & ArcPy Prompts

Prompts for ArcPy scripting, workflow automation, cursors, geometry objects, spatial references, and mapping libraries.

---

### Prompt 1: Creating a Reusable ArcPy Script for Batch Processing

```prompt
I need to create a Python script using ArcPy that processes 500 shapefiles automatically. Each shapefile needs to be: projected to State Plane coordinates (from WGS84), clipped to a study area boundary, and have area calculations added as a new field. The shapefiles are in different source directories, and output should go to a structured folder hierarchy.

Help me write a robust ArcPy script that:
1. Searches for all shapefiles in multiple source directories
2. Projects each to State Plane coordinates (EPSG code 2231)
3. Clips to a provided boundary feature class
4. Calculates area in square miles and adds to attribute table
5. Saves output with consistent naming
6. Logs progress and errors for troubleshooting
7. Handles exceptions gracefully (missing files, invalid geometries, etc.)
8. Includes clear documentation and comments

Provide complete code with explanations of key ArcPy methods and best practices.
```

---

### Prompt 2: Using Search and Update Cursors for Attribute Manipulation

```prompt
I have a feature class with 100,000 building records. The "Status" field has inconsistent values ("occupied", "Occupied", "OCCUPIED", "vacant", "VACANT", "Vacant"). I need to standardize these values to exactly "Occupied" or "Vacant" (capitalized). Additionally, I need to flag buildings where status is unknown (null values) for manual review.

Create an ArcPy script that:
1. Iterates through all records using SearchCursor and UpdateCursor
2. Standardizes status values using string methods and conditional logic
3. Identifies and counts null values
4. Updates the feature class with corrected values
5. Maintains referential integrity if relationships exist
6. Provides performance optimization for large datasets
7. Includes a rollback strategy if errors occur

Explain cursors, row tuples, and field indexing in ArcPy. Include error handling and performance considerations.
```

---

### Prompt 3: Working with Geometry Objects and Spatial Operations

```prompt
I'm analyzing the spatial relationship between two feature classes: utility poles and vegetation (trees). I need to find all trees within 15 feet of each pole (potential hazard) and calculate the distance for each pair. Current manual methods are too slow for the 50,000 poles and 200,000 trees in my dataset.

Write an ArcPy script that:
1. Creates geometry objects from feature classes
2. Efficiently finds trees within 15 feet of each pole
3. Calculates precise distances between each pair
4. Creates an output table linking poles to nearby trees with distance
5. Handles coordinate system transformations if needed
6. Optimizes performance for large datasets (consider spatial indexing)
7. Provides progress feedback for the user

Explain geometry objects, spatial relationships, and performance optimization in ArcPy.
```

---

### Prompt 4: Automating Map Creation and Layout Management with arcpy.mapping

```prompt
I need to create 50 similar maps in ArcGIS Pro automatically, one for each county in my study region. Each map should have the same layout template, symbology, and annotations, but show different data for each county (population density, economic activity, environmental conditions). Currently, I'm manually creating each map, which takes days. I want to automate this using ArcPy.

Create a Python script that:
1. Loads a map template (.aprx file) with base layers and layout
2. Iterates through county boundaries
3. Filters data to show only each county's data
4. Updates map extent to focus on each county
5. Regenerates the layout (title, statistics, symbology)
6. Exports each map to PDF with consistent naming
7. Logs the processing and any errors
8. Completes the entire batch in hours instead of days

Include explanations of arcpy.mp (mapping module) methods and how to structure the script for flexibility.
```

---

### Prompt 5: Managing Spatial References and Coordinate System Transformations

```prompt
I'm integrating data from multiple sources with different coordinate systems: some in WGS84 (EPSG:4326), some in State Plane feet, some in Web Mercator, and legacy data in an obsolete projection (NAD27). I need a Python script that identifies the coordinate system of each source, transforms all data to a consistent target system (NAD83 UTM Zone 11N), and validates the transformation results.

Write a comprehensive ArcPy script that:
1. Reads the spatial reference of any input feature class
2. Defines the target coordinate system programmatically
3. Handles on-the-fly transformation vs. permanent reprojection
4. Identifies and handles problematic projections (NAD27, etc.)
5. Validates transformation accuracy (check extent, measure distances)
6. Reports any data loss or distortion during transformation
7. Handles edge cases (geographic coordinates vs. projected, datum shifts)

Explain spatial reference objects, projection properties, and transformation best practices in ArcPy.
```

---

### Prompt 6: Creating Custom Python Tools for ArcGIS Pro

```prompt
I've written an ArcPy script that works well from the Python command line, but I want my non-programming colleagues to use it without touching code. I want to create a custom geoprocessing tool in ArcGIS Pro that wraps my Python script with a user-friendly interface where users can select input layers, specify parameters, and see results without writing code.

Guide me through:
1. Converting a standalone ArcPy script into a geoprocessing tool
2. Creating a toolbox in ArcGIS Pro
3. Defining tool parameters (input layers, numeric values, options)
4. Adding parameter validation and filters
5. Creating user-friendly parameter names and help text
6. Handling tool execution and error messaging
7. Testing the tool in ArcGIS Pro interface
8. Sharing the tool with colleagues

Provide a step-by-step example with complete code.
```

---

### Prompt 7: Error Handling and Logging in ArcPy Scripts

```prompt
I've created ArcPy scripts to automate critical GIS workflows, but they occasionally fail in production with cryptic error messages, and I have no record of what went wrong. When scripts fail mid-way through processing large datasets, there's no rollback, leaving the database in an inconsistent state. I need robust error handling and comprehensive logging for debugging and accountability.

Create a template ArcPy script that demonstrates:
1. Try-except blocks for different types of errors (geometry, file access, permissions)
2. Comprehensive logging to track script execution
3. Informative error messages that help with troubleshooting
4. Recovery strategies for non-fatal errors
5. Data validation before processing
6. Transaction management (commit/rollback for database changes)
7. Email notifications or logging to central system
8. Graceful cleanup of temporary files

Include a logging configuration, example error scenarios, and best practices for production scripts.
```

---

### Prompt 8: Optimizing ArcPy Performance for Large-Scale Processing

```prompt
I'm processing a very large geodatabase with 50+ feature classes and millions of records. My ArcPy script works correctly but takes 24+ hours to complete. I need to optimize performance to reduce processing time while maintaining accuracy. I'm willing to refactor my script significantly if needed.

Help me identify and fix performance bottlenecks:
1. Efficient cursor methods (da.SearchCursor vs. standard Cursor)
2. Avoiding unnecessary coordinate system transformations
3. Spatial indexing and selection optimization
4. Batch processing instead of row-by-row operations
5. Memory management (delete large objects, close cursors)
6. Use of geoprocessing tools vs. Python loops
7. Parallel processing strategies
8. Benchmarking and profiling code to identify slow sections

Provide code examples comparing slow vs. optimized approaches, and tools for measuring performance improvements.
```

