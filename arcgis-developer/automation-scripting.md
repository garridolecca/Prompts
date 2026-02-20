# ArcGIS Developer: Automation & Scripting Prompts

Prompts for CI/CD for GIS, Python scripting patterns, error handling, logging, and orchestration.

---

### Prompt 1: Designing Robust Geospatial Automation Scripts

```prompt
I'm building Python scripts to automate critical GIS workflows: data import, processing, and publishing. These scripts need to be robust, maintainable, and suitable for production environments where failures can impact operations. I want to establish good patterns for error handling, logging, and documentation.

Guide me through:
1. Script structure and organization
2. Argument parsing and configuration
3. Error handling patterns (try-except)
4. Logging strategy (what to log, levels)
5. Data validation before processing
6. Rollback and recovery mechanisms
7. Documentation and comments
8. Testing patterns

Provide a well-structured script template with explanations.
```

---

### Prompt 2: Implementing Error Handling and Recovery

```prompt
My automation scripts occasionally fail partway through processing: database connections drop, network timeouts occur, or data quality issues are discovered. When failures occur, I need to understand what went wrong, recover safely, and alert operators. Current error handling is insufficient.

Help me:
1. Types of errors (network, data, permissions, resources)
2. Try-except blocks and exception handling
3. Custom exceptions for specific scenarios
4. Recovery strategies (retry with backoff, rollback)
5. Graceful degradation
6. Alerts and notifications
7. Post-failure cleanup
8. Testing error scenarios

Provide error handling code patterns with examples.
```

---

### Prompt 3: Logging and Monitoring Automation

```prompt
My automation scripts run in batch every night, and when something goes wrong, I have little visibility into what happened. I need comprehensive logging that captures all important events, errors, and performance metrics, and I want to monitor script health.

Walk me through:
1. Logging framework setup (Python logging module)
2. Log levels (debug, info, warning, error, critical)
3. Log formatting and structure
4. Rotating log files
5. Centralized logging (aggregating logs from multiple scripts)
6. Performance metrics and timing
7. Alerts on errors or anomalies
8. Log analysis and troubleshooting

Provide logging setup and best practices.
```

---

### Prompt 4: Scheduling and Orchestrating Workflows

```prompt
I have multiple interdependent automation scripts: script A must run first to import data, script B processes the data, script C publishes results, and script D generates reports. Currently, I'm triggering these manually, but I want to orchestrate them: automatically run in sequence, handle dependencies, and manage failures.

Guide me through:
1. Workflow orchestration concepts
2. Scheduling tools (cron, Windows Task Scheduler, Airflow)
3. Dependency management (what must run before what)
4. Parallelization (running independent tasks simultaneously)
5. Retry and backoff strategies
6. Monitoring workflow execution
7. Alerting on failures
8. SLA management (completion deadlines)

Explain orchestration options and implementation patterns.
```

---

### Prompt 5: CI/CD for Geospatial Applications

```prompt
I'm developing GIS applications and want to implement CI/CD pipelines: automatically test code, build applications, and deploy to different environments (development, staging, production). This ensures quality and enables rapid, safe deployments.

Help me:
1. Version control (Git) for GIS projects
2. Automated testing (unit tests, integration tests)
3. Test data management
4. Build automation
5. Deployment automation
6. Environment management (dev, staging, production)
7. Rollback strategies
8. Monitoring deployed applications

Provide CI/CD pipeline architecture and implementation guidance.
```

---

### Prompt 6: Data Validation and Quality Assurance Automation

```prompt
I'm automating data processing, but I'm concerned about data quality. I want automated checks to validate data before processing: ensuring correct geometry, required fields are populated, attributes are within ranges, and no duplicates exist. Invalid data should trigger alerts for manual review.

Walk me through:
1. Data quality rules definition
2. Automated validation checks
3. Geometry validation (valid shapes, no self-intersections)
4. Attribute validation (type, range, domain constraints)
5. Duplicate detection
6. Data completeness checks
7. Reporting validation failures
8. Data repair strategies

Provide data validation code patterns.
```

---

### Prompt 7: Building Resilient Batch Processing Pipelines

```prompt
I'm processing very large datasets (millions of records) in batch mode. Single failures can be expensive. I want to build resilient pipelines that: process data in chunks (so failure in chunk 5 doesn't redo chunks 1-4), handle partial failures gracefully, and provide visibility into progress.

Guide me through:
1. Chunking strategies (processing large datasets in pieces)
2. Checkpoint and restart (resuming from failures)
3. Progress tracking and reporting
4. Partial failure handling
5. Resource management (memory, disk space)
6. Performance optimization
7. Monitoring and alerting
8. Testing with large datasets

Provide batch processing architecture and code patterns.
```

---

### Prompt 8: Integrating GIS with External Systems

```prompt
My organization uses many systems (CRM, ERP, business intelligence) that need GIS data. I'm building integration layers that automatically synchronize data between systems: pulling GIS data into CRM, pushing business data into GIS for analysis. This requires reliable automation.

Help me:
1. Integration architecture and patterns
2. API integration (querying REST APIs, handling responses)
3. Data transformation and mapping
4. Scheduling integration jobs
5. Error handling and retries
6. Data consistency and reconciliation
7. Security (credentials, HTTPS)
8. Monitoring integration health

Provide integration automation patterns and code examples.
```

