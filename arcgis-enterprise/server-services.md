# ArcGIS Enterprise: Server Services Prompts

Prompts for publishing map/feature/geoprocessing services, caching, load balancing, and log management.

---

### Prompt 1: Publishing Feature Services for Web Editing

```prompt
I have a feature class of service requests (potholes, streetlight outages) in ArcGIS Pro that field crews and the public need to edit through web apps. I need to publish this to ArcGIS Server as an editable feature service with appropriate security and validation to prevent data corruption.

Guide me through:
1. Preparing data in ArcGIS Pro for service publication
2. Publishing feature service from Pro to ArcGIS Server
3. Configuring editing capabilities (add/update/delete)
4. Setting field edit restrictions
5. Configuring domains and validation
6. Enabling attachments
7. Setting up version control if needed
8. Monitoring service performance and usage

Provide step-by-step ArcGIS Server publishing instructions.
```

---

### Prompt 2: Creating Cached Map Services for Performance

```prompt
I have a complex map with dozens of layers showing basemap, zoning, utility networks, and demographic data. When users access it through web applications, performance is sluggish because every request requires rendering all layers. I want to pre-render (cache) map tiles so users get instant display at common zoom levels.

Help me:
1. Understanding map tile caching
2. Designing cache scheme (zoom levels, tile size)
3. Building the cache in ArcGIS Server Manager
4. Managing cache storage and updates
5. Cache refresh strategies (how often to update)
6. Tile compatibility with different mapping libraries
7. Performance monitoring (cache hit rate)
8. Scaling cache across multiple servers

Provide ArcGIS Server caching instructions and performance optimization guidance.
```

---

### Prompt 3: Publishing Geoprocessing Services

```prompt
I've built a complex geoprocessing model in ArcGIS Pro that analysts use to run suitability analysis. Currently, they run it manually in Pro, which is slow. I want to publish it as a web geoprocessing service so they can run analyses through a web interface without Pro. The tool takes 5 minutes to run, so I need to handle asynchronous execution.

Walk me through:
1. Preparing and testing the geoprocessing model in Pro
2. Publishing as a geoprocessing service to ArcGIS Server
3. Configuring tool parameters (making them web-accessible)
4. Handling long-running tasks (asynchronous execution)
5. Result delivery and download
6. Service monitoring and logging
7. Versioning and updating services
8. User access control (who can run which tools)

Provide step-by-step ArcGIS Server geoprocessing service instructions.
```

---

### Prompt 4: Load Balancing and High Availability

```prompt
My organization depends on ArcGIS Server for critical operations. If the server goes down, field crews can't work and office staff can't access maps. I need to set up a load-balanced, highly available ArcGIS Server architecture that automatically fails over if a server goes down, and distributes load across multiple machines.

Guide me through:
1. Multiple server machine architecture
2. Load balancing (distributing requests across servers)
3. Database connectivity for shared state
4. Failover mechanisms (if one server fails, others take over)
5. Session management (user state shared across servers)
6. Cache management across load-balanced servers
7. Monitoring server health and performance
8. Maintenance and updates with no downtime

Explain ArcGIS Server load balancing architecture and implementation.
```

---

### Prompt 5: Managing and Monitoring Service Logs

```prompt
ArcGIS Server is generating thousands of log entries daily, and it's difficult to understand what's happening, troubleshoot problems, or detect issues early. I want to capture and analyze logs to monitor service health, identify errors, and track performance.

Help me:
1. Understanding ArcGIS Server log levels (debug, info, warning, error)
2. Configuring what gets logged
3. Accessing and reading server logs
4. Log rotation and cleanup
5. Searching logs for specific errors
6. Setting up log aggregation if multiple servers
7. Creating alerts for critical errors
8. Using logs to troubleshoot service issues

Provide ArcGIS Server logging configuration and analysis guidance.
```

---

### Prompt 6: Scaling Services for Performance

```prompt
My feature services are experiencing slow response times when multiple users access them simultaneously. Service requests are queuing up and users are waiting 30+ seconds for results. I need to optimize service performance to handle more concurrent users.

Walk me through:
1. Monitoring service performance and bottlenecks
2. Database optimization (indexes, query efficiency)
3. Service configuration (min/max instances)
4. Connection pooling
5. Caching strategies
6. Data simplification (appropriate detail level)
7. Query optimization
8. Load testing to understand capacity

Provide performance diagnosis and optimization strategies.
```

---

### Prompt 7: Versioning and Updating Services

```prompt
I'm publishing a new version of a critical service (updated boundaries, new attributes). Some users are still using the old service and I can't interrupt them. I need to manage both versions simultaneously for a transition period, then retire the old version.

Guide me through:
1. Versioning services (v1, v2, etc.)
2. Running multiple service versions simultaneously
3. Documenting breaking changes
4. Communicating migration to users
5. Backwards compatibility considerations
6. Traffic management (gradually moving users to new version)
7. Retiring old versions safely
8. API versioning for REST endpoints

Provide ArcGIS Server service versioning strategies.
```

---

### Prompt 8: Troubleshooting Service Failures

```prompt
A critical service went down and users are unable to access maps. The cause isn't immediately obvious. I need a systematic approach to diagnose what went wrong, get the service back up, and prevent recurrence.

Help me:
1. Checking service status in ArcGIS Server Manager
2. Reading error messages and logs
3. Restarting services safely
4. Checking database connectivity
5. Identifying resource constraints (disk space, memory)
6. Network connectivity issues
7. Permission and security issues
8. Recovery procedures

Provide troubleshooting flowchart and diagnostic procedures.
```

