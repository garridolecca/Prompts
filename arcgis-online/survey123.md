# ArcGIS Online: Survey123 Prompts

Prompts for XLSForm design, skip logic, calculations, repeat groups, media attachments, inbox/outbox configuration, and deployment.

---

### Prompt 1: Designing Effective Surveys with XLSForm

```prompt
I'm creating a survey for a community to report potholes and street damage. The survey needs to collect: location (from GPS), photo of damage, damage type (pothole, crack, pothole cluster), severity rating, and contact info if they want follow-up. The survey should be quick (2-3 minutes) since I'm asking citizens to take the effort. I'm building it using Survey123 XLSForm format.

Guide me through:
1. XLSForm structure (survey sheet, choices sheet, etc.)
2. Question types (text, select one, select multiple, photo, GPS, etc.)
3. Question ordering and logical flow
4. Required vs. optional questions
5. Using choice lists (dropdown options) for consistency
6. Hints and help text for clarity
7. Grouping related questions
8. Conditional questions (see Prompt 2 for skip logic)
9. Testing survey on mobile before publishing

Provide XLSForm syntax examples and best practices.
```

---

### Prompt 2: Implementing Skip Logic and Conditional Displays

```prompt
I'm designing a damage assessment survey. If the respondent selects "pothole," I want to show questions specific to potholes (depth, surface damage). If they select "concrete crack," show different questions. If they report "low severity," don't ask for photos. I need to use skip logic so respondents only answer relevant questions.

Help me:
1. Implementing if-then logic in XLSForm (relevant column)
2. Variable naming conventions
3. Showing/hiding questions based on previous answers
4. Cascading logic (one condition depends on another)
5. Default values based on conditions
6. Testing logic to ensure it works as intended
7. Preventing user confusion from hidden questions
8. Mobile UX implications of complex logic

Provide XLSForm syntax examples with explanation.
```

---

### Prompt 3: Creating Calculated Fields and Smart Defaults

```prompt
I'm creating a building inspection survey where inspectors need to calculate summary scores and the system should automatically populate certain fields. For example: if they rate structural integrity, electrical safety, and plumbing quality separately, I want the system to calculate an overall building condition score automatically. I also want the inspection date to always be today's date without manual entry.

Walk me through:
1. Using calculate questions in XLSForm
2. Mathematical operations and formulas
3. Combining multiple fields into scores
4. Date and time calculations
5. Conditional calculations (calculate differently based on logic)
6. Using built-in functions (sum, average, max, min)
7. Displaying calculated results to respondent
8. Data validation (checking calculations are reasonable)
9. Performance implications of complex calculations

Provide XLSForm examples with formulas.
```

---

### Prompt 4: Using Repeat Groups for Variable-Length Data

```prompt
I'm creating a contractor report survey where each report may have multiple line items: description of work, materials used, hours spent, cost. The number of line items varies per job (could be 1 or 10). I need a repeating section where the contractor can add as many items as needed. I'm using Survey123 and XLSForm.

Guide me through:
1. Creating repeat groups in XLSForm
2. Setting minimum/maximum repetitions
3. Questions within repeat groups
4. Summing values across repeats (total hours, total cost)
5. Limiting number of repeats per survey
6. Mobile UX for adding/deleting repeats
7. Data storage and querying repeated data
8. Exporting and analyzing data with repeats

Provide XLSForm syntax and best practices for repeat groups.
```

---

### Prompt 5: Capturing Multimedia Attachments

```prompt
I'm creating a wildlife observation survey where participants report animal sightings. Each report should include: location, species (identified or photo if unknown), date/time, and behavior description. I want to make it easy to attach photos but also ensure they're reasonably sized for upload on slow networks. Some respondents will be in remote areas with limited connectivity.

Help me:
1. Enabling photo/video/audio capture in Survey123
2. Image compression for slower networks
3. Multiple attachments per survey
4. Optional vs. required media
5. Using media for species identification (attach photo)
6. Video capture for documenting behavior
7. Audio notes for detailed descriptions
8. File size management
9. Accessing media back in the office

Provide Survey123 configuration and best practices.
```

---

### Prompt 6: Setting Up Survey Notifications and Workflows

```prompt
I'm deploying a complaint survey to employees. When someone submits a complaint, supervisors should get notified immediately so they can address it. Different complaint types go to different departments (HR complaints to HR, safety complaints to Safety). I want to automate routing and notifications.

Walk me through:
1. Configuring notifications in Survey123
2. Email alerts when surveys are submitted
3. Routing surveys based on content (complaint type → department)
4. Automated workflows triggered by survey responses
5. Integration with ticketing systems if needed
6. Slack or Teams notifications as alternative
7. Bulk processing of surveys
8. Automation rules and conditions

Explain Survey123 notification capabilities and integration options.
```

---

### Prompt 7: Configuring Inbox and Outbox for Team Collaboration

```prompt
My team is using Survey123 to conduct building inspections. Each inspector downloads assigned surveys to their device, completes inspections, and syncs results. I need to: assign different surveys to different inspectors, have them download their assigned surveys offline, and sync back to a shared inbox where supervisors can review results.

Guide me through:
1. Creating surveys and assigning to users/teams
2. Survey download for offline completion
3. Inbox management (tracking submitted surveys)
4. Outbox management (unsent surveys)
5. Syncing strategies (how/when data is shared)
6. Quality assurance (supervisors reviewing results)
7. Data aggregation from multiple respondents
8. Handling duplicates or errors

Provide Survey123 administration instructions.
```

---

### Prompt 8: Publishing and Managing Survey Versions

```prompt
I've created a survey, deployed it to 50 users, and received feedback about unclear questions. I want to improve the survey and redeploy an updated version, but I don't want to lose the data already collected or confuse field staff. I also want to track which version of the survey different respondents completed.

Help me:
1. Publishing a survey and sharing with respondents
2. Creating updated versions of surveys
3. Managing multiple versions simultaneously
4. Migrating respondents to new survey versions
5. Tracking which version respondents completed
6. Data consistency when comparing across versions
7. Archiving old survey versions
8. Communicating changes to respondents

Provide Survey123 version management guidance and best practices.
```

