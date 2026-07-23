# Standard Operating Procedure
# Creating GeoJSON Layers in QGIS for Fusus

| Field | Value |
|-------|-------|
| **Document ID** | SOP-GIS-001 |
| **Version** | 1.0 |
| **Effective Date** | 2026-07-23 |
| **Owner** | GIS / Operations Team |
| **Audience** | GIS analysts, dispatch administrators, and staff with little to no GIS experience |
| **Platform** | QGIS (Windows) → Fusus |
| **Review Cycle** | Annually or when Fusus/QGIS import requirements change |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2026-07-23 | GIS Operations | Initial release |

---

## Table of Contents

1. [Purpose](#1-purpose)
2. [Prerequisites](#2-prerequisites)
3. [Supported Data Sources](#3-supported-data-sources)
4. [Understanding Geometry Types](#4-understanding-geometry-types)
5. [Creating Common Layer Types](#5-creating-common-layer-types)
6. [Importing Existing Data](#6-importing-existing-data)
7. [Drawing New Features Manually](#7-drawing-new-features-manually)
8. [Coordinate Systems (CRS)](#8-coordinate-systems-crs)
9. [Styling Layers](#9-styling-layers)
10. [Cleaning Data](#10-cleaning-data)
11. [Exporting GeoJSON](#11-exporting-geojson)
12. [Validating the GeoJSON](#12-validating-the-geojson)
13. [Preparing Files for Fusus](#13-preparing-files-for-fusus)
14. [Recommended Attribute Fields](#14-recommended-attribute-fields)
15. [Troubleshooting](#15-troubleshooting)
16. [Best Practices](#16-best-practices)
17. [Appendix](#17-appendix)

---

## How to Use This Document

| Symbol | Meaning |
|--------|---------|
| **📌 NOTE** | Important information that is not a warning |
| **💡 TIP** | Shortcut, efficiency suggestion, or helpful hint |
| **⚠️ WARNING** | Action that may cause data loss, misplacement, or import failure |
| **Insert Screenshot Here** | Replace with annotated screenshot before publishing internally |

**Recommended reading path for beginners:**

1. Sections 1–4 (Purpose, Prerequisites, Data Sources, Geometry Types)
2. Section 6 (Importing Existing Data)
3. Section 8 (Coordinate Systems)
4. Section 11 (Exporting GeoJSON)
5. Section 12 (Validating)
6. Section 13 (Preparing for Fusus)

**Recommended reading path for experienced GIS users:**

1. Section 8 (CRS) and Section 11 (Export settings)
2. Section 10 (Cleaning) and Section 14 (Attribute fields)
3. Section 15 (Troubleshooting) and Section 16 (Best Practices)

---

## 1. Purpose

Fusus is a real-time intelligence and situational awareness platform used by public safety agencies. Custom GIS layers—boundaries, infrastructure, points of interest, and hazard zones—provide critical geographic context on the Fusus map during daily operations and major incidents.

This SOP explains how to create, clean, validate, and export GeoJSON layers using **QGIS** so they can be imported into Fusus reliably. The procedures are written for users with **little or no GIS experience**, while still providing the technical detail advanced users need.

**What you will accomplish by following this SOP:**

- Import GIS data from common source formats into QGIS
- Create or edit vector features (points, lines, polygons)
- Ensure all data uses the correct coordinate reference system (CRS)
- Clean attributes and geometries before export
- Export valid GeoJSON files formatted for Fusus
- Validate output before handoff to the Fusus administrator

> **📌 NOTE**
> Styling applied in QGIS is primarily for editing and preview. Fusus may apply its own symbology after import. Focus on **geometry accuracy**, **attribute completeness**, and **file validity**.

---

## 2. Prerequisites

Before starting, confirm the following:

| Requirement | Details |
|-------------|---------|
| **QGIS** | Latest Long Term Release (LTR) or current stable version installed on **Windows** |
| **Operating System** | Windows 10 or Windows 11 (64-bit recommended) |
| **Source GIS Data** | Shapefile, KML/KMZ, GeoJSON, File Geodatabase, ArcGIS Feature Service, CSV with coordinates, or other supported formats |
| **Area Knowledge** | Basic familiarity with the jurisdiction being mapped (street names, district boundaries, facility locations) |
| **Disk Space** | Sufficient space for source files, working copies, and exported GeoJSON |
| **Permissions** | Read access to source data; write access to an export folder |
| **Fusus Requirements** | Current Fusus layer naming and attribute guidelines from your agency administrator (if provided) |

### 2.1 Install QGIS (First-Time Setup)

1. Download QGIS from the official site: [https://qgis.org](https://qgis.org)
2. Choose the **Windows installer (64-bit)** for the latest LTR or current release.
3. Run the installer with default options unless IT specifies otherwise.
4. Launch QGIS Desktop after installation completes.

**Insert Screenshot Here:** QGIS download page showing Windows installer option

5. On first launch, QGIS opens with an empty project. You are ready to import data.

**Insert Screenshot Here:** QGIS main window with empty project

> **💡 TIP**
> Pin QGIS to the taskbar and create a dedicated folder structure such as `C:\GIS\Fusus\Source`, `C:\GIS\Fusus\Working`, and `C:\GIS\Fusus\Export` to keep projects organized.

### 2.2 QGIS Interface Overview

Before importing data, familiarize yourself with the main QGIS window areas:

| Panel / Area | Location | Purpose |
|--------------|----------|---------|
| **Menu Bar** | Top | File, Edit, Layer, Vector, Processing menus |
| **Toolbars** | Below menu | Add layers, save, pan, zoom, editing tools |
| **Layers Panel** | Left (default) | List of loaded layers; visibility toggles |
| **Browser Panel** | Left tab | Connections, XYZ tiles, databases |
| **Map Canvas** | Center | Interactive map display |
| **Status Bar** | Bottom | Coordinates, scale, project CRS, progress |
| **Processing Toolbox** | Right (when open) | Search and run geoprocessing tools |

**Insert Screenshot Here:** QGIS interface with panels labeled (Layers, Browser, Map Canvas, Status Bar)

To reset panels if they disappear: **View → Panels** and re-enable **Layers**, **Browser**, and **Toolbars**.

### 2.3 Create a New QGIS Project for Fusus Work

Starting a saved project prevents lost work and documents layer sources.

1. **Project → New**
2. **Project → Properties → General**
   - Set **Project name** (e.g., `Fusus_Export_CityName_2026`)
   - Optional: set **Project CRS** to **EPSG:4326**
3. **Project → Save As** → save to `C:\GIS\Fusus\Working\Fusus_Export_CityName_2026.qgz`

**Insert Screenshot Here:** Project Properties showing project name and CRS

4. Add a basemap for reference (optional): **Browser → XYZ Tiles → OpenStreetMap** → drag to map.

> **📌 NOTE**
> Save the project frequently (**Ctrl + S**). The `.qgz` file stores layer paths and styling—it does not replace the need to export GeoJSON for Fusus.

---

## 3. Supported Data Sources

QGIS can read many GIS formats. The table below lists common sources, typical use in Fusus, and import method.

| Data Source | Common Extensions | Typical Fusus Layer | Import Method |
|-------------|-------------------|----------------------|---------------|
| Shapefile | `.shp`, `.shx`, `.dbf`, `.prj` | Boundaries, districts, zones | Add Vector Layer |
| KML / KMZ | `.kml`, `.kmz` | Temporary overlays, Google Earth exports | Add Vector Layer |
| GeoJSON | `.geojson`, `.json` | Any layer type | Add Vector Layer |
| File Geodatabase | `.gdb` (folder) | Multi-layer agency datasets | Add Vector Layer |
| ArcGIS Feature Service | URL | Live or published agency layers | ArcGIS REST Server / Browser |
| CSV with coordinates | `.csv` | Hydrants, cameras, POIs | Add Delimited Text Layer |
| OpenStreetMap | `.osm`, online | Reference basemap (optional) | QuickOSM plugin or XYZ tiles |

### 3.1 Import Shapefiles (.shp)

Shapefiles are the most common vector format in public-sector GIS. A complete shapefile requires multiple files in the same folder (at minimum `.shp`, `.shx`, and `.dbf`).

**Steps:**

1. Place all shapefile component files in one folder.
2. In QGIS, go to **Layer → Add Layer → Add Vector Layer** (or click the **Add Vector Layer** toolbar icon).
3. Set **Source Type** to **File**.
4. Click **…** browse button and select the `.shp` file.
5. Click **Add**, then **Close**.

**Insert Screenshot Here:** Add Vector Layer dialog with shapefile selected

6. The layer appears in the **Layers** panel and draws on the map canvas.

> **⚠️ WARNING**
> If you copy only the `.shp` file without `.dbf` and `.shx`, the layer will fail to load or will have no attributes.

### 3.2 Import KML / KMZ

KML and KMZ files are often exported from Google Earth or shared as email attachments.

**Steps:**

1. **Layer → Add Layer → Add Vector Layer**
2. Browse to the `.kml` or `.kmz` file.
3. Click **Add**.

**Insert Screenshot Here:** KML layer loaded in QGIS map canvas

> **📌 NOTE**
> KML frequently uses WGS84 (EPSG:4326) already, which is ideal for Fusus export. Always verify CRS after import (see Section 8).

### 3.3 Import Existing GeoJSON

If you already have GeoJSON intended for Fusus or from another system:

1. **Layer → Add Layer → Add Vector Layer**
2. Select the `.geojson` or `.json` file.
3. Confirm geometry type (Point, Line, Polygon) matches expectations in the layer properties.

**Insert Screenshot Here:** GeoJSON layer in Layers panel with geometry type visible

### 3.4 Import ArcGIS Feature Services

Many agencies publish layers as ArcGIS REST Feature Services.

**Method A — Data Source Manager (recommended):**

1. Open **Layer → Add Layer → Add ArcGIS Feature Server Layer** (wording may vary slightly by QGIS version).
2. Paste the REST service URL (example: `https://services.arcgis.com/.../FeatureServer/0`).
3. Select the sub-layer if prompted.
4. Click **Add**.

**Insert Screenshot Here:** ArcGIS Feature Server connection dialog

**Method B — Browser panel:**

1. Open the **Browser** panel (View → Panels → Browser if hidden).
2. Expand **ArcGIS Feature Server**.
3. Right-click → **New Connection**, paste URL, connect, and drag the layer into the map.

> **💡 TIP**
> For one-time exports to Fusus, load the service, verify it displays correctly, then export to GeoJSON (Section 11). Do not rely on live service URLs inside Fusus unless your administrator explicitly supports that workflow.

### 3.5 Import File Geodatabases (.gdb)

Esri File Geodatabases are folders with a `.gdb` extension containing multiple feature classes.

**Steps:**

1. **Layer → Add Layer → Add Vector Layer**
2. Browse to the `.gdb` folder (you may need to select **All files** or navigate into the folder).
3. QGIS lists feature classes inside the geodatabase—select the desired layer(s).
4. Click **Add**.

**Insert Screenshot Here:** File Geodatabase layer list in Add Vector Layer dialog

### 3.6 Import CSV Latitude / Longitude Files

CSV files with coordinate columns are common for asset inventories (hydrants, cameras, buildings).

**Required columns (typical):**

- Longitude column (e.g., `longitude`, `lon`, `x`)
- Latitude column (e.g., `latitude`, `lat`, `y`)

**Steps:**

1. **Layer → Add Layer → Add Delimited Text Layer**
2. Select the CSV file.
3. Under **Geometry Definition**, choose **Point coordinates**.
4. Set **X field** = longitude, **Y field** = latitude.
5. Set **Geometry CRS** to **EPSG:4326 - WGS 84** if coordinates are decimal degrees.
6. Click **Add**.

**Insert Screenshot Here:** Add Delimited Text Layer dialog with X/Y fields and CRS set

| CSV Coordinate Format | X Field | Y Field | Geometry CRS |
|-----------------------|---------|---------|--------------|
| Decimal degrees (WGS84) | longitude | latitude | EPSG:4326 |
| State Plane (feet) | Easting | Northing | Appropriate State Plane EPSG |
| UTM | Easting | Northing | Appropriate UTM zone EPSG |

> **⚠️ WARNING**
> Swapping latitude and longitude is a common error. Points will appear in the ocean or wrong hemisphere. Always zoom to layer after import to confirm location.

### 3.7 OpenStreetMap Data (Optional)

OpenStreetMap (OSM) is useful as a **reference basemap** while digitizing. It is generally **not** exported directly to Fusus unless you have created your own derived features.

**Option A — XYZ Tiles (quick basemap):**

1. **Browser → XYZ Tiles → OpenStreetMap** (or add a custom XYZ URL).
2. Drag the tile layer to the map. It appears as a raster basemap.

**Option B — QuickOSM plugin (extract features):**

1. Install **QuickOSM** via **Plugins → Manage and Install Plugins**.
2. Use a bounded query to download OSM features for reference.
3. Trace or derive agency-specific layers rather than exporting raw OSM wholesale.

**Insert Screenshot Here:** OpenStreetMap basemap with agency vector layer on top

### 3.8 Data Source Selection Guide

Use this table when deciding which source to request from IT or GIS partners:

| If You Need… | Request This First | Alternative |
|--------------|-------------------|-------------|
| Official city boundary | City GIS shapefile | County incorporated places layer |
| Fire district map | Fire agency polygon GIS | Regional consortium layer |
| Hydrant locations | Water dept CSV with lat/long | Shapefile from GIS dept |
| Camera locations | ITS/DOT point shapefile | CSV export from asset database |
| Flood hazard areas | FEMA NFHL for county | Local stormwater GIS |
| Schools | State education GIS points | School district KML/shapefile |

> **💡 TIP**
> Always ask data providers for **metadata**: CRS, update date, field definitions, and usage restrictions. Save metadata PDF or README alongside source files in your `Source` folder.

### 3.9 Handling Compressed and Multi-File Deliveries

Agencies often deliver data as `.zip` archives.

1. Extract the entire archive to a folder—do not browse shapefiles inside the zip directly.
2. Preserve folder structure for geodatabases (`.gdb` folders).
3. If multiple shapefiles are included, load each separately and confirm contents before merging.

**Insert Screenshot Here:** Windows Explorer showing extracted shapefile components (.shp, .shx, .dbf, .prj)

---

## 4. Understanding Geometry Types

Every Fusus layer must use the correct geometry type. Using the wrong type causes import errors or incorrect map behavior.

| Geometry Type | QGIS Icon | Use When | Fusus Examples |
|---------------|-----------|----------|----------------|
| **Point** | • | A single location | Hydrants, cameras, hospitals, schools, POIs |
| **Line** | ― | Linear features | Evacuation routes, pipelines, railroads |
| **Polygon** | ▢ | Enclosed areas | City limits, districts, zones, parks, flood plains |

### 4.1 Decision Guide

```mermaid
flowchart TD
    A[What are you mapping?] --> B{Does it have area?}
    B -->|Yes - a zone or boundary| C[Polygon]
    B -->|No| D{Is it a path or linear asset?}
    D -->|Yes| E[Line]
    D -->|No - single location| F[Point]
    C --> G[Export as Polygon GeoJSON]
    E --> H[Export as Line GeoJSON]
    F --> I[Export as Point GeoJSON]
```

**Insert Screenshot Here:** QGIS symbology examples showing point, line, and polygon layers side by side

> **📌 NOTE**
> Some concepts can be modeled multiple ways. Example: a **school zone** is usually a **polygon** (area), while a **school** facility is usually a **point** (building location). When in doubt, confirm with your Fusus administrator.

---

## 5. Creating Common Layer Types

This section describes typical Fusus layer categories, recommended geometry, common data sources, and general workflow. Procedures for import, editing, and export are covered in later sections.

### 5.1 Layer Type Reference

| Layer Type | Geometry | Typical Source | Priority Fields |
|------------|----------|----------------|-----------------|
| City Limits | Polygon | County/City GIS, Census TIGER | name, county, jurisdiction |
| County Boundaries | Polygon | State/County GIS, Census | name, state_fips, county_fips |
| Fire Districts | Polygon | Fire agency GIS | name, district_id, agency |
| Police Districts | Polygon | PD GIS, CAD boundaries | name, district, precinct |
| School Zones | Polygon | School district, DOT | name, school_name, zone_type |
| Parks | Polygon | Parks dept, city GIS | name, park_type, owner |
| Evacuation Zones | Polygon | OEM, emergency plans | zone_id, zone_name, status |
| Flood Zones | Polygon | FEMA NFHL, local GIS | zone_type, fzone, sfha |
| Utility Areas | Polygon / Line | Utility GIS | name, utility_type, owner |
| Fire Hydrants | Point | Water dept CSV/shapefile | id, hydrant_number, status |
| Traffic Cameras | Point | DOT, city ITS | id, location, status, url |
| Public Buildings | Point / Polygon | City/county facilities | name, building_type, address |
| Hospitals | Point | State health GIS, OSM | name, address, trauma_level |
| Schools | Point | State education GIS | name, district, school_type |
| Critical Infrastructure | Point / Polygon | Agency-defined | name, infra_type, criticality |
| Custom Points of Interest | Point | User-defined | name, category, notes |

### 5.2 City Limits

**Purpose:** Define municipal jurisdiction boundaries on the Fusus map.

**Workflow:**

1. Obtain official city boundary shapefile from city or county GIS department.
2. Import shapefile (Section 3.1).
3. Verify CRS and reproject if needed (Section 8).
4. Remove unnecessary fields; retain `name`, `county`, `jurisdiction` (Section 14).
5. Simplify geometry if file is large (Section 10.3).
6. Export to `CityLimits.geojson` (Section 11).

**Insert Screenshot Here:** City limits polygon layer with labels enabled in QGIS

### 5.3 County Boundaries

**Purpose:** Display county-level jurisdiction for regional context.

**Workflow:** Same as city limits. Prefer authoritative county or state datasets over generalized boundaries.

**Recommended export name:** `CountyBoundaries.geojson`

### 5.4 Fire Districts

**Purpose:** Show fire response district boundaries for dispatch and incident context.

**Workflow:**

1. Import from fire agency or regional GIS consortium.
2. Confirm boundaries match current annexation and mutual-aid agreements.
3. Dissolve multipart features if each district should be one polygon (Section 10.5).
4. Export to `FireDistricts.geojson`.

**Insert Screenshot Here:** Fire districts with distinct fill colors by district name

### 5.5 Police Districts

**Purpose:** Display patrol beats, precincts, or sectors.

**Workflow:**

1. Import official PD boundary dataset.
2. Ensure district names match terminology used in CAD/radio.
3. Export to `PoliceDistricts.geojson`.

### 5.6 School Zones

**Purpose:** Highlight regulated school speed zones or geographic school attendance areas.

> **📌 NOTE**
> Clarify whether you need **regulatory speed zones** (often line buffers along roads) or **attendance area polygons**. Geometry type and source data differ.

**Workflow:**

1. Import school zone polygons from school district or transportation department.
2. Validate against current school year boundaries.
3. Export to `SchoolZones.geojson`.

### 5.7 Parks

**Purpose:** Show public park boundaries for situational awareness.

**Workflow:**

1. Import parks polygon layer from parks department or city open data portal.
2. Remove non-public or closed areas if instructed.
3. Export to `Parks.geojson`.

### 5.8 Evacuation Zones

**Purpose:** Pre-defined zones used during evacuations and emergency notifications.

**Workflow:**

1. Import OEM-approved evacuation zone polygons.
2. Do **not** modify zone IDs without authorization.
3. Include `zone_id` and `zone_name` attributes.
4. Export to `EvacuationZones.geojson`.

**Insert Screenshot Here:** Evacuation zones labeled by zone ID

### 5.9 Flood Zones

**Purpose:** Display FEMA or local flood hazard areas.

**Workflow:**

1. Download FEMA National Flood Hazard Layer (NFHL) or local flood GIS data.
2. Filter to relevant zone types if file size is excessive (e.g., SFHA only).
3. Simplify polygons for web performance (Section 10.3).
4. Export to `FloodZones.geojson`.

> **⚠️ WARNING**
> Flood data may be legally sensitive for planning decisions. Use only approved layers for operational map display in Fusus.

### 5.10 Utility Areas

**Purpose:** Show service territories, easements, or linear utility assets.

**Workflow:**

1. Import from utility provider (often restricted—confirm sharing agreements).
2. Use **polygon** for service areas; **line** for corridors/pipelines where appropriate.
3. Export separate files by utility type when possible (e.g., `ElectricServiceAreas.geojson`).

### 5.11 Fire Hydrants

**Purpose:** Locate hydrants for fire response.

**Workflow:**

1. Import CSV or shapefile from water utility.
2. Confirm point locations in street view or aerial imagery if accuracy is uncertain.
3. Export to `FireHydrants.geojson`.

**Insert Screenshot Here:** Fire hydrant points styled with custom icon in QGIS

### 5.12 Traffic Cameras

**Purpose:** Show camera locations; attributes may link to feeds in Fusus.

**Workflow:**

1. Import point layer from city ITS or DOT.
2. Include stable `id` and location description fields.
3. Export to `TrafficCameras.geojson`.

### 5.13 Public Buildings

**Purpose:** Government-owned facilities (city hall, libraries, public works).

**Workflow:**

1. Use point for building centroid or polygon for footprint—be consistent agency-wide.
2. Export to `PublicBuildings.geojson`.

### 5.14 Hospitals

**Purpose:** Identify medical facilities for EMS routing and incident planning.

**Workflow:**

1. Import from state health facility registry or verified local list.
2. Include trauma level or ER status if available.
3. Export to `Hospitals.geojson`.

### 5.15 Schools

**Purpose:** K–12 and higher-ed locations for incidents near campuses.

**Workflow:**

1. Import from state education GIS or school district.
2. Separate **school points** from **school zone polygons** into different files.
3. Export to `Schools.geojson`.

### 5.16 Critical Infrastructure

**Purpose:** Highlight assets requiring protection or special response (substations, dams, communication sites).

**Workflow:**

1. Use agency-defined critical infrastructure list.
2. Restrict sensitive attributes in export if required by security policy.
3. Export to `CriticalInfrastructure.geojson`.

### 5.17 Custom Points of Interest

**Purpose:** Any agency-specific locations not covered above (staging areas, helicopter LZs, partner facilities).

**Workflow:**

1. Create new point layer (Section 7) or import CSV.
2. Use consistent `category` attribute values.
3. Export to descriptive filename, e.g., `StagingAreas.geojson`.

### 5.18 Multi-Layer Projects: Keeping Work Organized

When building a full Fusus layer package, use QGIS **layer groups** to organize the table of contents:

1. Right-click in **Layers** panel → **Add Group**
2. Create groups such as `Boundaries`, `Infrastructure`, `Facilities`, `Zones`
3. Drag layers into appropriate groups
4. Toggle group visibility to focus on one category at a time

**Insert Screenshot Here:** Layers panel with grouped layers (Boundaries, Infrastructure, etc.)

Export each layer individually—QGIS does not export an entire group to a single GeoJSON in one step using the standard **Save Features As** workflow.

---

## 6. Importing Existing Data

This section consolidates the end-to-end import workflow regardless of source format.

### 6.1 End-to-End Import Workflow

```mermaid
flowchart LR
    A[Obtain Source Data] --> B[Add Layer in QGIS]
    B --> C[Zoom to Layer]
    C --> D{CRS Correct?}
    D -->|No| E[Assign or Reproject CRS]
    D -->|Yes| F[Open Attribute Table]
    E --> F
    F --> G[Inspect Fields & Geometry]
    G --> H[Proceed to Clean / Edit]
```

### 6.2 Add a Vector Layer (General Steps)

1. Click **Add Vector Layer** on the toolbar (or **Layer → Add Layer → Add Vector Layer**).
2. Choose **File**, **Directory**, **Database**, or **Protocol** as appropriate.
3. Select your data source.
4. Click **Add**, then **Close**.

**Insert Screenshot Here:** QGIS toolbar with Add Vector Layer highlighted

### 6.3 Load Data Correctly

| Check | Action |
|-------|--------|
| Layer appears in panel | If missing, read error message in **Log Messages** panel |
| Features visible on map | Right-click layer → **Zoom to Layer** |
| Attributes present | Open attribute table (Section 6.6) |
| Correct feature count | Compare to source documentation |

### 6.4 Verify Projection (CRS)

1. Right-click the layer → **Properties → Source** (or **Information** tab in newer QGIS versions).
2. Locate **Coordinate Reference System (CRS)**.
3. Confirm it matches expected CRS for your data source.

**Insert Screenshot Here:** Layer Properties Source tab showing CRS

4. Check the project CRS in the bottom-right corner of the QGIS status bar.

**Insert Screenshot Here:** QGIS status bar showing Project CRS

> **💡 TIP**
> Set project CRS to **EPSG:4326** early in the workflow if all exports will use WGS84. QGIS will reproject on the fly for display.

### 6.5 Fix Missing CRS

If QGIS shows **Unknown CRS** or **USER:100000**:

1. Right-click layer → **Set Layer CRS** (this defines what CRS the data *should* be in—use only if you know the correct CRS).
2. If data displays in the wrong location, pick the correct EPSG code (e.g., State Plane, UTM).
3. Permanently reproject: **Processing → Toolbox → Reproject Layer** (see Section 8.4).

**Insert Screenshot Here:** Set Layer CRS dialog

> **⚠️ WARNING**
> **Set Layer CRS** does not transform coordinates—it only assigns a definition. Use **Reproject Layer** to actually move geometry to a new CRS.

### 6.6 Inspect Attribute Tables

1. Select the layer in the **Layers** panel.
2. Click **Open Attribute Table** (toolbar icon or right-click → **Open Attribute Table**).
3. Review column names, data types, and null values.

**Insert Screenshot Here:** Attribute table with columns and sample rows

| Inspection Task | What to Look For |
|-----------------|------------------|
| Field names | Avoid spaces and special characters; rename before export if needed |
| NULL values | Important fields (id, name) should be populated |
| Duplicate IDs | Unique identifiers where required |
| Extraneous columns | Fields not needed for Fusus (remove in Section 10) |

### 6.7 Common Import Error Messages

| Message | Meaning | Fix |
|---------|---------|-----|
| `Invalid Data Source` | Path wrong or file missing | Verify path; extract zip fully |
| `Unable to open file` | Corrupt or locked file | Re-download; close other programs using file |
| `CRS not found` | Missing .prj or metadata | Assign CRS manually (Section 6.5) |
| `Layer is not valid` | Geometry or format issue | Try Fix Geometries; confirm format |
| `Delimited text layer has no geometry` | X/Y fields wrong | Re-import with correct lon/lat columns |

**Insert Screenshot Here:** QGIS Log Messages panel showing a resolved import warning

### 6.8 Joining CSV Attributes to Existing Geometry (Advanced)

If you have a shapefile of districts and a CSV of updated names or codes:

1. Open attribute tables for both layers and confirm a **common key field** (e.g., `district_id`).
2. **Layer Properties → Joins → Add Join**
3. Select CSV layer, join field, and target field.
4. Verify joined values in attribute table.
5. **Export** joined layer to permanent GeoJSON (joins are temporary until export).

**Insert Screenshot Here:** Layer Joins configuration dialog

> **⚠️ WARNING**
> Shapefile field names are limited to 10 characters. Joined field names may truncate—rename fields before export using **Refactor Fields**.

---

## 7. Drawing New Features Manually

When no authoritative dataset exists, create a new GeoJSON layer and digitize features directly on the map.

### 7.1 Create a New GeoJSON Layer

1. **Layer → Create Layer → New GeoJSON Layer** (or **New Shapefile Layer** if GeoJSON option is unavailable—export to GeoJSON later).
2. Click **…** next to **File name** and save to your working folder (e.g., `C:\GIS\Fusus\Working\FireHydrants.geojson`).
3. Choose **Geometry type:** Point, Line, or Polygon.
4. Click **Add to Fields List** to define attributes (Section 7.3).
5. Click **OK**.

**Insert Screenshot Here:** New GeoJSON Layer dialog with geometry type and fields

### 7.2 Choose Geometry Type

Select geometry type based on Section 4. Geometry type **cannot be changed** after layer creation without creating a new layer.

### 7.3 Add Fields

Define fields before digitizing when possible.

| Field Setting | Recommendation |
|---------------|----------------|
| **Name** | Lowercase, underscores, no spaces (`hydrant_number`) |
| **Type** | String for text; Integer/Real for numbers; Date for dates |
| **Length** | Adequate for longest expected value |

**Example field list for hydrants:**

| Name | Type | Length |
|------|------|--------|
| id | String | 50 |
| hydrant_number | String | 20 |
| status | String | 20 |
| owner | String | 50 |
| flow_rate | Real | — |
| notes | String | 255 |

**Insert Screenshot Here:** Field list in New GeoJSON Layer dialog

### 7.4 Enable Editing

1. Select the layer in the **Layers** panel.
2. Click the **Toggle Editing** pencil icon (or right-click → **Toggle Editing**).
3. Editing tools become active on the toolbar.

**Insert Screenshot Here:** Editing toolbar with Toggle Editing enabled

### 7.5 Digitize Features

**Points:**

1. Click **Add Point Feature**.
2. Click on the map at the desired location.
3. Enter attribute values in the form.
4. Click **OK**.

**Lines:**

1. Click **Add Line Feature**.
2. Left-click to add vertices; right-click to finish.
3. Complete the attribute form.

**Polygons:**

1. Click **Add Polygon Feature**.
2. Left-click to draw boundary vertices; right-click to close the polygon.
3. Complete the attribute form.

**Insert Screenshot Here:** Digitizing a polygon with vertices visible

> **💡 TIP**
> Enable snapping (**Project → Snapping Options**) when tracing boundaries along roads or existing layers for cleaner polygons.

### 7.6 Save Edits

1. Click **Toggle Editing** again.
2. QGIS prompts to save changes—click **Save**.
3. Optionally save the project: **Project → Save As** (`.qgz` file) to preserve work.

**Insert Screenshot Here:** Save edits confirmation dialog

### 7.7 Editing Existing Features

To modify features from an imported shapefile or GeoJSON:

1. **Toggle Editing** on the layer.
2. Click **Select Features by Area or Single Click**.
3. Click a feature to select it.
4. Use **Vertex Tool** to move vertices, or **Delete Selected** to remove features.
5. **Toggle Editing** off and **Save** changes.

**Insert Screenshot Here:** Vertex Tool editing a polygon boundary

### 7.8 Copy Features from One Layer to Another

Useful when tracing boundaries from a reference layer into a new Fusus layer:

1. Create new GeoJSON layer (target) with correct geometry type.
2. Enable editing on **both** layers if needed, or use **Processing → Toolbox → Copy features** workflows.
3. Select features on source layer → **Copy** → enable editing on target → **Paste** → enter attributes.
4. Save edits on target layer.

> **📌 NOTE**
> Do not copy copyrighted or restricted data without permission. Tracing from OSM or commercial basemaps may have licensing implications—use authoritative agency sources when possible.

### 7.9 Snapping Settings for Accurate Digitizing

1. **Project → Snapping Options** (or snapping toolbar in newer QGIS)
2. Enable snapping to **Vertex** and **Segment**.
3. Set tolerance (e.g., 10–20 pixels).
4. Select reference layers (e.g., parcel boundaries, roads) to snap to.

**Insert Screenshot Here:** Snapping Options dialog with layers selected

---

## 8. Coordinate Systems (CRS)

### 8.1 What Is a CRS?

A **Coordinate Reference System (CRS)** defines how geographic coordinates relate to locations on Earth. It includes:

- **Datum** (e.g., WGS84)
- **Projection** (e.g., geographic lat/long or projected State Plane)
- **Units** (degrees, meters, or feet)

### 8.2 Why CRS Matters

| Issue | Consequence |
|-------|-------------|
| Wrong CRS assigned | Features appear in wrong location |
| Mixed CRS in project | Misalignment between layers |
| Export in wrong CRS | Fusus displays layer incorrectly or rejects import |
| Unrecognized CRS | Unknown offset or failed import |

### 8.3 Recommended CRS for Fusus

**EPSG:4326 (WGS 84)** is the standard CRS for Fusus GeoJSON exports.

| Property | Value |
|----------|-------|
| EPSG Code | 4326 |
| Name | WGS 84 |
| Units | Decimal degrees |
| Latitude range | -90 to 90 |
| Longitude range | -180 to 180 |

> **📌 NOTE**
> GeoJSON specification (RFC 7946) assumes WGS84. Always export with **CRS = EPSG:4326** unless Fusus documentation explicitly states otherwise.

### 8.4 Reprojecting Data

**Temporary display reprojection:** QGIS reprojects layers automatically when project CRS differs from layer CRS.

**Permanent reprojection (recommended before export):**

1. Open **Processing → Toolbox**.
2. Search for **Reproject Layer**.
3. Input layer = your source layer.
4. Target CRS = **EPSG:4326 - WGS 84**.
5. Run tool.
6. Save result as a new layer; use the reprojected layer for export.

**Insert Screenshot Here:** Reproject Layer tool with EPSG:4326 selected

**Alternative — Export with CRS transformation:**

When using **Export → Save Features As**, set CRS to EPSG:4326 in the export dialog (Section 11). QGIS transforms coordinates during export.

### 8.5 Common CRS Codes (United States)

| EPSG | Name | Typical Use |
|------|------|-------------|
| 4326 | WGS 84 | **Fusus export standard**; GPS lat/long |
| 3857 | Web Mercator | Web map tiles (display only—not for export) |
| 2264 | NAD83 / NC State Plane (ft) | North Carolina local data example |
| 2227 | NAD83 / California zone 3 (ft) | California local data example |
| 26915 | NAD83 / UTM zone 15N | Central US UTM example |

Look up your local State Plane code at [https://epsg.io](https://epsg.io) if metadata is unavailable.

**Insert Screenshot Here:** epsg.io search results for a state plane code

### 8.6 Verifying Coordinates Are Correct

After reprojection, click the map with **Identify Features** or read coordinates from the status bar (set status bar coordinates to **Decimal Degrees**):

| Region (approximate) | Latitude | Longitude (US) |
|----------------------|----------|----------------|
| Continental US | 24° – 49° N | 66° – 125° W |
| Hawaii | ~18° – 22° N | ~154° – 160° W |
| Alaska | ~51° – 71° N | ~130° – 173° W |

If coordinates fall outside expected ranges, stop and resolve CRS issues before export.

---

## 9. Styling Layers

Styling helps you visualize and edit data accurately in QGIS. Fusus may override symbology after import.

### 9.1 Open Symbology

1. Right-click layer → **Properties → Symbology** (or double-click layer).
2. Adjust settings below.

**Insert Screenshot Here:** Layer Symbology panel

### 9.2 Change Colors

- **Single Symbol:** Click the colored box → choose fill color.
- Adjust **Stroke color** for outlines.

### 9.3 Set Transparency

- Under **Fill**, reduce **Opacity** (polygons) or adjust layer transparency in the **Layers** panel slider.

### 9.4 Adjust Outlines

- Increase **Stroke width** for visibility while editing.
- Use contrasting outline color for complex polygons.

### 9.5 Customize Point Icons

1. Change symbol layer type to **Simple Marker** or **SVG Marker**.
2. Choose icon, size, and color.
3. For font icons, use **Font Marker**.

**Insert Screenshot Here:** Point symbology with custom SVG marker

### 9.6 Categorized Styles

1. Change renderer to **Categorized**.
2. Select a **Value** column (e.g., `district_name`).
3. Click **Classify** to generate one symbol per category.

**Insert Screenshot Here:** Categorized symbology by district name

### 9.7 Rule-Based Styles

1. Change renderer to **Rule-based**.
2. Add rules with expressions (e.g., `"status" = 'Out of Service'` → red marker).

### 9.8 Label Features

1. **Layer Properties → Labels**
2. Change from **No labels** to **Single labels**.
3. Select **Value** field (e.g., `name`).
4. Adjust font, size, buffer, and placement.

**Insert Screenshot Here:** Labels enabled on polygon layer

> **📌 NOTE**
> Labels and colors in QGIS are **not exported to GeoJSON**. They exist only in your QGIS project unless you create separate attribute fields for Fusus to style against.

### 9.9 Saving and Loading Styles (Optional)

To reuse symbology across projects:

1. Right-click layer → **Properties → Symbology**
2. **Style → Save Style → QML File**
3. Load on another layer via **Style → Load Style**

**Insert Screenshot Here:** Save Style dialog

Styles are for QGIS only; they do not affect Fusus rendering.

---

## 10. Cleaning Data

Clean data improves Fusus performance, reduces import errors, and makes layers easier to maintain.

### 10.1 Removing Unnecessary Fields

1. Open **Processing Toolbox → Drop field(s)** or use **Refactor Fields**.
2. Keep only attributes required for Fusus (Section 14).
3. Alternatively: **Layer → Save As** with **Select fields to export** (if available in your QGIS version) or use the **Field Calculator** to copy needed fields to a new layer.

**Insert Screenshot Here:** Refactor Fields tool removing columns

| Keep | Remove |
|------|--------|
| id, name, type, status | Internal join IDs, legacy codes, audit timestamps (unless required) |
| User-facing attributes | Geometry calculation fields, acreage unless needed |
| Stable identifiers | Duplicate name variants |

### 10.2 Fixing Invalid Geometries

Invalid geometries cause export and import failures.

**Check validity:**

1. **Vector → Geometry Tools → Check Validity** (or **Fix Geometries** in Processing Toolbox).
2. Review error output.

**Fix geometries:**

1. **Processing → Toolbox → Fix Geometries**
2. Run on affected layer; review output.

**Insert Screenshot Here:** Fix Geometries tool results

Common issues:

| Problem | Symptom | Fix |
|---------|---------|-----|
| Self-intersection | Polygon fails validation | Fix Geometries or manual edit |
| Duplicate vertices | Bulky, slow polygons | Simplify or Remove duplicate geometries |
| Null geometry | Feature missing from export | Delete or re-digitize feature |

### 10.3 Simplifying Polygons

Large boundary files (counties, flood zones) may need simplification for web performance.

1. **Processing → Toolbox → Simplify**
2. Set tolerance conservatively (start small—e.g., 0.00001 degrees for WGS84).
3. Visually compare simplified layer to original before export.

**Insert Screenshot Here:** Before/after polygon simplification

> **⚠️ WARNING**
> Over-simplification removes detail from boundaries. Use the minimum simplification that achieves acceptable file size.

### 10.4 Dissolving Features

Combine features with the same attribute into single multipart or singlepart polygons.

1. **Processing → Toolbox → Dissolve**
2. Input layer = source polygons.
3. **Dissolve field** = attribute to group by (e.g., `district_name`).

### 10.5 Merging Layers

To combine two layers of the same geometry type:

1. **Vector → Data Management Tools → Merge Vector Layers**
2. Select input layers.
3. Run and verify attribute schema compatibility first.

### 10.6 Splitting Multipart Features

Some systems prefer one feature per part.

1. **Vector → Geometry Tools → Multipart to Singleparts**
2. Review feature count increase in attribute table.

### 10.7 Clipping Layers to Jurisdiction Extent

Reduce file size by exporting only your service area:

1. Obtain or create a boundary polygon of your jurisdiction (city/county).
2. **Processing → Toolbox → Clip**
3. **Input layer** = layer to clip; **Overlay layer** = boundary.
4. Export clipped result.

**Insert Screenshot Here:** Clip tool parameters with input and overlay layers

### 10.8 Renaming and Calculating Fields

**Rename fields:**

1. Open attribute table → toggle editing.
2. Right-click column header → **Rename Field** (if available), or use **Refactor Fields** in Processing Toolbox.

**Calculate new field:**

1. **Open Field Calculator** (table toolbar).
2. Create new field (e.g., `display_name`) with expression: `concat("street", ', ', "city")`.

**Insert Screenshot Here:** Field Calculator with example expression

### 10.9 Handling NULL and Placeholder Values

Before export, replace placeholder values that confuse Fusus pop-ups:

| Source Value | Recommended Action |
|--------------|-------------------|
| `NULL` / empty in `name` | Fill with `Unknown` or correct value |
| `0` in ID fields | Replace with proper identifier |
| `N/A`, `-`, `TBD` | Standardize to agency convention or leave blank |
| `99999` sentinel values | Replace or delete feature |

Use **Select by Expression** to find problems: `"name" IS NULL OR "name" = ''`.

---

## 11. Exporting GeoJSON

Export is the most critical step for Fusus handoff. Follow these steps exactly.

### 11.1 Export Workflow Overview

```mermaid
flowchart TD
    A[Cleaned Layer in QGIS] --> B[Right-click Layer]
    B --> C[Export → Save Features As]
    C --> D[Format: GeoJSON]
    D --> E[CRS: EPSG:4326]
    E --> F[Encoding: UTF-8]
    F --> G[Configure GeoJSON Options]
    G --> H[Save File]
    H --> I[Validate Section 12]
```

### 11.2 Detailed Export Steps

1. Right-click the layer in the **Layers** panel.
2. Select **Export → Save Features As…**

**Insert Screenshot Here:** Layer context menu with Export → Save Features As

3. Configure the dialog:

| Setting | Required Value | Notes |
|---------|----------------|-------|
| **Format** | `GeoJSON` | Not GeoJSON - Newline Delimited unless specified |
| **File name** | `LayerName.geojson` | See naming conventions (Section 13) |
| **CRS** | `EPSG:4326 - WGS 84` | Critical for Fusus |
| **Encoding** | `UTF-8` | Supports special characters in names |
| **Select fields** | Enabled if trimming attributes | Export only needed columns |
| **Save only selected features** | Off (usually) | Enable only for partial exports |

**Insert Screenshot Here:** Save Features As dialog with all critical settings highlighted

4. Expand **Select CRS** and choose **EPSG:4326**.

**Insert Screenshot Here:** CRS selector showing EPSG:4326

5. Click **…** under **Layer Options** or **GeoJSON** section (varies by QGIS version).

### 11.3 GeoJSON Options

| Option | Recommended Setting | Explanation |
|--------|---------------------|-------------|
| **COORDINATE_PRECISION** | 6–8 decimal places | Balances accuracy and file size (~1 cm to ~1 m) |
| **WRITE_BBOX** | Optional | Bounding box header; usually harmless |
| **RFC7946** | ON if available | Standards-compliant GeoJSON |
| **WRITE_NAME** | OFF unless required | Layer name metadata |
| **SAVE_Z/M** | OFF unless 3D data needed | Fusus typically uses 2D |

> **💡 TIP**
> Six decimal places (~0.1 m precision) is sufficient for most civic features. Eight decimals is acceptable for critical point assets.

### 11.4 Settings to Use vs. Avoid

| ✅ Use | ❌ Avoid |
|--------|---------|
| EPSG:4326 | Local State Plane or UTM in final export |
| UTF-8 encoding | Latin-1 or system default if characters break |
| RFC7946 compliant export | Non-standard JSON variants |
| Trimmed attribute set | Exporting 50+ unused columns |
| Fixed geometries | Exporting with known invalid polygons |
| Descriptive filenames | Spaces or special characters in filenames |

6. Click **OK** to export.
7. Note file path and size in your export log.

**Insert Screenshot Here:** Successful export confirmation in QGIS message bar

### 11.5 Batch Export Considerations

QGIS does not provide a one-click "export all layers to GeoJSON" in core functionality for beginners. For multiple layers:

| Approach | When to Use |
|----------|-------------|
| Manual **Save Features As** per layer | Standard agency workflow; most control |
| **Processing → Package layers** | Archiving multiple layers |
| **Python script / Graphical Modeler** | Repeated monthly exports (advanced) |

For most Fusus workflows, **manual export per layer** is preferred to verify each file individually.

### 11.6 Export Log Template

Maintain a simple log for each export batch:

| Filename | Features | CRS | Export Date | Author | Source | Notes |
|----------|----------|-----|-------------|--------|--------|-------|
| CityLimits.geojson | 1 | EPSG:4326 | 2026-07-23 | J. Smith | City GIS 2026-01 | Simplified 0.00001° |
| FireHydrants.geojson | 842 | EPSG:4326 | 2026-07-23 | J. Smith | Water CSV | Removed test records |

**Insert Screenshot Here:** Example completed export log spreadsheet

### 11.7 Newline Delimited GeoJSON vs. Standard GeoJSON

| Format | Description | Use for Fusus |
|--------|-------------|---------------|
| **GeoJSON** | Single JSON FeatureCollection | **Default—use this** |
| **GeoJSON - Newline Delimited** | One feature per line | Only if Fusus admin specifies NDJSON |
| **GeoJSON - RFC7946** | Strict standard variant | Acceptable when available |

When in doubt, export standard **GeoJSON** with RFC7946 enabled.

---

## 12. Validating the GeoJSON

Never deliver a GeoJSON to Fusus without validation.

### 12.1 Validation Checklist

| Step | Action | Pass Criteria |
|------|--------|---------------|
| 1 | Reload into QGIS | Layer loads without errors |
| 2 | Inspect attributes | Required fields populated |
| 3 | Confirm geometry | Points/lines/polygons display correctly |
| 4 | Check coordinates | Sample lat/long within expected range |
| 5 | Validate file size | Reasonable for layer type (Section 12.5) |
| 6 | External JSON check | Valid JSON syntax (optional online validator) |

### 12.2 Reload into QGIS

1. **Layer → Add Layer → Add Vector Layer**
2. Select the exported `.geojson` file.
3. Click **Add**.
4. **Zoom to Layer** and compare to original working layer.

**Insert Screenshot Here:** Re-imported GeoJSON aligned with reference basemap

### 12.3 Inspect Attributes

1. Open attribute table on exported layer.
2. Confirm field names match expectations (case-sensitive in some systems).
3. Spot-check 5–10 random features against source records.

### 12.4 Confirm Geometry and Coordinates

1. Use **Identify Features** tool; click a feature and review coordinates.
2. For EPSG:4326, latitude should be near your region (e.g., 25–49 for continental US depending on location).
3. Longitude should be negative for western hemisphere US locations.

**Insert Screenshot Here:** Identify Features results showing lat/long

### 12.5 Check File Size

| Layer Type | Typical Size Guidance |
|------------|----------------------|
| Point layers (< 5,000 features) | Often < 5 MB |
| City/county boundaries | 1–20 MB depending on complexity |
| Detailed flood zones | May be large—simplify if > 50 MB |
| Nationwide datasets | Split to service area before export |

> **⚠️ WARNING**
> Files over **100 MB** may cause slow upload or rendering in web platforms. Simplify, clip to jurisdiction, or split layers.

### 12.6 Optional External Validation

- [geojson.io](https://geojson.io) — drag and drop file to preview
- [jsonlint.com](https://jsonlint.com) — verify JSON syntax
- QGIS **Log Messages** panel — review load warnings

### 12.7 Side-by-Side Comparison with Source Layer

Before deleting working layers:

1. Load **both** original (working) and exported GeoJSON layers.
2. Style them with contrasting outlines (red vs. blue).
3. Toggle visibility—boundaries should align exactly.
4. Compare feature counts in attribute tables.

**Insert Screenshot Here:** Two overlapping layers with slight offset indicating CRS error (bad example)

**Insert Screenshot Here:** Two overlapping layers perfectly aligned (good example)

### 12.8 Pre-Delivery Checklist (Sign-Off)

Print or complete digitally before submitting to Fusus administrator:

- [ ] All layers exported to EPSG:4326
- [ ] Filenames follow naming convention (Section 13)
- [ ] One geometry type per file
- [ ] Required attribute fields populated
- [ ] No invalid geometries (Fix Geometries run)
- [ ] File sizes within acceptable range
- [ ] GeoJSON reload test passed in QGIS
- [ ] Export log completed
- [ ] Original source data archived
- [ ] Peer review map check completed

**Insert Screenshot Here:** Completed pre-delivery checklist form

---

## 13. Preparing Files for Fusus

### 13.1 Naming Conventions

Use **PascalCase** or **camelCase** consistently. No spaces. Include descriptive layer name + `.geojson`.

| Layer | Recommended Filename |
|-------|---------------------|
| City limits | `CityLimits.geojson` |
| Fire hydrants | `FireHydrants.geojson` |
| Police districts | `PoliceDistricts.geojson` |
| Evacuation zones | `EvacuationZones.geojson` |
| Traffic cameras | `TrafficCameras.geojson` |

**Insert Screenshot Here:** Windows Explorer folder showing consistently named GeoJSON files

### 13.2 File Organization Recommendations

```
Fusus_Export_2026-07-23/
├── Boundaries/
│   ├── CityLimits.geojson
│   ├── CountyBoundaries.geojson
│   ├── FireDistricts.geojson
│   └── PoliceDistricts.geojson
├── Infrastructure/
│   ├── FireHydrants.geojson
│   ├── TrafficCameras.geojson
│   └── CriticalInfrastructure.geojson
├── Facilities/
│   ├── Hospitals.geojson
│   ├── Schools.geojson
│   └── PublicBuildings.geojson
├── Zones/
│   ├── EvacuationZones.geojson
│   ├── FloodZones.geojson
│   └── SchoolZones.geojson
└── README.txt
```

### 13.3 Handoff Package Contents

| Item | Description |
|------|-------------|
| GeoJSON files | One layer per file |
| README.txt | Export date, author, CRS, source data description |
| Source archive | Zip of original shapefiles (retained internally, not always sent) |
| Change log | What changed since last export |

### 13.4 Recommendations Summary

| Recommendation | Rationale |
|----------------|-----------|
| **One layer per file** | Simplifies Fusus layer management and updates |
| **Clear attribute names** | `hydrant_number` not `HYD_NO_1` |
| **Consistent naming** | Predictable filenames across exports |
| **Clean geometries** | Prevents import failures |
| **EPSG:4326** | Fusus-compatible coordinates |
| **UTF-8** | Proper display of names with accents |

### 13.5 Transfer Methods

Confirm with your Fusus administrator which delivery method is approved:

| Method | Notes |
|--------|-------|
| Secure file share (OneDrive, SharePoint) | Common for government agencies |
| SFTP upload | May require IT coordination |
| Ticket attachment | Use for small layer updates only |
| Direct Fusus admin upload | Admin imports on your behalf |

Include the export log and README in the same folder as GeoJSON files.

### 13.6 README.txt Template

```
Fusus GeoJSON Export Package
============================
Agency: [Agency Name]
Jurisdiction: [City/County]
Export Date: 2026-07-23
Exported By: [Name, Email]
QGIS Version: [e.g., 3.34.x]
Coordinate System: EPSG:4326 (WGS 84)

Files Included:
- CityLimits.geojson — Municipal boundary (source: City GIS, updated Jan 2026)
- FireHydrants.geojson — Active hydrants (source: Water Dept CSV)

Notes:
- FloodZones.geojson simplified for file size.
- Contact [email] for questions.
```

---

## 14. Recommended Attribute Fields

Use meaningful, stable field names. Prefer lowercase with underscores. Avoid spaces.

### 14.1 Field Naming Rules

| Rule | Good Example | Bad Example |
|------|--------------|-------------|
| No spaces | `zone_name` | `Zone Name` |
| Descriptive | `hydrant_number` | `field1` |
| Consistent casing | `district_id` throughout | Mixed `DistrictID`, `dist_id` |
| Avoid special chars | `owner` | `owner/name` |

### 14.2 Suggested Fields by Layer Type

#### Fire Hydrants (Point)

| Field | Type | Description |
|-------|------|-------------|
| id | String | Unique identifier |
| hydrant_number | String | Asset tag / inventory number |
| status | String | In service, out of service, unknown |
| owner | String | Water utility or municipality |
| flow_rate | Real | Flow in GPM if known |
| notes | String | Free-text remarks |

#### City Limits (Polygon)

| Field | Type | Description |
|-------|------|-------------|
| name | String | City or municipality name |
| county | String | County name |
| population | Integer | Optional demographic context |
| jurisdiction | String | City, town, village, consolidated |

#### Fire Districts (Polygon)

| Field | Type | Description |
|-------|------|-------------|
| district_id | String | Official district code |
| name | String | District display name |
| agency | String | Fire department name |
| dispatch_zone | String | CAD zone if applicable |

#### Police Districts (Polygon)

| Field | Type | Description |
|-------|------|-------------|
| district_id | String | Beat/precinct/sector ID |
| name | String | Display name |
| precinct | String | Parent precinct if applicable |

#### Traffic Cameras (Point)

| Field | Type | Description |
|-------|------|-------------|
| id | String | Unique camera ID |
| location | String | Intersection or address description |
| status | String | Active, inactive, maintenance |
| direction | String | Compass direction of view |
| url | String | Stream URL if integrated in Fusus |

#### Schools (Point)

| Field | Type | Description |
|-------|------|-------------|
| id | String | State or district school ID |
| name | String | School name |
| school_type | String | Elementary, middle, high, etc. |
| district | String | School district name |

#### Evacuation Zones (Polygon)

| Field | Type | Description |
|-------|------|-------------|
| zone_id | String | Official zone identifier |
| zone_name | String | Human-readable name |
| status | String | Active, drill, inactive |
| notes | String | Special instructions |

#### Hospitals (Point)

| Field | Type | Description |
|-------|------|-------------|
| id | String | Facility identifier |
| name | String | Hospital name |
| address | String | Street address |
| trauma_level | String | Trauma center designation if applicable |

#### Critical Infrastructure (Point/Polygon)

| Field | Type | Description |
|-------|------|-------------|
| id | String | Unique ID |
| name | String | Asset name |
| infra_type | String | Substation, dam, tower, etc. |
| criticality | String | High, medium, low |
| owner | String | Responsible entity |

#### Custom POI (Point)

| Field | Type | Description |
|-------|------|-------------|
| id | String | Unique ID |
| name | String | Display name |
| category | String | Staging, LZ, partner, etc. |
| notes | String | Additional context |

**Insert Screenshot Here:** Attribute table example for FireHydrants with recommended fields populated

### 14.3 Field Type Guidance

| QGIS Field Type | Use For | Avoid For |
|-----------------|---------|-----------|
| String (Text) | Names, IDs with leading zeros, statuses | Numeric calculations |
| Integer | Counts, whole numbers | Decimal values |
| Real (Float) | Coordinates, flow rates, acreage | Unique identifiers |
| Date / DateTime | Last inspection date | Free-text dates like "TBD" |
| Boolean | true/false flags | Multi-state statuses (use String) |

### 14.4 Mapping Attributes to Fusus Display

Fusus administrators may map GeoJSON attributes to pop-up fields, search, or filters. Provide a mapping sheet when submitting new layer types:

| GeoJSON Field | Fusus Display Label | Show in Pop-up | Searchable |
|---------------|---------------------|----------------|------------|
| hydrant_number | Hydrant # | Yes | Yes |
| status | Status | Yes | Yes |
| flow_rate | Flow (GPM) | Yes | No |
| notes | Notes | Yes | No |

**Insert Screenshot Here:** Example attribute mapping table submitted with layer package

---

## 15. Troubleshooting

### 15.1 Quick Reference

| Problem | Likely Cause | Solution |
|---------|--------------|----------|
| Layer in wrong location | CRS mismatch | Assign correct CRS; reproject to EPSG:4326 |
| Empty export file | No features / filter applied | Clear selection; check attribute filters |
| Invalid geometries | Topology errors | Run Fix Geometries |
| Missing attributes | Fields not selected on export | Re-export with all required fields |
| Huge file size | Over-detailed polygons | Simplify, clip, dissolve |
| Slow QGIS rendering | Too many features / complex polygons | Simplify; turn off labels |
| Layer won't load | Corrupt file or wrong format | Re-export; validate JSON |
| Labels missing in Fusus | Labels are QGIS-only | Configure labeling in Fusus, not GeoJSON |

### 15.2 CRS Mismatch

**Symptoms:** Layer appears near Null Island (0,0), in Africa, or shifted hundreds of meters.

**Resolution:**

1. Identify true source CRS from metadata or data provider.
2. **Set Layer CRS** to source CRS temporarily if unknown.
3. **Reproject Layer** to EPSG:4326.
4. Re-export.

**Insert Screenshot Here:** Layer shifted vs. correctly aligned basemap (before/after)

### 15.3 Empty Export

**Symptoms:** GeoJSON file is 0 KB or contains `"features": []`.

**Resolution:**

- Confirm layer has features in attribute table.
- Disable **Save only selected features** unless intentional.
- Check spatial filter on export dialog.
- Ensure editing session was saved before export.

### 15.4 Invalid Geometries

**Symptoms:** Export warning; Fusus rejects file; missing random polygons.

**Resolution:**

1. **Fix Geometries** processing tool.
2. Delete irreparable features after manual review.
3. Re-validate (Section 12).

### 15.5 Missing Attributes

**Symptoms:** Fields blank in Fusus; columns missing entirely.

**Resolution:**

- Re-export without restrictive field selection.
- Verify source data had values (not NULL).
- Check for field name truncation in shapefile (10-character limit)—rename in QGIS before export.

### 15.6 Huge File Sizes

**Resolution:**

- **Simplify** polygons.
- **Clip** to city/county extent.
- Remove unused attributes.
- Reduce coordinate precision to 6 decimals.
- Split into multiple thematic layers.

### 15.7 Slow Rendering

**Resolution:**

- Toggle off unnecessary layers.
- Use simplified copies for editing.
- Disable labels during heavy editing.
- Work at appropriate map scale.

### 15.8 Layer Won't Load

**Resolution:**

- Open file in text editor; confirm valid JSON.
- Check for trailing commas or corrupted download.
- Re-export from QGIS.
- Confirm file extension is `.geojson`.

### 15.9 Labels Missing in Fusus

**Explanation:** GeoJSON stores attributes, not QGIS label settings. Configure pop-ups and labels in Fusus using attribute fields such as `name` or `zone_id`.

### 15.10 CSV Import Shows Points in a Line

**Cause:** Latitude and longitude columns swapped, or CSV uses projected coordinates but was assigned EPSG:4326.

**Fix:** Re-import with correct X/Y assignment and CRS.

### 15.11 Characters Display as Garbled Text (Ã, â)

**Cause:** Encoding mismatch—source was Latin-1 but exported without UTF-8.

**Fix:** Re-export with **UTF-8** encoding. Open CSV source in Notepad++ and convert to UTF-8 before import if needed.

### 15.12 Features Disappear After Simplification

**Cause:** Simplify tolerance too aggressive; small polygons collapsed.

**Fix:** Revert to backup layer; use smaller tolerance or simplify only large features via filtered processing.

### 15.13 QGIS Crashes During Export

**Cause:** Very large layers, insufficient RAM, or antivirus scanning output file.

**Fix:** Simplify/clip first; export to local disk (not network drive); close other applications; update QGIS to latest patch.

**Insert Screenshot Here:** Processing progress bar for large export operation

---

## 16. Best Practices

### 16.1 Data Management

| Practice | Detail |
|----------|--------|
| **Keep polygons simple** | Simplify for web; maintain separate master copy if needed |
| **Remove unused fields** | Smaller files, clearer Fusus attribute mapping |
| **Use meaningful names** | Files, fields, and feature values |
| **Validate before export** | Section 12 checklist every time |
| **Retain original source data** | Never overwrite authoritative shapefiles |
| **Maintain version history** | Date-stamped export folders and change logs |
| **Document sources** | Record where data came from and export date |
| **One geometry type per file** | Do not mix points and polygons |
| **Agree on conventions** | Agency-wide naming and field standards |

### 16.2 Quality Control Workflow

```mermaid
flowchart TD
    A[Source Data] --> B[Import & Verify CRS]
    B --> C[Edit / Clean]
    C --> D[Peer Review Map]
    D --> E{Issues Found?}
    E -->|Yes| C
    E -->|No| F[Export GeoJSON EPSG:4326]
    F --> G[Validate Reload]
    G --> H{Pass?}
    H -->|No| C
    H -->|Yes| I[Deliver to Fusus Admin]
    I --> J[Archive Project & Source]
```

### 16.3 Security and Sensitive Data

- Confirm data sharing agreements before exporting utility or critical infrastructure layers.
- Remove sensitive attributes (security details, contact PII) unless approved.
- Use agency-approved storage and transfer methods for handoff.

**Insert Screenshot Here:** Example QC sign-off sheet or ticket template for Fusus layer submission

### 16.4 Monthly / Quarterly Update Workflow

For agencies that refresh Fusus layers on a schedule:

```mermaid
flowchart LR
    A[Receive Updated Source] --> B[Archive Previous Export]
    B --> C[Open Saved QGIS Project]
    C --> D[Replace or Update Source Layers]
    D --> E[Run QC Checklist]
    E --> F[Export & Validate]
    F --> G[Submit to Fusus Admin]
    G --> H[Update Export Log & Version Folder]
```

1. Create dated export folder: `Export_2026-Q3`.
2. Never overwrite previous export without backup.
3. Document changes in README (new hydrants, boundary annexation, etc.).

### 16.5 Training Recommendations for New Staff

| Week | Activity |
|------|----------|
| 1 | Install QGIS; complete Sections 1–4 of this SOP |
| 2 | Import shapefile and CSV; practice zoom, identify, attribute table |
| 3 | Digitize practice points and one polygon; save project |
| 4 | Full workflow: import → clean → export → validate one layer |
| 5 | Supervised export of production layer with peer review |

**Insert Screenshot Here:** Training checklist for new GIS staff

---

## 17. Appendix

### 17.1 Useful QGIS Keyboard Shortcuts (Windows)

| Shortcut | Action |
|----------|--------|
| `Ctrl + Shift + V` | Add Vector Layer |
| `Ctrl + E` | Toggle Editing |
| `Ctrl + S` | Save Layer Edits (when editing) |
| `Ctrl + Z` | Undo (while editing) |
| `Ctrl + F` | Pan map (hold and drag) |
| `Ctrl + Scroll` | Zoom in/out |
| `F6` | Open Attribute Table |
| `Ctrl + Shift + D` | Duplicate Layer |
| `Del` | Delete selected feature (while editing) |
| `Ctrl + .` | Open Processing Toolbox |

### 17.2 Common GIS Terminology

| Term | Definition |
|------|------------|
| **Vector** | GIS data stored as points, lines, or polygons |
| **Raster** | Grid-based data (imagery, elevation)—not typical Fusus export |
| **Attribute** | Non-spatial information linked to a feature (columns in table) |
| **Feature** | A single point, line, or polygon record |
| **CRS / SRS** | Coordinate Reference System / Spatial Reference System |
| **EPSG** | Registry code for coordinate systems (e.g., 4326) |
| **Reproject** | Transform coordinates from one CRS to another |
| **Digitize** | Draw new features on screen |
| **Topology** | Spatial relationships; invalid topology causes geometry errors |
| **Shapefile** | Legacy Esri vector format (.shp) |
| **GeoJSON** | JSON-based open format for geographic features |
| **Feature Service** | Web endpoint serving GIS features (ArcGIS REST) |

### 17.3 Helpful QGIS Plugins

| Plugin | Purpose |
|--------|---------|
| **QuickMapServices** | Easy basemaps (Google, ESRI, OSM) for reference |
| **QuickOSM** | Download OpenStreetMap features |
| **Geometry Checker** | Advanced geometry validation |
| **Field Sync** | Field naming and synchronization helpers |
| **DB Manager** | Database connections if using PostGIS enterprise workflows |

Install via **Plugins → Manage and Install Plugins**.

**Insert Screenshot Here:** QGIS Plugin Manager with recommended plugins listed

### 17.4 Useful Online Resources

| Resource | URL | Use |
|----------|-----|-----|
| QGIS Documentation | [https://docs.qgis.org](https://docs.qgis.org) | Official manuals and tutorials |
| QGIS Training Manual | [https://docs.qgis.org/latest/en/docs/training_manual/](https://docs.qgis.org/latest/en/docs/training_manual/) | Step-by-step exercises |
| GeoJSON Specification | [https://geojson.org](https://geojson.org) | Format standard |
| EPSG Registry | [https://epsg.io](https://epsg.io) | Look up coordinate systems |
| FEMA NFHL | [https://www.fema.gov/flood-maps/national-flood-hazard-layer](https://www.fema.gov/flood-maps/national-flood-hazard-layer) | Flood zone source data |
| Census TIGER/Line | [https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html) | US boundaries |
| geojson.io | [https://geojson.io](https://geojson.io) | Quick visual validation |

### 17.5 Document Maintenance

To keep this SOP current:

1. Update **Revision History** when procedures change.
2. Increment **Version** number (major for workflow changes, minor for clarifications).
3. Replace **Insert Screenshot Here** placeholders with actual screenshots when available.
4. Review annually or when Fusus import requirements change.
5. Store master copy in agency document repository; working copy in `docs/sop/`.

### 17.6 Sample GeoJSON Structure (Reference)

Understanding the file structure helps when troubleshooting validation errors:

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "id": "FH-001",
        "hydrant_number": "1234",
        "status": "In Service"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-82.123456, 27.654321]
      }
    }
  ]
}
```

> **📌 NOTE**
> GeoJSON coordinates are **[longitude, latitude]** order—not latitude first. This is a frequent source of confusion when reading raw files.

### 17.7 Glossary of File Extensions

| Extension | Type |
|-----------|------|
| `.qgz` | QGIS project file (compressed) |
| `.qgs` | QGIS project file (uncompressed, older) |
| `.shp` | Esri shapefile geometry |
| `.dbf` | Shapefile attributes |
| `.prj` | Shapefile CRS definition |
| `.geojson` / `.json` | GeoJSON |
| `.kml` / `.kmz` | Keyhole Markup Language |
| `.gdb` | Esri File Geodatabase folder |
| `.csv` | Comma-separated values |
| `.qml` | QGIS layer style file |

### 17.8 Related Internal Documents

| Document ID | Title | Relationship |
|-------------|-------|--------------|
| SOP-GIS-001 | This document | GeoJSON creation in QGIS |
| — | Fusus Layer Import Guide | Admin-side import (if available) |
| — | Agency GIS Data Standards | Field naming and source authority |

Update the table above when companion documents are published.

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Author | | | |
| GIS Lead Reviewer | | | |
| Fusus Administrator | | | |
| Operations Manager | | | |

---

*End of Document — SOP-GIS-001 v1.0*
