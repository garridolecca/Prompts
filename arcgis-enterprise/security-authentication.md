# ArcGIS Enterprise: Security & Authentication Prompts

Prompts for LDAP/AD integration, PKI, token management, HTTPS, and web adaptors.

---

### Prompt 1: Configuring LDAP/Active Directory Integration

```prompt
My organization uses Active Directory for all user management. Currently, ArcGIS Enterprise maintains separate user accounts, creating duplicates and management burden. I want to integrate with AD so that ArcGIS uses company user accounts and access is automatically managed when staff change roles.

Guide me through:
1. Understanding LDAP/Active Directory integration
2. Configuring Portal for ArcGIS to use LDAP
3. Setting up LDAP connection (server address, bind credentials)
4. Configuring LDAP user properties mapping
5. Configuring LDAP group mapping to Portal groups
6. Testing LDAP connectivity and user authentication
7. Migrating existing Portal users to LDAP
8. Troubleshooting LDAP authentication issues

Provide step-by-step Portal LDAP configuration instructions.
```

---

### Prompt 2: Implementing Public Key Infrastructure (PKI) for Certificates

```prompt
I want to secure ArcGIS Enterprise with SSL/TLS certificates and implement certificate-based authentication for high-security applications. I need to understand PKI, certificate generation, and how to deploy certificates across ArcGIS components.

Help me:
1. Understanding Public Key Infrastructure (PKI)
2. Obtaining SSL certificates (self-signed, CA-signed)
3. Certificate generation and key management
4. Deploying certificates to ArcGIS Portal
5. Deploying certificates to ArcGIS Server
6. Web adaptor certificate configuration
7. Certificate renewal and expiration management
8. Client certificate authentication (mTLS)

Explain PKI concepts and provide ArcGIS deployment instructions.
```

---

### Prompt 3: Configuring HTTPS and Transport Layer Security

```prompt
All ArcGIS Enterprise communication is currently over unencrypted HTTP. I want to upgrade to HTTPS to encrypt traffic and protect against eavesdropping and man-in-the-middle attacks. I need to do this without breaking existing applications.

Walk me through:
1. Requirements for HTTPS (certificates, DNS names)
2. Enabling HTTPS in Portal for ArcGIS
3. Enabling HTTPS in ArcGIS Server
4. Web adaptor HTTPS configuration
5. Updating client applications to use HTTPS
6. Mixed HTTP/HTTPS handling during transition
7. HTTP to HTTPS redirects
8. Certificate management and renewal

Provide step-by-step HTTPS configuration instructions.
```

---

### Prompt 4: Managing Tokens and Session Security

```prompt
I want to understand how ArcGIS Enterprise manages authentication tokens, session timeouts, and token expiration. I need to balance security (short token life) with user convenience (not re-authenticating constantly).

Guide me through:
1. Token generation and validation
2. Token lifetime and expiration
3. Token refresh strategies
4. Session management
5. Logout and session termination
6. Cross-domain token sharing
7. Token storage security (client-side)
8. Monitoring token usage and potential abuse

Provide ArcGIS Enterprise token management guidance.
```

---

### Prompt 5: Setting Up Web Adaptors for Secure Access

```prompt
I'm using web adaptors to provide a unified entry point to ArcGIS Portal and Server. I want to configure the web adaptor securely, including HTTPS, authentication, and access control.

Help me:
1. Understanding web adaptor architecture
2. Installing and configuring web adaptors
3. HTTPS on the web adaptor
4. Authentication at the web adaptor level
5. Web adaptor access control (who can access)
6. Token generation at the web adaptor
7. Load balancing considerations
8. Monitoring web adaptor health

Provide web adaptor configuration instructions.
```

---

### Prompt 6: Implementing Role-Based Access Control

```prompt
I want to implement fine-grained access control: different users can access different services and layers, field technicians can edit certain data, supervisors can see everything, executives see only summaries. I need to implement this consistently across all ArcGIS components.

Walk me through:
1. Portal roles and permissions
2. Service-level access control
3. Layer-level access control
4. Field-level access control
5. Row-level security (users see only their records)
6. Authentication vs. authorization
7. Permission inheritance and overrides
8. Auditing access and permissions

Provide ArcGIS Enterprise access control configuration.
```

---

### Prompt 7: Securing Data in Transit and at Rest

```prompt
My organization handles sensitive geospatial data (critical infrastructure locations, military bases). I need to ensure data is encrypted both when transmitted (in transit) and when stored (at rest). I also need to comply with data protection regulations.

Guide me through:
1. Encryption in transit (HTTPS, TLS)
2. Encryption at rest (database encryption)
3. Data classification and handling policies
4. Encryption key management
5. Secure data deletion
6. Compliance requirements (HIPAA, GDPR, etc.)
7. Audit trails for data access
8. Data masking for non-sensitive users

Explain encryption and data protection strategies.
```

---

### Prompt 8: Auditing and Logging Security Events

```prompt
I need to track who accesses what, when, and from where for security auditing and compliance. I want to identify unauthorized access attempts and suspicious activity.

Help me:
1. Audit logging in Portal for ArcGIS
2. Audit logging in ArcGIS Server
3. What events to log (logins, data access, configuration changes)
4. Log retention and archival
5. Analyzing logs for security events
6. Alerting on suspicious activity
7. Compliance reporting (who accessed sensitive data)
8. Log security (preventing tampering)

Provide ArcGIS Enterprise audit and logging guidance.
```

