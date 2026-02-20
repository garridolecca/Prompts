# ArcGIS Pro: Cartography & Symbology Prompts

Prompts for symbology selection, labeling strategies, map series, layout design, color theory, legend design, and visual hierarchy.

---

### Prompt 1: Choosing Appropriate Symbology for Data Communication

```prompt
I'm creating a thematic map in ArcGIS Pro showing housing prices across a city. My dataset contains 50,000 parcels with property values ranging from $50,000 to $5,000,000. The map will be used in a public presentation for both GIS professionals and community members with no GIS background. I need to choose a symbology method that clearly communicates the spatial patterns without overwhelming viewers.

Guide me through:
1. Appropriate classification methods for this continuous data (natural breaks, quantile, equal interval, custom breaks)
2. Advantages and disadvantages of each method for your audience
3. Choosing an effective color scheme (sequential, diverging, or categorical)
4. Color accessibility considerations for color-blind viewers
5. Creating a legend that's clear and interpretable

Recommend a specific approach with rationale, and explain how to implement it in ArcGIS Pro's symbology interface.
```

---

### Prompt 2: Designing Effective Multi-Layer Symbology and Visual Hierarchy

```prompt
My map in ArcGIS Pro has 15 layers: administrative boundaries, transportation networks, utilities, parks, buildings, water features, and several thematic layers (zoning, demographic data, environmental hazards). When all layers are visible, the map is overwhelming and difficult to read. I need to establish a clear visual hierarchy that guides viewers to the most important information while allowing access to supporting details.

Help me:
1. Determine which layers are primary, secondary, and background
2. Use color, transparency, size, and line weight to establish hierarchy
3. Create layer visibility ranges so details appear only at appropriate zoom levels
4. Design symbology that works at different scales
5. Test map readability and gather feedback
6. Implement this systematically in ArcGIS Pro

Provide specific styling recommendations and explain the design principles behind them.
```

---

### Prompt 3: Creating Dynamic Labels that Don't Overlap

```prompt
I'm labeling a map of county boundaries and city locations in ArcGIS Pro. I have labels for 100+ features, and they're overlapping significantly, making the map difficult to read. I've tried increasing label size for emphasis, but this makes the problem worse. I need a strategy for clear, non-overlapping labels.

Show me:
1. Label placement strategies in ArcGIS Pro (position priorities, placement options)
2. Use of leader lines to point to features
3. Handling label conflicts automatically vs. manually
4. Adjusting label properties (size, font, color) to improve readability
5. Using annotation features for fine-grained control
6. Text symbol formatting (halo, shadow) to improve contrast

Walk me through the ArcGIS Pro interface and best practices for this scenario.
```

---

### Prompt 4: Designing a Multi-Page Map Series for Regional Analysis

```prompt
I'm creating a series of 20 detailed maps, one for each county in my study region, each showing local infrastructure, zoning, and development patterns. I need these maps to be consistent in layout, style, and legend, but each map should focus on a different geographic area. Currently, I'm recreating each map manually, which is tedious and error-prone.

Teach me how to:
1. Set up a map series template in ArcGIS Pro
2. Create a grid or index layer to define map extents
3. Use map series functionality to automatically generate all 20 maps
4. Maintain consistent layout, scale, and symbology across all maps
5. Handle special cases (some counties need different scale or additional detail)
6. Export all 20 maps efficiently

Provide step-by-step instructions for setting up and executing a map series in ArcGIS Pro.
```

---

### Prompt 5: Creating Publication-Quality Map Layouts

```prompt
I need to create a professional map for a report that will be printed in both color and grayscale. The map must include title, legend, north arrow, scale bar, data source attribution, and a small locator map. The layout should work at multiple page sizes (letter, legal, tabloid) and look polished for executive-level presentation.

Walk me through:
1. Setting up a layout template in ArcGIS Pro that's scalable
2. Positioning and sizing map frame, legend, and other elements
3. Creating a legend that's clear and doesn't take up too much space
4. Adding professional annotations (title, subtitle, source, date)
5. Creating a locator/inset map that provides geographic context
6. Testing the layout at different page sizes
7. Exporting for both digital (PDF) and print use
8. Ensuring the map is readable in grayscale

Provide specific design recommendations and step-by-step ArcGIS Pro instructions.
```

---

### Prompt 6: Choosing and Applying Color Ramps Effectively

```prompt
I'm creating a heatmap of population density in ArcGIS Pro using a continuous raster dataset. The default color ramp isn't effective for my audience—the high-value areas blend together, and the color scheme doesn't match my organization's brand. I want to create a custom color ramp that's both scientifically appropriate and visually appealing.

Show me:
1. How to evaluate the effectiveness of different color ramps
2. Creating a custom color ramp in ArcGIS Pro
3. Color theory principles for data visualization (sequential, diverging, categorical)
4. Ensuring color accessibility (colorblind-friendly)
5. Testing color effectiveness with your intended audience
6. Applying the same color ramp to multiple maps for consistency

Include guidance on:
- Online resources for color scheme selection (ColorBrewer, etc.)
- How to import custom color palettes
- Best practices for different data types
```

---

### Prompt 7: Designing Effective Legends for Complex Maps

```prompt
My ArcGIS Pro map has multiple layers with different symbology types: polygon classes, point symbols of varying sizes, line styles with different weights, and raster data with a continuous color ramp. The default legend is cluttered and includes unnecessary information, making it hard for viewers to understand what they're seeing.

Guide me through:
1. Organizing legend items logically (related items together)
2. Removing unnecessary entries (background layers, repeated information)
3. Customizing legend labels to be clear and meaningful
4. Using visual hierarchy within the legend (size, color emphasis)
5. Formatting the legend for different output sizes (web vs. print)
6. Creating a text legend if the visual legend becomes too complex
7. Adding legend explanations for complex symbology

Provide step-by-step ArcGIS Pro instructions and design best practices.
```

---

### Prompt 8: Adapting Maps for Different Output Formats and Audiences

```prompt
I've created a detailed analysis map in ArcGIS Pro that needs to work in multiple contexts: as an interactive web map for GIS professionals, as a PDF report for executives, as an image for a presentation, and as a printed poster. Each format has different requirements for resolution, color space, layer visibility, and design.

Help me:
1. Manage multiple map views within the same ArcGIS Pro project
2. Adjust symbology and labels for different purposes (web vs. print)
3. Creating simplified versions for non-technical audiences
4. Optimizing resolution and file size for different formats
5. Managing layer visibility for different audiences
6. Exporting to the appropriate format for each use case

Provide a workflow for efficiently creating and managing multiple versions of the same map without duplicating effort, and explain the specific export settings for each format.
```

