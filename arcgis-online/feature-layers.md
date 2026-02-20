# ArcGIS Online: Feature Layers Prompts

Prompts for publishing feature layers, configuring editing, filtering/querying, joining, attaching files, and field configuration.

---

### Prompt 1: Publishing and Configuring Feature Layers for Editing

```prompt
I'm publishing a feature class of service requests (potholes, streetlight outages, tree damage) to ArcGIS Online. My field crews will use mobile apps to locate problems, add photos, and update status as they fix issues. I need to publish this as an editable feature layer where field crews can add new requests and update existing ones, while maintaining data quality and preventing accidental deletions.

Walk me through:
1. Publishing a feature layer from ArcGIS Pro to ArcGIS Online
2. Enabling and configuring editing (add/update/delete permissions)
3. Restricting editing to specific roles or users
4. Setting field editing permissions (which fields can be edited in the field)
5. Configuring attachment support for photos/documents
6. Setting up versioning if needed for rollback capability
7. Defining domain constraints to prevent invalid data
8. Testing editing workflows in mobile apps before full deployment

Provide step-by-step ArcGIS Online and ArcGIS Pro instructions.
```

---

### Prompt 2: Configuring Smart Fields and Editing Workflows

```prompt
I've published a feature layer for infrastructure maintenance requests, but field crews are entering inconsistent data in the "Status" field (sometimes "in-progress", sometimes "In Progress", sometimes "inprogress"), making it hard to query and analyze. I want to enforce data quality by restricting choices to a predefined list and automating field calculations where possible.

Help me:
1. Creating domains (dropdown lists) for consistency in fields like Status
2. Using subtypes to group related features with different default values
3. Setting up automatic calculations (e.g., Date Completed = today's date)
4. Creating required fields (cannot save without data)
5. Setting default values to speed up data entry
6. Validation rules to prevent invalid combinations
7. Limiting field visibility based on user role
8. Testing configurations with different user types

Provide step-by-step ArcGIS Online feature layer configuration instructions.
```

---

### Prompt 3: Publishing and Managing Attachments with Feature Layers

```prompt
My organization is documenting building conditions by attaching photos, inspection reports (PDF), and drawings to building feature records. Users need to upload these attachments through mobile apps and web interfaces, and later retrieve them for reports. I need to set up feature layers with proper attachment support, including file size limits and organization.

Guide me through:
1. Enabling attachments on a feature layer in ArcGIS Online
2. Configuring attachment settings (file types, size limits)
3. Organizing attachments (naming conventions, folder structure)
4. Uploading attachments through web and mobile interfaces
5. Retrieving and downloading attachments for analysis
6. Managing attachment storage and cleanup
7. Securing sensitive attachments (controlling who can view)
8. Troubleshooting attachment sync issues with offline apps

Provide ArcGIS Online interface instructions and best practices.
```

---

### Prompt 4: Creating Meaningful Field Names and Alias for Web Use

```prompt
I've published a feature layer with database field names (INSP_DATE, STRUCT_TYPE, CONDITION_RATING) that are cryptic to non-GIS users. When the public accesses the layer through a web app, they see these technical names instead of user-friendly labels. I want to maintain the database field names but show meaningful aliases in web interfaces.

Show me how to:
1. Creating field aliases in ArcGIS Pro before publishing
2. Using meaningful terminology for non-technical users
3. Adding field descriptions/documentation visible in pop-ups
4. Formatting fields for display (dates, numbers, currency)
5. Hiding unnecessary technical fields from web users
6. Testing field clarity with actual end users
7. Updating aliases after publishing if needed

Provide step-by-step ArcGIS Pro and ArcGIS Online instructions.
```

---

### Prompt 5: Filtering and Querying Feature Layers in Web Maps

```prompt
I've published a comprehensive feature layer with 100,000 parcels and many attributes (owner name, property use, assessed value, zoning, last sale date). Users want to query the layer to find specific parcels: "residential parcels worth more than $500,000," "parcels in commercial zones," "parcels sold in the last 12 months." Currently, all 100,000 parcels are visible, making queries slow and results difficult to interpret.

Help me:
1. Creating definition queries to show/hide features based on attributes
2. Building user-friendly filters for non-GIS users
3. Combining multiple filter criteria
4. Performance optimization for large feature layers with many queries
5. Using SQL WHERE clauses for complex queries
6. Creating saved queries for common searches
7. Real-time vs. cached queries and when to use each
8. Mobile performance implications of filtering

Provide SQL examples, ArcGIS Online instructions, and performance best practices.
```

---

### Prompt 6: Joining Feature Layers with Related Tables

```prompt
I have two feature layers in ArcGIS Online: one with parcel boundaries (200,000 parcels) and one published from a spreadsheet with property assessment data (assessment values, property conditions, owner contact info). I want to join these layers so that when users click a parcel, they see both the spatial data and assessment information. The assessment data updates quarterly and comes from different source systems.

Walk me through:
1. Setting up relationships in ArcGIS Pro before publishing
2. Creating related records in ArcGIS Online feature layers
3. One-to-one vs. one-to-many relationships
4. Displaying related data in web map pop-ups
5. Handling updated assessment data (re-publishing the table)
6. Querying across related tables
7. Performance implications of large related tables
8. Troubleshooting relationship issues

Provide step-by-step instructions for ArcGIS Pro and ArcGIS Online.
```

---

### Prompt 7: Managing Feature Layer Permissions and Access Control

```prompt
I've published a feature layer with sensitive information (building locations of critical infrastructure like water treatment plants, electrical substations). I need different access levels: city staff can view and edit, regional planners can view but not edit, and the public has no access. ArcGIS Online needs to enforce these permissions across all apps that use the layer.

Guide me through:
1. Setting up feature layer security in ArcGIS Online
2. Role-based access control (who can view/edit/delete)
3. Field-level security (hiding sensitive attributes from some users)
4. Row-level security (showing only relevant records to each user)
5. Sharing the layer with specific groups vs. public
6. Using authentication to control access
7. Audit trails and logging who accessed what
8. Updating permissions as staff roles change

Explain ArcGIS Online sharing model and provide step-by-step instructions.
```

---

### Prompt 8: Optimizing Feature Layer Performance for Large Datasets

```prompt
I've published a feature layer with 10 million property records to ArcGIS Online, but web maps and apps are loading very slowly, and queries take 30+ seconds. Users are frustrated with the performance. I need to optimize the layer without losing detail or functionality.

Help me identify and fix performance issues:
1. Feature layer size and when to split into multiple layers
2. Spatial indexing in the source database
3. Attribute indexing for frequently queried fields
4. Using tile cache layers for background visualization
5. Feature layer simplification (appropriate level of detail)
6. Query optimization (WHERE clauses, NOT queries)
7. Map extent and zoom level constraints
8. Load testing to identify bottlenecks
9. Alternative architectures (tile layers vs. feature layers for specific data)

Provide diagnostic steps, optimization techniques, and ArcGIS Online/database instructions.
```

