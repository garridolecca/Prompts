# ArcGIS Pro: Data Management Prompts

Prompts for importing/exporting data, geodatabase management, projections, table joins, schema design, versioning, and data repair.

---

### Prompt 1: Designing an Efficient Geodatabase for Enterprise Use

```prompt
I'm designing a geodatabase in ArcGIS Pro for a utility company that manages water infrastructure across multiple districts. The database will contain feature classes for pipes, valves, pump stations, and service areas, plus related tables for maintenance records and customer complaints. The data will be accessed by 50+ field technicians and office staff simultaneously. 

Help me design an efficient geodatabase schema by:
1. Recommending a logical structure for organizing feature classes and tables
2. Suggesting appropriate field types and domains for validation
3. Advising on relationships between feature classes and tables
4. Recommending versioning strategy to handle concurrent editing
5. Identifying appropriate spatial indexes and attribute indexes

Provide a step-by-step guide for implementing this in ArcGIS Pro, including recommended naming conventions and documentation approach.
```

---

### Prompt 2: Handling Coordinate System Transformations and Projections

```prompt
I have a dataset in ArcGIS Pro that includes:
- A base map layer in Web Mercator (EPSG:3857)
- Property boundaries in a local state plane coordinate system (NAD83, feet)
- Survey-grade GPS points in WGS84 lat/long (EPSG:4326)
- Historical data in an obsolete projection (NAD27)

I need to unify all these layers into a single consistent projection for analysis and mapping. Explain:
1. What projection would be best for this mixed-source data and why
2. How to reproject each layer in ArcGIS Pro (including the historical NAD27 data)
3. How to identify and fix projection-related accuracy issues
4. Best practices for avoiding future projection conflicts
5. How to define and save a custom coordinate system if needed

Include specific steps and tool locations in ArcGIS Pro.
```

---

### Prompt 3: Joining Large Tables and Managing Related Data

```prompt
I'm working with a feature class of 500,000 building footprints and need to join it with a CSV file containing 2 million building assessment records. Many buildings have multiple assessment records (one-to-many relationship). My current join attempt in ArcGIS Pro is slow and incomplete.

Help me:
1. Recommend the best approach: temporary join, relationship class, or alternative
2. Explain when to use each approach and the pros/cons
3. Provide step-by-step instructions for implementing the recommended approach
4. Address potential performance issues with large datasets
5. Show how to handle unmatched records and duplicates

Include tips for validating the join results and managing the joined data in queries and analysis.
```

---

### Prompt 4: Repairing Corrupted or Invalid Geodatabase Data

```prompt
I'm working with a geodatabase that has accumulated errors over time: some feature classes have invalid geometries, orphaned records in related tables, and domain violations. When I try to run geoprocessing tools, they're failing with cryptic error messages. I need to systematically identify and fix these data quality issues.

Walk me through:
1. Tools in ArcGIS Pro for diagnosing geodatabase corruption (Repair Geodatabase, Check Geometry, etc.)
2. How to identify and fix invalid geometries (self-intersecting polygons, null geometries, etc.)
3. How to clean up orphaned records and broken relationships
4. How to enforce and fix domain violations
5. Best practices for preventing future corruption

Provide specific tool parameters and a recommended workflow for large datasets.
```

---

### Prompt 5: Importing Data from Multiple Formats and Sources

```prompt
I need to consolidate geospatial data into ArcGIS Pro from various sources: shapefiles from GIS partners, a SQL Server database from IT, GeoJSON files from a web service, a spreadsheet with coordinates, and CAD drawings from the engineering team. Each source has different coordinate systems, units, and data quality issues.

Create a comprehensive workflow for:
1. Importing each data type into ArcGIS Pro (specific tools and steps for each format)
2. Handling coordinate system inconsistencies during import
3. Validating data quality after import
4. Consolidating all data into a unified geodatabase
5. Documenting the source, import date, and data lineage for each dataset

Include recommendations for automation using Python or ModelBuilder.
```

---

### Prompt 6: Exporting Geodatabase Data for External Use

```prompt
I maintain a production geodatabase in ArcGIS Pro with sensitive data (security infrastructure, water main locations). I need to export selected subsets of this data for distribution to partners, contractors, and the public, but with varying access levels and formats. Some need shapefiles, some need GeoJSON, some need GeoPackage.

Help me create a sustainable export workflow that:
1. Selects appropriate feature classes and fields for each audience (security review)
2. Exports to multiple formats (shapefiles, GeoJSON, GeoPackage, KML) simultaneously
3. Handles coordinate system projection for each export
4. Maintains consistent naming and structure for each export
5. Implements this efficiently (manual process, ModelBuilder, or Python automation)

Provide step-by-step instructions and code samples if automation is recommended.
```

---

### Prompt 7: Managing Geodatabase Versioning for Collaborative Editing

```prompt
My team of 8 GIS analysts needs to collaboratively edit a large production geodatabase while maintaining data integrity. We're currently experiencing conflicts from simultaneous edits, and it's difficult to track who changed what. I want to implement a proper versioning strategy in ArcGIS Pro to manage this.

Explain how to:
1. Set up and enable versioning on a geodatabase
2. Create named versions for different projects or teams
3. Reconcile and post versions to maintain a single "official" version
4. Resolve conflicts when edits overlap
5. Track edit history and accountability

Also explain:
- When to use versions vs. simple feature locking
- Best practices for version naming and maintenance
- How to archive old versions

Provide step-by-step instructions in ArcGIS Pro.
```

---

### Prompt 8: Automating Data Validation and Quality Assurance

```prompt
I'm receiving new data deliveries weekly from contractors. Each delivery includes multiple feature classes that need validation against business rules before they're added to the production database. Currently, I'm manually checking each dataset, which is error-prone and time-consuming. I want to automate this process in ArcGIS Pro.

Create a validation workflow that checks:
1. Correct coordinate system and spatial extent
2. Required fields are populated and match expected domains
3. Geometries are valid and topologically correct
4. Attribute values fall within expected ranges
5. No duplicate or near-duplicate features

For each check, provide:
- ArcGIS Pro tools or Python/ArcPy code to implement it
- How to log results and flag issues
- How to generate a quality assurance report
- Recommendations for automation (ModelBuilder vs. Python script)

Include a sample Python script outline.
```

