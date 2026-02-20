# ArcGIS Enterprise: Data Stores Prompts

Prompts for relational/tile cache/spatiotemporal data stores, registration, backup, and maintenance.

---

### Prompt 1: Registering a Relational Database Data Store

```prompt
I have a SQL Server database with geospatial data that I need to publish as ArcGIS Server services. The database contains feature classes registered as tables with geometry columns, and I want ArcGIS Server to access this data directly (without copying to a file geodatabase) to avoid data duplication and ensure real-time updates.

Walk me through:
1. Preparing the SQL Server database for ArcGIS access
2. Creating the appropriate geometry columns
3. Registering the database as a data store in ArcGIS Server
4. Testing connectivity
5. Publishing services from the registered database
6. Managing data store credentials
7. Performance optimization for remote databases
8. Backup and recovery for database data stores

Provide step-by-step ArcGIS Server data store registration instructions.
```

---

### Prompt 2: Setting Up a Tile Cache Data Store

```prompt
I'm creating cached map services that will serve tiles to thousands of users. Instead of storing the cache files directly on the ArcGIS Server machine, I want to use a dedicated tile cache data store (possibly on networked storage) that can be shared across multiple servers and properly backed up.

Help me:
1. Understanding tile cache data stores vs. local cache
2. Creating a tile cache data store
3. Storage requirements and planning
4. Registering the data store with ArcGIS Server
5. Building cache to the data store
6. Sharing cache across multiple server machines
7. Backup and recovery of cached tiles
8. Monitoring data store health and storage usage

Provide ArcGIS Server data store configuration guidance.
```

---

### Prompt 3: Registering Spatiotemporal Data Stores

```prompt
I'm working with real-time or time-series data: GPS tracks from moving vehicles, sensor readings taken over time, weather data with temporal dimension. I want to publish this to ArcGIS Server in a way that preserves and leverages the temporal aspects. I'm considering a spatiotemporal data store.

Guide me through:
1. Understanding spatiotemporal data stores
2. Preparing time-series data for registration
3. Registering as a spatiotemporal data store
4. Time dimension configuration
5. Publishing services that preserve temporal aspects
6. Querying time-series data
7. Performance optimization for large time-series datasets
8. Backup and archival of historical data

Explain spatiotemporal data store capabilities and configuration.
```

---

### Prompt 4: Managing Data Store Credentials and Security

```prompt
My ArcGIS Server needs to access databases and network storage using service accounts. I want to ensure these credentials are secure, properly managed, and don't expose passwords in configurations. I also need to update credentials when passwords expire without breaking services.

Walk me through:
1. Credential management in ArcGIS Server
2. Creating service accounts with minimal required permissions
3. Secure credential storage
4. Encrypting credentials in transit
5. Updating credentials without service interruption
6. Auditing credential usage and access
7. Access control (who can see/modify credentials)
8. Recovery if credentials are compromised

Provide ArcGIS Server credential management best practices.
```

---

### Prompt 5: Backing Up and Recovering Data Stores

```prompt
My data stores contain critical operational data: feature classes, tile caches, and time-series data. If a data store is damaged or deleted, I need to be able to restore it quickly. I want a comprehensive backup and recovery plan.

Help me:
1. Backup strategies for different data store types
2. Full vs. incremental backups
3. Backup frequency and retention policy
4. Off-site backup storage
5. Testing restore procedures
6. Recovery time objectives (RTO)
7. Recovery point objectives (RPO)
8. Disaster recovery planning

Provide data store backup and recovery procedures.
```

---

### Prompt 6: Optimizing Data Store Performance

```prompt
Services that read from a database data store are responding slowly, particularly when handling complex queries or spatial operations. I need to optimize data store performance to improve service responsiveness.

Guide me through:
1. Monitoring data store performance
2. Database indexing strategies
3. Query optimization
4. Spatial indexing
5. Connection pooling
6. Caching strategies (on the server side)
7. Data distribution and partitioning
8. Hardware and storage upgrades

Provide performance diagnosis and optimization guidance.
```

---

### Prompt 7: Maintaining and Updating Data Stores

```prompt
Data stores require periodic maintenance: updating statistics, rebuilding indexes, cleaning up old data. I want to schedule and automate this maintenance without disrupting services.

Walk me through:
1. Data store maintenance tasks
2. Scheduling maintenance windows
3. Automating maintenance scripts
4. Minimal downtime maintenance strategies
5. Monitoring maintenance success
6. Updating data store configurations
7. Software updates for databases
8. Capacity planning and upgrades

Provide data store maintenance procedures and best practices.
```

---

### Prompt 8: Troubleshooting Data Store Issues

```prompt
A service is failing with "Data store connection error." Users can't access maps. I need to diagnose whether the problem is with the data store itself, network connectivity, credentials, or ArcGIS Server configuration.

Help me:
1. Checking data store status in ArcGIS Server Manager
2. Testing database connectivity
3. Verifying credential validity
4. Checking network/firewall configuration
5. Reviewing error logs
6. Database-specific diagnostics
7. Recovery and failover procedures
8. Preventive monitoring to catch issues early

Provide troubleshooting flowchart and diagnostic procedures.
```

