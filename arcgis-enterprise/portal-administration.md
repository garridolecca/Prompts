# ArcGIS Enterprise: Portal Administration Prompts

Prompts for user management, groups, roles, content governance, federation, and licensing.

---

### Prompt 1: Setting Up User Authentication and Access Control

```prompt
I'm setting up ArcGIS Enterprise for my organization of 500 staff. Currently, everyone uses individual usernames and passwords managed separately from the company directory. I want to integrate with our Active Directory so users log in with their company credentials, and access is automatically managed when they change roles. I also want to enforce password policies and multi-factor authentication for sensitive accounts.

Walk me through:
1. Configuring Active Directory integration with Portal for ArcGIS
2. Synchronizing user accounts from AD to Portal
3. Managing user roles and permissions in Portal
4. Setting password policies and expiration
5. Implementing multi-factor authentication
6. License assignment (assigning named users to licenses)
7. User provisioning/deprovisioning when staff join/leave
8. Auditing user access and login attempts

Provide step-by-step Portal administration instructions and best practices.
```

---

### Prompt 2: Creating Organizational Groups and Governance

```prompt
My organization has multiple departments (Planning, Utilities, Parks) that maintain their own geospatial data and need collaboration within their department but limited sharing across departments. I want to create a group structure in ArcGIS Enterprise that reflects this organizational hierarchy and enforces appropriate sharing restrictions.

Help me:
1. Creating groups in Portal for ArcGIS
2. Assigning users to groups based on department
3. Setting group permissions (who can edit, share, add content)
4. Nested or hierarchical groups if needed
5. Creating group-specific basemaps and applications
6. Governance policies (what goes in which group)
7. Managing group administrators
8. Archiving inactive groups

Provide Portal administration instructions and governance best practices.
```

---

### Prompt 3: Managing Content and Enforcing Data Quality Standards

```prompt
My Portal has accumulated 5,000+ maps, layers, and applications, and it's becoming difficult to find relevant content. Users are publishing without organization, there are duplicate layers with different data, and outdated content is still being used. I need to implement content governance standards: clear naming, metadata requirements, version control, and decommissioning procedures.

Guide me through:
1. Developing content governance policies
2. Enforcing naming conventions
3. Requiring metadata (description, tags, owner contact)
4. Creating approved data standards
5. Implementing review workflows before publication
6. Archiving or deleting obsolete content
7. Version control for frequently updated data
8. Documentation standards for complex analyses
9. Training staff on governance expectations

Provide Portal administration tools and governance framework recommendations.
```

---

### Prompt 4: Implementing Role-Based Access Control

```prompt
My organization needs different user types with different capabilities: analysts who create maps and analyses, field technicians who edit data, supervisors who manage users and content, and executives who view reports. I want to define roles with specific permissions so that field technicians can't accidentally delete critical data, and executives aren't overwhelmed with editing tools they don't need.

Walk me through:
1. Understanding Portal roles (viewer, editor, contributor, administrator)
2. Creating custom roles for specific job functions
3. Assigning permissions per role (what they can create, edit, share)
4. Field-level permissions (which attributes can be edited)
5. Capability assignment per role
6. Testing permissions to ensure intended restrictions work
7. Updating role permissions as organizational needs change
8. Auditing who has which permissions

Provide Portal role configuration and best practices.
```

---

### Prompt 5: Federated Authentication and Single Sign-On

```prompt
I have multiple ArcGIS systems: Portal for ArcGIS, ArcGIS Server, and third-party web applications. I want users to log in once and have their identity recognized across all systems without re-authenticating. I'm using Okta as our identity provider and want to federate authentication.

Help me:
1. Understanding federated authentication and SSO
2. Configuring Portal with an external identity provider (Okta)
3. Registering web adaptors with federated identity
4. Token generation and validation
5. SAML configuration
6. Handling sessions and logout across systems
7. Troubleshooting authentication issues
8. Security best practices for federated identity

Explain federated authentication architecture and provide ArcGIS Enterprise configuration instructions.
```

---

### Prompt 6: Managing Licenses and User Capacity

```prompt
I've purchased 100 named user licenses for ArcGIS Enterprise but need to understand how many are currently used, which users have licenses, and plan for growth. I want to ensure I'm using licenses efficiently without spending on unused licenses, but also making sure critical staff always have access.

Guide me through:
1. License types (named users, concurrent users, capabilities)
2. Assigning licenses in Portal
3. Viewing license usage and availability
4. Identifying unused licenses
5. Managing license expiration
6. Floating licenses vs. named users
7. Planning for growth (when to purchase more licenses)
8. Automating license assignment based on roles

Provide Portal license management instructions and usage reporting.
```

---

### Prompt 7: Backup and Disaster Recovery Planning

```prompt
My organization's ArcGIS Enterprise is critical to daily operations. If the system goes down, field crews can't work and offices can't plan. I need a comprehensive backup and disaster recovery plan that addresses: backing up Portal, backing up data, backing up server configurations, and being able to recover quickly if disaster strikes.

Walk me through:
1. Backup strategies (full, incremental, frequency)
2. Backing up Portal database and configuration
3. Backing up data stores and feature services
4. Backing up web adaptor and security certificates
5. Testing restore procedures regularly
6. Documentation for recovery procedures
7. Off-site backup storage
8. Recovery time objectives (RTO) and recovery point objectives (RPO)
9. Disaster recovery testing

Provide backup procedures and disaster recovery planning guidance.
```

---

### Prompt 8: Monitoring Portal Health and Usage Analytics

```prompt
I need visibility into how ArcGIS Enterprise is being used and whether it's healthy. I want to know: how many users are active, what services are used most/least, performance metrics, and any errors. I need this data to justify continued investment, plan capacity, and identify usage patterns.

Help me:
1. Accessing Portal logs and usage statistics
2. Creating usage reports (active users, maps created, services accessed)
3. Performance monitoring (response times, error rates)
4. Identifying unused services and data
5. Generating reports for leadership
6. Setting up automated monitoring and alerts
7. Trending data to identify growth patterns
8. Using analytics to improve user experience

Provide Portal monitoring and analytics guidance.
```

