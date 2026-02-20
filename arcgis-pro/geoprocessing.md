# ArcGIS Pro: Geoprocessing Prompts

Prompts for running geoprocessing tools, ModelBuilder, batch processing, tool parameters, troubleshooting errors, and chaining tools.

---

### Prompt 1: Designing Geoprocessing Models for Reproducibility

```prompt
I'm running a complex spatial analysis in ArcGIS Pro that involves multiple steps: clipping datasets to a study area, projecting coordinates, merging feature classes, calculating spatial statistics, and generating output maps. Currently, I'm manually running each tool, which is error-prone and difficult to document. I want to build a reusable geoprocessing model using ModelBuilder.

Help me:
1. Design the model structure with appropriate inputs, processes, and outputs
2. Implement it in ModelBuilder with all necessary parameters
3. Add validation and error handling
4. Create user-friendly parameters that non-GIS staff can use
5. Document the model for future modifications
6. Package the model for sharing with colleagues

Provide detailed steps and best practices for creating robust, reusable models.
```

---

### Prompt 2: Batch Processing Large Datasets with Geoprocessing Tools

```prompt
I have 200 individual shapefiles (one per county) that need the same processing workflow: clipping to water-body extent, calculating area statistics, and merging results. Running each manually would take weeks. I need to automate this batch processing in ArcGIS Pro.

Show me:
1. How to set up batch processing using ModelBuilder
2. How to create a loop that processes all 200 files automatically
3. How to handle errors gracefully (skip problem files, log issues)
4. How to manage output naming and organization
5. Alternative approaches (Python, Model iteration vs. scripting)

Provide step-by-step instructions and sample code if using Python instead of ModelBuilder.
```

---

### Prompt 3: Debugging Geoprocessing Tool Errors

```prompt
I'm trying to run the "Intersect" tool in ArcGIS Pro on two feature classes to find overlapping parcels and zoning areas. The tool keeps failing with the error "Error 000622: Invalid parameter value for Feature Class". I've checked the data multiple times and it appears valid. The same code works on a different dataset.

Help me:
1. Interpret what this error actually means in the context of the Intersect tool
2. Provide a systematic debugging checklist specific to this tool
3. Show how to verify feature class properties, field names, and data types
4. Explain common parameter issues with the Intersect tool
5. Show how to test with simpler subsets of data to isolate the problem

Include how to read and interpret geoprocessing messages and logs.
```

---

### Prompt 4: Chaining Geoprocessing Tools for Complex Workflows

```prompt
I'm building a suitability analysis in ArcGIS Pro that requires chaining multiple tools: rasterizing vector data, performing map algebra (weighted overlay), reclassifying output, and generating output statistics. When I run tools individually, they work fine. But when I try to chain them together in ModelBuilder, the output of one tool doesn't properly feed into the next, and I get errors about data types or projections.

Teach me:
1. How to properly connect tool outputs to tool inputs in ModelBuilder
2. How to handle intermediate data types (vector to raster, raster to vector)
3. How to ensure consistent projections throughout the workflow
4. How to use variable names to track data between tools
5. How to add validation checks between tools

Also explain:
- When to write intermediate results to disk vs. keeping in memory
- Performance optimization strategies
- Common chaining mistakes and how to avoid them

Provide a sample workflow diagram and step-by-step instructions.
```

---

### Prompt 5: Creating Custom Geoprocessing Tool Parameters

```prompt
I've built a geoprocessing model in ModelBuilder that my non-GIS colleagues need to use, but it's confusing. The current workflow requires them to manually edit model parameters, choose from complex file paths, and understand spatial reference codes. I want to create a user-friendly interface with intuitive parameters that guide users to the correct inputs.

Show me how to:
1. Create meaningful parameter names and descriptions
2. Use parameter filters to guide users to appropriate datasets
3. Add validation rules to prevent invalid inputs
4. Create dropdown lists for predefined choices
5. Set up parameter dependencies (one parameter's options depend on another)
6. Add help text and examples
7. Use parameter types effectively (feature layer, raster, folder, etc.)

Provide step-by-step instructions for improving model usability in ModelBuilder.
```

---

### Prompt 6: Optimizing Geoprocessing Performance for Large Datasets

```prompt
I'm running geoprocessing tools on a very large dataset (100GB+ geodatabase with multiple feature classes). Some simple operations like Buffer or Intersect are taking hours to complete. I need to optimize this workflow to reduce processing time while maintaining accuracy.

Help me:
1. Identify performance bottlenecks in geoprocessing workflows
2. Strategies for breaking large datasets into manageable chunks
3. Using spatial indexes and attribute indexes to improve performance
4. Choosing the right environment settings (extent, cell size, coordinate system)
5. Parallelizing batch processing across cores
6. Whether to use Python scripting instead of ModelBuilder for better performance

Include:
- Specific ArcGIS Pro settings and parameters to adjust
- Code examples for Python-based optimization
- Benchmarking approaches to measure improvements
```

---

### Prompt 7: Managing Geoprocessing Tool Versions and Updates

```prompt
I built a critical geoprocessing model 2 years ago in ArcGIS Pro 2.9. Now I've upgraded to Pro 3.2, and some of the older tools and parameters in my model have changed or been deprecated. The model still runs but I'm concerned about compatibility and am unsure if I should update it.

Advise me on:
1. How to identify deprecated or changed tools in existing models
2. How to update models to use current best practices
3. Maintaining backward compatibility with older Pro versions
4. Testing models after upgrades to ensure correct output
5. Documenting model versions and changes

Also explain:
- When to rebuild vs. when to simply re-save a model
- How to maintain a library of models across different Pro versions
- Where to find migration guides for tool changes
```

---

### Prompt 8: Creating Reproducible Geoprocessing Workflows with Python

```prompt
I need to create a geoprocessing workflow that's more powerful and flexible than what ModelBuilder offers. I want to process 500 shapefiles, apply complex conditional logic based on their attributes, generate dynamic outputs, and maintain full reproducibility for auditing purposes. Python with ArcPy seems like the right choice, but I'm not an experienced programmer.

Help me structure a Python script that:
1. Lists and iterates through all input files
2. Applies conditional logic based on file attributes
3. Runs geoprocessing tools with appropriate parameters
4. Handles errors gracefully with informative logging
5. Generates consistent, well-named outputs
6. Documents the processing steps and parameters used
7. Runs within ArcGIS Pro's Python environment

Provide a well-commented code template with explanations of each section and best practices for error handling, logging, and documentation.
```

