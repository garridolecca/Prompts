# ArcGIS Pro: Spatial Analysis Prompts

Prompts for overlay analysis, proximity analysis, network analysis, raster analysis, hot spot analysis, and suitability modeling.

---

### Prompt 1: Performing Overlay Analysis for Multi-Criteria Decisions

```prompt
I'm helping a city plan new park locations. I have layers for: existing parks (to avoid duplication), low-income neighborhoods (priority areas), steep slopes (avoid cost overruns), environmental sensitive areas (protected), and land-use zoning (only public/vacant land). I need to find locations that meet multiple criteria simultaneously: accessible to underserved areas, buildable, environmentally suitable, and legally zoned appropriately.

Walk me through:
1. Preparing each layer for overlay analysis in ArcGIS Pro
2. Converting vector and raster layers to a common format (raster recommended)
3. Weighting different criteria by importance (multi-criteria analysis)
4. Running an overlay analysis that combines all criteria
5. Identifying suitable locations that meet all requirements
6. Handling criteria that conflict or have different priority levels
7. Sensitivity analysis (what if we change the weights?)

Include specific tools (Raster Calculator, Weighted Overlay, etc.) and step-by-step instructions.
```

---

### Prompt 2: Proximity Analysis and Service Area Mapping

```prompt
I work for a healthcare system and need to analyze service accessibility for three hospitals in a metropolitan area. I want to create service areas showing what population is within 5, 10, and 15 minutes of each hospital using actual street networks (not straight-line distance). I also want to identify areas with poor service coverage and see what populations are served by each hospital.

Show me how to:
1. Use network analysis in ArcGIS Pro for realistic travel times
2. Create service areas based on driving time (not just distance)
3. Overlay service areas with population data to estimate served population
4. Identify coverage gaps
5. Analyze which areas are served by multiple hospitals
6. Consider barriers (highways, rivers) that affect accessibility

Explain the Network Analyst tools, their parameters, and how to interpret results for decision-making.
```

---

### Prompt 3: Hot Spot Analysis and Spatial Clustering

```prompt
I'm analyzing crime patterns in a city and want to identify spatial clusters—areas where crimes are significantly more concentrated than random. I have point data for 50,000 crime incidents over 5 years with locations and crime types. Current maps show dots everywhere, making patterns hard to see. I need a statistical method to identify significant hot spots.

Guide me through:
1. Hot Spot Analysis (Getis-Ord Gi*) in ArcGIS Pro
2. Choosing appropriate distance bands for analysis
3. Understanding statistical significance (z-scores, p-values)
4. Distinguishing hot spots (high-value clusters) from cold spots (low-value clusters)
5. Analyzing different crime types separately vs. together
6. Temporal analysis (are hot spots stable or shifting over time?)
7. Using results for resource allocation decisions

Provide step-by-step instructions and explain how to interpret the output.
```

---

### Prompt 4: Suitability Modeling for Land Use Planning

```prompt
I'm modeling suitable locations for solar farms in a region with constraints: adequate solar exposure, proximity to transmission lines (for grid connection), distance from residential areas (buffer), and feasible slope. I have raster data for solar irradiance, elevation, and vector data for transmission lines and residential areas. I need to produce a suitability map showing the most viable locations.

Walk me through a complete suitability modeling workflow:
1. Preparing and standardizing different input layers
2. Converting constraint data to raster format with consistent cell size
3. Reclassifying each layer to 0-10 suitability scores
4. Weighting different factors by importance (solar exposure 40%, distance to grid 30%, etc.)
5. Using Raster Calculator or Weighted Overlay to combine layers
6. Validating results against known suitable/unsuitable areas
7. Sensitivity analysis to test different weight scenarios
8. Presenting results with confidence levels

Include specific tool parameters and a step-by-step workflow.
```

---

### Prompt 5: Raster Analysis and Map Algebra

```prompt
I'm analyzing climate change impacts on vegetation using Landsat satellite data. I have multiple raster bands: red, near-infrared (NIR), and thermal data from satellite images taken in 2010 and 2024. I need to calculate vegetation indices (NDVI) to quantify vegetation change over time and identify areas of degradation or recovery.

Teach me:
1. Calculating the Normalized Difference Vegetation Index (NDVI) using Raster Calculator
2. Understanding which bands correspond to red and NIR wavelengths
3. Comparing NDVI between two time periods to measure change
4. Identifying significant vegetation loss vs. noise/natural variation
5. Masking results to focus on specific areas (exclude urban, water)
6. Validating results with ground-truth data
7. Visualizing change maps effectively

Provide the NDVI formula, step-by-step ArcGIS Pro instructions, and interpretation guidance.
```

---

### Prompt 6: Network Analysis for Routing and Facility Location

```prompt
I manage a delivery service and need to optimize routes for 20 delivery vehicles across a city. I have network data (streets with travel times), customer locations (demand points), and three distribution centers (supply points). I want to find the optimal vehicle routes that minimize travel time while servicing all customers.

Show me:
1. Setting up a network dataset in ArcGIS Pro for routing
2. Using Network Analyst Route/Vehicle Routing Problem solver
3. Defining vehicle capacity and time constraints
4. Generating optimal routes for all vehicles simultaneously
5. Comparing different routing scenarios (different distribution centers, vehicle counts)
6. Exporting results for field navigation systems
7. Analyzing efficiency metrics (total distance, time, stops per route)

Explain the tools, parameters, and interpretation of results for operational decisions.
```

---

### Prompt 7: Change Detection and Temporal Analysis

```prompt
I have land-use maps from 2010, 2015, and 2024 for a growing metropolitan area, and I want to quantify and visualize changes over time. I need to identify: areas that changed from agricultural to urban (conversion type), total area of change (magnitude), and locations of fastest growth or decline. The maps use the same classification scheme, so direct comparison is possible.

Walk me through:
1. Preparing and aligning multi-temporal raster data
2. Cross-tabulation analysis to quantify land-use transitions
3. Creating change detection maps showing what changed and where
4. Calculating conversion matrices (from-to tables)
5. Analyzing change rates and trajectories
6. Identifying areas of persistent vs. temporary change
7. Visualizing results effectively (change maps, time-series animations)
8. Analyzing drivers of change (proximity to infrastructure, slope, etc.)

Include specific ArcGIS Pro tools and step-by-step instructions.
```

---

### Prompt 8: Spatial Autocorrelation and Pattern Analysis

```prompt
I'm analyzing regional income inequality using census data with income per capita for 500 counties. Initial maps suggest counties with similar income levels cluster geographically. I want to quantify whether this clustering is statistically significant or random chance, and understand the spatial scale of the pattern (do adjacent counties correlate more than distant ones?).

Guide me through:
1. Spatial autocorrelation concepts and why they matter
2. Moran's I statistic for measuring overall spatial autocorrelation
3. Calculating and interpreting Moran's I in ArcGIS Pro
4. Local Indicators of Spatial Association (LISA) for identifying local clusters
5. Interpreting correlograms (autocorrelation at different distances)
6. Statistical testing (is the pattern significant or due to chance?)
7. Using results to inform policy (targeting interventions at spatial scale of problem)

Provide step-by-step instructions, interpretation guidance, and discussion of implications.
```

