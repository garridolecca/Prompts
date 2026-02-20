# ArcGIS Online: Dashboards Prompts

Prompts for dashboard design, KPIs, charts, filters, selectors, map actions, real-time data, and responsive layouts.

---

### Prompt 1: Designing a KPI Dashboard for Executive Decision-Making

```prompt
I'm creating a dashboard for water utility executives that shows key performance indicators (KPIs) about water quality, infrastructure status, and customer service. The executives want to see at a glance: percentage of water meeting quality standards, average response time to service calls, infrastructure repair backlog, and water consumption trends. They should be able to drill down into details if needed but don't want overwhelming data.

Guide me through:
1. Selecting appropriate KPIs that matter for executives
2. Choosing visualizations (number cards, gauges, charts) for each KPI
3. Real-time vs. daily/weekly data refresh rates
4. Geographic context (showing problem areas on a map)
5. Drill-down capability (click KPI to see supporting details)
6. Color coding to highlight status (green = good, red = problem)
7. Responsive design that works on different screen sizes
8. Testing with actual executives to ensure usefulness

Provide step-by-step ArcGIS Online Dashboards instructions with design recommendations.
```

---

### Prompt 2: Creating Interactive Charts and Analytics

```prompt
I'm building a dashboard showing real estate market trends: property sales volume by month, average price by neighborhood, price trends over time, and distribution of properties by type. I have transactional data from property sales. Users want to see trends, compare neighborhoods, and understand market patterns. Static charts aren't enough—I need interactive charts that users can explore.

Help me:
1. Choosing appropriate chart types (line for trends, bar for comparison, pie for distribution)
2. Creating charts from feature layers with aggregation (sum, average, count)
3. Filtering data by date range, neighborhood, or other criteria
4. Drill-down charts (click a neighborhood to see details)
5. Comparing multiple series (price vs. volume over time)
6. Adding totals and calculations to charts
7. Formatting for clarity (labels, colors, axes)
8. Performance optimization for large datasets

Provide ArcGIS Online Dashboards instructions with examples.
```

---

### Prompt 3: Building Dashboard Filters and Cross-Filtering

```prompt
I'm creating a dashboard for a retail chain showing store performance metrics. The dashboard has multiple charts: sales by store location (map), sales by product category (bar chart), sales trends over time (line chart), and store details (table). All these elements need to work together—when a user selects a region on the map, the other charts should automatically filter to show only that region's data.

Walk me through:
1. Setting up dashboard filters (date range, location, category)
2. Configuring cross-filtering between map and charts
3. Creating filter widgets that control what displays on dashboard
4. Using selectors for predefined options (region names, date ranges)
5. Single vs. multiple value selection
6. Cascading filters (selecting one filter changes available options in another)
7. Default filter values for common use cases
8. Mobile responsiveness of filters and results

Provide ArcGIS Online Dashboards step-by-step instructions.
```

---

### Prompt 4: Integrating Real-Time Data and Live Updates

```prompt
I'm building a dashboard for transportation management that needs to show real-time bus locations, passenger counts, and system performance. Data is updating from field devices every 10 seconds. I want the dashboard to reflect current conditions so traffic management staff can respond immediately to problems.

Guide me through:
1. Publishing real-time feature layers from live data sources
2. Setting appropriate refresh rates (real-time vs. periodic)
3. Performance implications of high-frequency updates
4. Displaying real-time data in dashboards (map showing bus locations, counts)
5. Alerting when performance metrics exceed thresholds
6. Historical trend analysis alongside real-time data
7. Archive vs. live data for reporting
8. Mobile performance with real-time data

Explain real-time data architectures and provide ArcGIS Online instructions.
```

---

### Prompt 5: Designing Responsive Dashboards for Multiple Devices

```prompt
I've created a dashboard on my desktop computer that looks great, but when I access it on a tablet or phone, elements overlap, text is too small, and the layout is unusable. I need to design the dashboard so it works well on phones (field staff), tablets (office management), and desktops (analysis). Different users will need different details depending on device.

Help me:
1. Understanding responsive design principles
2. Testing dashboards on different screen sizes
3. Organizing elements for mobile viewing (single column vs. multi-column)
4. Font sizes and readability on smaller screens
5. Touch-friendly buttons and controls for mobile
6. Prioritizing information for mobile (show key metrics, hide details)
7. Creating separate mobile vs. desktop dashboard layouts if needed
8. Performance optimization for mobile networks

Provide design best practices and ArcGIS Online configuration instructions.
```

---

### Prompt 6: Adding Maps and Geographic Context to Dashboards

```prompt
I'm creating a dashboard for public health showing COVID-19 case rates. I have numerical data (total cases, new cases, test rates) and want to add geographic context by showing where cases are concentrated. I need the map to integrate with filters so that when users select a time period or demographic group, the map updates accordingly.

Walk me through:
1. Embedding web maps in dashboards
2. Connecting map selections to other dashboard elements
3. Showing spatial patterns alongside charts and numbers
4. Choropleth mapping (color-coding areas by case rates)
5. Point clustering for dense data
6. Pop-ups showing detailed information for selected areas
7. Performance optimization for large map layers
8. Mobile mapping considerations

Provide ArcGIS Online Dashboards instructions with mapping best practices.
```

---

### Prompt 7: Creating Drill-Down and Detail Dashboards

```prompt
I'm creating a multi-level dashboard system where users start with high-level KPIs on a summary dashboard, then drill down to regional dashboards, then drill down to individual store dashboards. Each level provides more detail. I need to set up the architecture so that drilling down automatically filters to the selected region/store without duplicating data.

Guide me through:
1. Designing dashboard hierarchy (summary → regional → detailed)
2. Creating drill-down interactions between dashboards
3. Passing context (selected region/store) between dashboards
4. Avoiding duplicate data sources across dashboards
5. Maintaining consistent branding and layout
6. Mobile navigation between drill-down levels
7. Back button and navigation controls
8. Documenting the dashboard structure for other analysts

Explain the architecture and provide ArcGIS Online configuration instructions.
```

---

### Prompt 8: Automating Dashboard Insights and Anomaly Detection

```prompt
I'm creating a performance dashboard that should alert staff when something unusual happens: when sales drop unexpectedly, when equipment failure rates spike, when response times exceed thresholds. Currently, staff have to manually monitor the dashboard. I want to automate anomaly detection and notifications.

Help me:
1. Defining what counts as anomalous (statistical approaches)
2. Setting threshold rules in dashboards (when to alert)
3. Automated notifications via email or mobile
4. Contextual alerts (alert only to relevant team members)
5. Preventing alert fatigue (too many false positives)
6. Automation rules in ArcGIS Online
7. Integration with external systems (email, Slack, ticketing)
8. Feedback loop (learning from false positives)

Provide approaches and ArcGIS Online workflow recommendations.
```

