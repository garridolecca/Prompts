# ArcGIS Online: Field Maps Prompts

Prompts for configuring Field Maps, offline areas, smart forms, location sharing, and accuracy settings.

---

### Prompt 1: Setting Up Field Maps for Data Collection

```prompt
I'm deploying Field Maps to 30 field technicians who inspect utility infrastructure (pipes, valves, meters). They need to locate features using GPS, collect photos, and update status from the field. They work in areas with spotty cellular coverage, so the app must work offline. When they return to the office or get cell service, data should sync automatically.

Walk me through:
1. Publishing a feature layer configured for Field Maps
2. Installing and configuring Field Maps on mobile devices
3. Setting up the app interface (what appears on screen)
4. Enabling offline sync for working without connectivity
5. Defining offline download areas (what data is available offline)
6. Data synchronization strategy (how often to sync)
7. User authentication and permissions
8. Testing with pilot group before full deployment

Provide step-by-step instructions for ArcGIS Online setup and device configuration.
```

---

### Prompt 2: Designing Smart Forms and Data Entry Validation

```prompt
I'm using Field Maps for building inspections. Inspectors need to collect: building address, inspection type, structural condition rating, safety issues, and photos. The current form is a flat list of fields which is confusing. I want a "smart form" that adapts based on user selections: if they select "Residential," show residential-specific questions; if they find safety issues, require detailed descriptions and photos.

Help me:
1. Creating conditional form logic in Field Maps (if-then rules)
2. Showing/hiding fields based on previous answers
3. Setting required vs. optional fields
4. Domain validation (dropdown lists of approved values)
5. Enforcing data quality (range checks, format validation)
6. Calculating fields automatically (e.g., inspection date = today)
7. Smart defaults based on location or user role
8. Testing form logic with field staff

Provide Field Maps configuration instructions and best practices.
```

---

### Prompt 3: Configuring Offline Sync and Data Management

```prompt
My field crews work in remote areas with no cellular coverage for 6-8 hours at a time. They need to download their work area's data before leaving the office, work offline all day, and sync when they return. Currently, they're losing data when the app crashes. I need robust offline sync that preserves all edits even if the device loses power.

Guide me through:
1. Creating offline areas (geographic extent of available offline data)
2. Data size management (what to include in offline package)
3. Sync strategies (when and how to sync data)
4. Conflict resolution (what if the same record is edited by two people)
5. Backup of offline edits on mobile device
6. Restoring from backup if device fails
7. Monitoring sync status and troubleshooting issues
8. Mobile device storage management

Provide Field Maps configuration and troubleshooting guidance.
```

---

### Prompt 4: Integrating Photos and Multimedia Attachments

```prompt
Field crews need to document conditions with photos and occasionally videos or audio notes. For example, tree inspectors photographing tree health, damage types, and pests. They want to capture multiple photos per record and have them automatically attached. The system should compress large files for faster upload when connectivity is limited.

Walk me through:
1. Enabling attachments in feature layers used by Field Maps
2. Configuring attachment settings (file types, size limits)
3. Capturing photos directly from Field Maps camera
4. Multiple attachments per record
5. Compression and file size management for upload
6. Organizing attachments (naming, metadata)
7. Accessing and reviewing photos back in the office
8. Privacy and security considerations for sensitive locations

Provide ArcGIS Online and Field Maps configuration instructions.
```

---

### Prompt 5: Setting Up Location Sharing and Team Collaboration

```prompt
My field crews work in teams spread across a city. Supervisors want to see in real-time where each crew member is located for safety and coordination. Crew members want to see their teammates' locations to know who's nearby if they need help. I need a secure location sharing system that respects privacy.

Help me:
1. Configuring location sharing in Field Maps
2. Real-time position tracking on map
3. Privacy controls (who can see whose location)
4. Battery impact of continuous location tracking
5. Viewing team locations on web maps or other apps
6. Historical location tracking for accountability
7. Emergency/SOS features if needed
8. Cellular and WiFi network requirements

Explain Field Maps location sharing and provide configuration instructions.
```

---

### Prompt 6: Optimizing Field Maps for Offline Performance

```prompt
Field crews are experiencing slow map loading and sluggish form interactions when working offline with large offline areas. They're frustrated with responsiveness. I need to optimize Field Maps performance for offline use on consumer-grade mobile devices.

Guide me through:
1. Understanding mobile device limitations (storage, processing power)
2. Offline area size and coverage optimization
3. Map complexity (too many layers visible slows rendering)
4. Feature layer tile cache for fast offline mapping
5. Attribute indexing for quick form filtering
6. Synchronizing large attachments efficiently
7. Device storage management
8. Testing offline performance before deployment

Provide optimization strategies and Field Maps configuration recommendations.
```

---

### Prompt 7: Managing User Roles and Permissions in Field Maps

```prompt
My organization has different user types: inspectors who collect data, supervisors who review and approve data, and management who view reports. They all use Field Maps but need different access levels. Inspectors should only edit their own data, supervisors should be able to edit other's data for corrections, and management should view-only. I need fine-grained permissions.

Walk me through:
1. Creating user roles in ArcGIS Online
2. Assigning different field-level permissions per role
3. Row-level security (seeing only their own records vs. all records)
4. Edit permissions (who can add, modify, delete)
5. Field visibility (some fields visible to supervisors, not inspectors)
6. Implementing permissions in Field Maps
7. Testing different user roles and access levels
8. Auditing who changed what and when

Provide ArcGIS Online user and role management instructions.
```

---

### Prompt 8: Troubleshooting Field Maps Sync and Data Issues

```prompt
Field crews are reporting that their edits from the field aren't appearing in the office web map, and they're getting error messages during sync. Some data seems to be lost, and the synchronization process is slow and unreliable. I need to diagnose and fix these sync problems.

Help me:
1. Understanding Field Maps sync architecture
2. Diagnosing sync failures (error logs, messages)
3. Identifying network and connectivity issues
4. Data conflicts and reconciliation
5. Orphaned or incomplete records
6. Feature layer versioning and reconciliation
7. Clearing cache and resetting Field Maps
8. Performance monitoring and optimization
9. Creating a troubleshooting guide for field staff

Provide diagnostic approaches and resolution strategies.
```

