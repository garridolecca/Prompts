# ArcGIS Developer: ArcGIS Maps SDK Prompts

Prompts for JavaScript SDK setup, layers, widgets, custom popups, authentication, and 3D scenes.

---

### Prompt 1: Setting Up a Basic Web Map with the ArcGIS Maps SDK for JavaScript

```prompt
I need to create a web mapping application using the ArcGIS Maps SDK for JavaScript. The application should display a map centered on a specific city, include base layers (street and satellite), show feature data (parks, landmarks), and allow users to interact with features (click for information). This is my first time using the SDK, so I need clear setup instructions.

Guide me through:
1. Installing and setting up the JavaScript SDK
2. Creating a basic HTML page with a map
3. Setting map center and zoom level
4. Adding base layers to a map
5. Adding feature layers from ArcGIS Online
6. Simple styling of feature layers
7. Basic click interactions
8. Debugging common setup issues

Provide complete code example with explanations of each section.
```

---

### Prompt 2: Creating Interactive Feature Popups

```prompt
I have a map with a feature layer of restaurants, and when users click a restaurant, I want to show detailed information: name, address, phone, website, and photos. The default pop-up isn't customized enough—I want to control the layout, styling, and what information appears.

Help me:
1. Understanding popup and popupTemplate in the JavaScript SDK
2. Customizing popup appearance (colors, layout)
3. Displaying feature attributes in pop-ups
4. Formatting attribute values (links, phone numbers)
5. Adding images and media to pop-ups
6. Actions (buttons that do something when clicked)
7. Mobile-friendly popups
8. Performance optimization for many popups

Provide code examples with popup customization.
```

---

### Prompt 3: Building a Custom Web Mapping Application with Widgets

```prompt
I'm building a custom web application for property tax assessment using the JavaScript SDK. It needs standard widgets: layer list (users can toggle layers), legend, search (find by address or parcel ID), measurement tool, and bookmarks (save map views). I want to use SDK widgets where possible rather than custom code.

Walk me through:
1. Available widgets in the ArcGIS Maps SDK
2. Adding the Layer List widget
3. Adding the Legend widget
4. Implementing search/find functionality
5. Measurement tools
6. Bookmarks and saved map extents
7. Positioning widgets on the map
8. Styling widgets to match your application

Provide code examples with multiple widgets integrated.
```

---

### Prompt 4: Handling Authentication and Secured Resources

```prompt
My organization publishes some feature layers that are only accessible to authenticated staff members. I'm building a web application that needs to access these secured resources. Users should log in once and the application should automatically authenticate with ArcGIS services.

Guide me through:
1. User authentication with OAuth 2.0
2. Token generation and management
3. Authenticating layer requests with tokens
4. Storing credentials securely (client-side)
5. Session management and logout
6. Handling expired tokens
7. Error handling for authentication failures
8. Secure communication (HTTPS)

Provide authentication code patterns and best practices.
```

---

### Prompt 5: Creating 3D Web Scenes and Scenes with Elevation

```prompt
I'm building an immersive 3D web application showing urban development: 3D building models, terrain elevation, and viewing the city from different angles. The JavaScript SDK supports 3D scenes, and I want to leverage this for compelling visualization.

Help me:
1. Understanding 3D scenes vs. 2D maps
2. Loading 3D building layer (BIM models, 3D objects)
3. Adding terrain and elevation data
4. Controlling camera and viewpoint
5. User interaction (pan, rotate, zoom in 3D)
6. Performance optimization for 3D
7. Lighting and rendering
8. Feature selection and popups in 3D

Provide 3D scene setup and interaction code.
```

---

### Prompt 6: Styling Layers Dynamically Based on User Input

```prompt
My web map shows property data, and I want users to visualize different attributes dynamically: clicking a button changes the map to show property value (color-coded), clicking another button changes to show property age, another to show distance to transit. The symbology should change without reloading the layer.

Walk me through:
1. Dynamic layer styling
2. Changing renderer based on user selection
3. Color ramps for continuous data
4. Class breaks for categorical data
5. Unique value renderers
6. Legend updates when symbology changes
7. Performance optimization
8. User interface controls

Provide code examples for dynamic styling.
```

---

### Prompt 7: Querying and Filtering Features

```prompt
I'm building a real estate search application where users can filter properties: search by location (draw a polygon or buffer), filter by price range, property type, and other attributes. The map should show only matching properties and update dynamically as users refine filters.

Guide me through:
1. Spatial queries (polygon/buffer selection)
2. Attribute queries (WHERE clauses)
3. Combined spatial and attribute queries
4. Query performance (especially for large layers)
5. Client-side vs. server-side filtering
6. Display filtered results (highlight on map, list)
7. Clearing filters
8. QueryTask and query parameters

Provide query code examples and performance considerations.
```

---

### Prompt 8: Exporting and Printing Maps

```prompt
Users of my web mapping application want to print maps or export them as images for reports. I need to implement print and export functionality that captures the current map state (layers, extent, symbology) and produces a professional-looking output.

Help me:
1. Print functionality options
2. Exporting maps as images (PNG, PDF)
3. Map extent and scale in exports
4. Including legend, scale bar, and title
5. Layout options
6. Server-side vs. client-side printing
7. Print queue management
8. Error handling and user feedback

Provide print and export code examples.
```

