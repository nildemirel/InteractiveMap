This project is a high-performance, web-based Geographic Information System (GIS) integrated with CRM functionalities. It provides a sophisticated interface for global market analysis, lead tracking, and communication management, allowing users to visualize corporate data through interactive maps and real-time analytics.

Project Overview
The Global Company Tracker transforms static company databases into an interactive spatial experience. Designed for sales teams and market researchers, it enables hierarchical geographic filtering (from continents down to specific cities) and provides deep insights into company distributions through dynamic data visualization.

Key Highlights
Hierarchical Drill-Down: Seamless transition between Global, Continental, National, and Local views.

Dual-Layer Analytics: Real-time synchronization between map filters and statistical charts.

Advanced CRM Overlay: Integrated communication logs, call transcriptions, and lead status management.

State-of-the-Art UI: Adaptive Dark/Light mode, smooth CSS3 animations, and optimized UX.

Technical Architecture
The application is built with a focus on modularity and performance without relying on heavy frameworks, ensuring fast load times and smooth map interactions.

Core Technologies
Engine: Vanilla JavaScript (ES6+) for core logic and DOM manipulation.

Mapping: Leaflet.js for vector tile rendering and GeoJSON processing.

Visual Intelligence: Chart.js for multi-dimensional data analysis.

Styling: CSS3 with Custom Properties (Variables) for real-time theme switching.

System Features
Intelligent Search: Fuzzy matching algorithm to search for cities and companies within the current map context.

Persistent Theming: Theme preferences (Dark/Light) are preserved across sessions using localStorage.

Performance Optimization: Efficient GeoJSON filtering logic to handle large datasets without compromising frame rates.

Responsive GIS Controls: Custom-scaled zoom and navigation UI for maximum map real-estate.

Business Intelligence & Features
1. Interactive GIS Mapping
Custom Tile Switching: Uses OpenStreetMap for Light Mode and CartoDB Dark Matter for Dark Mode.

Dynamic Highlighting: Automatically highlights country and state borders based on user selection.

Spatial Clustering: Visualizes company density using custom circle markers with status-based color coding.

2. Live Analytics Dashboard
Market Composition: Doughnut charts displaying the distribution of company types (Distributors, Manufacturers, etc.).

Sales Pipeline Visualization: Real-time tracking of lead statuses (Pending, Lead, Solid Lead, Closed).

Contextual Reporting: Chart titles and data automatically update based on the map's current bounding box.

3. CRM & Communication Management
Lead Detail View: A slide-out panel providing instant access to contact persons, emails, and physical addresses.

Call Intelligence: A dedicated "Communication Summary" module that shows:

Call durations and timestamps.

Pre-call vs. Post-call status changes.

Multi-party call transcriptions.

4. Advanced Directory Sorting
A-Z / Z-A Sorting: Alphabetical organization of companies.

Temporal Sorting: Track leads by "Initial Contact" or "Most Recent Interaction" dates.

Attribute Filtering: Filter the directory by Type, Status, or Sub-Status simultaneously.

Data Schema Management
The system is designed to consume structured JSON data for maximum flexibility:

Geospatial Data: Admin-0 (Countries) and Admin-1 (States/Provinces) GeoJSON layers.

City Registry: A comprehensive database of global coordinates for city-level precision.

Company Intelligence: Profiles including latitude, longitude, and corporate attributes.

CRM Logs: Relational mapping between companies and their communication histories.

Security & Performance Note
Privacy: This repository contains documentation only. The source code and proprietary datasets are kept in a private environment to comply with data protection and intellectual property policies.

Optimization: The application utilizes debouncing on search inputs and efficient event delegation for the sidebar directory.
