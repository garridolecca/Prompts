# ArcGIS Online: Web Maps Prompts

Prompts for creating and configuring web maps, pop-ups, layer visibility ranges, basemap selection, sharing, and layer ordering.

---

### Prompt 1: Publishing Data to a Web Map with Appropriate Styling

```prompt
I have a feature class in ArcGIS Pro showing 5,000 parks across a state with attributes: park name, acreage, amenities (playground, picnic, trail), and visitor count. I need to publish this to ArcGIS Online as a web map that my organization can share with the public and staff. The web map should have meaningful symbology that shows park size and visitor popularity, and it should load quickly without overwhelming users with information.

Guide me through:
1. Publishing the feature class from ArcGIS Pro to ArcGIS Online
2. Setting appropriate symbology for web viewing (size, transparency, colors)
3. Creating meaningful pop-ups that show park information
4. Choosing a basemap that complements the park data
5. Configuring layer visibility (toggle parks on/off)
6. Setting appropriate zoom/scale constraints
7. Sharing the map with specific ArcGIS Online groups or the public

Provide step-by-step instructions for both ArcGIS Pro and ArcGIS Online interfaces.
```

---

### Prompt 2: Designing Interactive Pop-ups for Better User Experience

```prompt
I've published a web map of restaurants in ArcGIS Online, but the pop-ups are showing all 20 fields of raw data, which overwhelms users. I want to create custom pop-ups that show only relevant information (name, address, phone, hours) in a clean, organized format. Some restaurants have photo attachments and ratings that I want to display prominently.

Help me:
1. Selecting which fields to show in pop-ups (hiding unnecessary fields)
2. Customizing pop-up titles and formatting
3. Reordering fields for logical flow
4. Creating formatted displays (addresses as clickable links, phone as callable)
5. Embedding photos and attachments in pop-ups
6. Using HTML/CSS to create rich pop-up designs (if advanced formatting needed)
7. Testing pop-ups on different devices (desktop, tablet, mobile)

Provide step-by-step ArcGIS Online interface instructions.
```

---

### Prompt 3: Configuring Layer Visibility Ranges for Multi-Scale Maps

```prompt
My web map combines detailed local data (parcel boundaries, buildings, street trees) with larger regional context (counties, major roads, utilities). When users zoom in, all 15 layers are visible at once, making the map cluttered and slow to load. When zoomed out, small features become unreadable. I want each layer to appear only at appropriate zoom levels for optimal viewing.

Walk me through:
1. Understanding zoom levels and scales in web maps
2. Setting visibility ranges for each layer (visible only between zoom levels X-Y)
3. Creating a hierarchy of detail (generalized data at small scales, detailed at large scales)
4. Testing layer visibility at different zoom levels
5. Balancing user experience (always something useful visible) with clarity
6. Performance optimization (fewer layers visible at once = faster loading)

Provide specific zoom level ranges and step-by-step ArcGIS Online instructions.
```

---

### Prompt 4: Choosing and Switching Basemaps Effectively

```prompt
I have a web map for urban planning with various thematic layers (zoning, infrastructure, demographics) that need to be analyzed against underlying geography. The current basemap (road map) makes it hard to see terrain and environmental features. I want to provide users with basemap options so they can choose what works best for their analysis (street map, satellite imagery, terrain, etc.).

Show me:
1. Available basemaps in ArcGIS Online and their use cases
2. Basemap options that work well for planning applications
3. Enabling basemap switching in the web map interface
4. Licensing considerations for different basemaps (satellite imagery requires credits)
5. Creating a custom basemap if standard options don't match your needs
6. Performance implications of different basemaps
7. Mobile compatibility of basemap options

Provide recommendations for urban planning and instructions for implementation.
```

---

### Prompt 5: Organizing Layers and Creating Meaningful Layer Groups

```prompt
My web map has 30 layers covering different aspects of city management: zoning, utilities (water, sewer, electric), transportation, parks, and demographics. Finding a specific layer in the layer list is confusing. I want to organize these into logical groups (Infrastructure, Planning, Recreation, etc.) so users can navigate more easily and toggle related layers together.

Help me:
1. Creating layer groups in ArcGIS Online
2. Nesting groups within groups for hierarchical organization
3. Deciding on logical grouping based on user workflows
4. Using meaningful icons to differentiate layer types
5. Setting default visibility for groups (what's on by default)
6. Documenting what each layer shows and why
7. Testing with typical users to ensure logical organization

Provide ArcGIS Online interface instructions and organizational best practices.
```

---

### Prompt 6: Setting Up Feature Layer Queries and Filtering

```prompt
I've published a web map with detailed building data (10,000 buildings with attributes: use type, year built, condition rating, ownership). Users want to filter to specific subsets: "all public buildings," "residential buildings built before 1950," "buildings in poor condition." Currently, they see all buildings and can't easily focus on what matters to them.

Walk me through:
1. Creating saved queries that filter to specific subsets
2. Configurable filters that users can adjust themselves
3. Using feature layer queries for common analyses
4. Combining multiple criteria (building type AND year built AND condition)
5. Saving queries for reuse
6. Providing predefined filter options for non-technical users
7. Performance implications of complex queries on large datasets

Provide step-by-step ArcGIS Online instructions with examples.
```

---

### Prompt 7: Sharing Web Maps Securely with Different Audiences

```prompt
I've created several web maps for different teams in my organization: one for city planning (public), one for utilities (internal only), one for executive staff (high-level summary). I need to share each map with the right audience—some maps go public, some stay internal, some are shared with specific groups. Each map may have different edit capabilities.

Guide me through:
1. Sharing options in ArcGIS Online (public, organization, groups, individuals)
2. Creating and managing groups for different audiences
3. Licensing and credit implications of sharing
4. Setting different capabilities for different audiences (view only vs. edit)
5. Sharing maps with external partners or the public
6. Using ArcGIS Online roles to manage permissions
7. Revoking access when it's no longer needed

Explain each sharing option, use cases, and ArcGIS Online steps.
```

---

### Prompt 8: Creating Web Map Templates for Repeated Use

```prompt
My organization publishes web maps on similar topics (air quality, traffic, water quality) multiple times per year with updated data. Each map has the same structure: base layers, thematic data, pop-ups, and layout. Currently, I'm recreating the entire map each time, which is time-consuming and error-prone. I want a template that I can reuse by just swapping in new data.

Show me how to:
1. Create a web map template with base layers and standard configuration
2. Publishing updated data to the map without recreating it
3. Swapping feature layers while maintaining symbology and pop-ups
4. Automating recurring map updates if possible
5. Versioning map templates as requirements evolve
6. Documenting the template for other team members
7. Creating a process for consistent map creation across your organization

Provide ArcGIS Online instructions and workflow recommendations.
```

