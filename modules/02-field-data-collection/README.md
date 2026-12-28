# Module 2: Field Data Collection

## Documenting Typhoon Damage Using ESRI Field Tools

**Duration:** 2-3 days  
**Prerequisites:** Module 1 (ArcGIS Online Basics)  
**Setting:** Red Building and surrounding community infrastructure

---

## Overview

This module teaches you how to collect, document, and share field data using mobile GIS tools. You'll learn through a real-world scenario: documenting damage from the [October 2025 typhoon](https://www.kyuk.org/public-safety/2025-10-14/typhoon-leaves-flooded-alaska-villages-facing-a-storm-recovery-far-tougher-than-most) that impacted Quinhagak and surrounding communities.

By the end of this module, you'll be able to collect accurate geographic data in the field, even without internet connection, and create maps that support community decision-making.

<div align="center">
  <img src="../../assets/images/halon.jpg" 
       alt="Storm surge flooding boardwalks in Tuntutuliak" 
       width="750"
       style="max-width: 100%; border-radius: 4px;">
  <p><strong>Typhoon Damage in Tuntutuliak</strong><br>
  <em>Storm surge seen flooding boardwalks on Oct. 12, 2025. Photo courtesy of Phillip Charlie via Charity Qalutaq Blanchett and the Alaska Beacon.</em></p>
</div>
---

## Learning Objectives

By the end of this module, you will be able to:

1. ✅ Design and deploy a mobile damage survey using **Survey123** and **ArcGIS Field Maps**
2. ✅ Collect geotagged photos, videos, and damage assessments directly from the field
3. ✅ Work offline using downloaded map areas
4. ✅ **Set up and operate Emlid Reach RS3 DGNSS** for centimeter-level accuracy
5. ✅ **Understand and apply datums, coordinate systems, and projections**
6. ✅ **Select survey locations based on community needs and project requirements**
7. ✅ **Collect ground control points (GCPs) for drone mapping**
8. ✅ **Use OPUS post-processing for establishing permanent control points**
9. ✅ **Transfer data between Garmin GPS devices and ArcGIS Pro**
10. ✅ **Understand handheld GPS accuracy limitations compared to DGNSS**
11. ✅ Sync collected data to **ArcGIS Online**
12. ✅ Publish results using **ArcGIS Dashboards** or **StoryMaps**

---

## Real-World Scenario

**The Challenge:** After the October 2025 typhoon, the land manager must document damage to critical infrastructure and subsistence areas. This information will be shared with the Qanirtuuq Incorporated Board, Nalaquq technicians, and state emergency partners.

**What to Document:**
- Damage to roads, airstrip, docks, and public buildings
- Erosion and flooding along the Qanirtuuq River and coast
- Impacts to subsistence areas (fish camps, drying racks, berry patches)

**The Goal:** Create a comprehensive damage assessment layer that supports recovery planning and funding requests.

---

## Tools You'll Use

### Software & Apps
- **Survey123** (online) - Design custom surveys
- **Survey123** (mobile) - Fill out surveys in the field
- **ArcGIS Field Maps** (mobile) - Collect and map data
- **ArcGIS Online** (web) - Manage and share data
- **ArcGIS Dashboards** - Visualize collected data
- **ArcGIS StoryMaps** - Tell the recovery story

### Hardware
- Smartphone or tablet (iOS or Android)
- **Emlid Reach RS3** GNSS receiver
- **Garmin handheld GPS** (GPSMAP 67i or similar)
- Starlink Roam kit for field connectivity

### Required License
- ArcGIS Online Creator or Field Worker license

---

## Module Contents

### 📖 Lessons

**🆕 Start Here:** [**Field Data Collection Terminology**](./lessons/terminology.md)
   - Key terms explained at 8th grade reading level
   - DGNSS, Datums, GCPs, RTK, Coordinate Systems
   - Quick reference guide for all GPS/survey concepts

1. [**Survey Design Fundamentals**](./lessons/01-survey-design.md)
   - Understanding survey questions and field types
   - Creating forms in Survey123 Connect
   - Adding photos, videos, and GPS locations

2. [**Offline Map Preparation**](https://www.esri.com/training/catalog/5fd937612d92684528c560c6/take-your-web-maps-offline-with-arcgis-field-maps/)
   - Creating offline map areas in Field Maps Designer
   - Downloading maps for field use
   - Managing storage and updates

3. [**🆕 DGNSS Field Data Collection**](./lessons/03-dgnss-field-collection.md)
   - **Complete Emlid Reach RS3 field training guide**
   - Base station and rover setup procedures
   - Real field scenarios: SWOT ground truthing, Nunalleq datums
   - Survey site selection based on community needs
   - Choosing the right tool (Survey123/Emlid Flow/Field Maps)
   - Coordinate systems and projections workflows
   - OPUS post-processing and data management

4. [**🆕 Handheld Garmin GPS Data Collection**](./lessons/04-handheld-garmin-collection.md)
   - **Understanding accuracy limitations vs DGNSS**
   - Collecting waypoints and tracks on Garmin devices
   - Using Garmin Basecamp software
   - GPX file format and conversions
   - Bidirectional data transfer (Garmin ↔ ArcGIS Pro)
   - Converting ArcGIS layers to GPX
   - Installing BirdsEye satellite imagery
   - When to use handheld GPS vs DGNSS

4b. [**🆕 Loading Placenames, Trails, and Other Data onto a Garmin Handheld**](./lessons/04b-placenames-to-garmin.md)
   - **Illustrated step-by-step guide with a [video walkthrough](https://youtu.be/0yBIUm6zAPk)**
   - ArcGIS Pro: trim fields with Export Features, export with Layer to KML
   - Install BaseCamp, import the KML, and send placenames to the Garmin
   - **One workflow for placenames, trails, routes, and other points and lines in KML, KMZ, or GPX format**
   - BaseCamp-only path for anyone who already has a KML, KMZ, or GPX file
   - Sending trails and routes the same way

5. **Field Data Collection Techniques** *(In Development - Don't start yet)*
   - Best practices for consistent data collection
   - Taking useful field photos
   - Recording detailed observations

6. [**Data Synchronization**](https://doc.arcgis.com/en/arcgis-online/manage-data/take-maps-offline.htm)
   - Syncing offline data to ArcGIS Online
   - Troubleshooting sync issues
   - Managing data conflicts

7. **Visualization & Storytelling** *(In Development - Don't start yet)*
   - Creating dashboards with real-time updates
   - Building Story Maps with before/after imagery
   - Sharing maps with community partners

---

## 🎥 Video Tutorials

**📺 [Complete Video Index](./videos/video-index.md)** - Organized by topic and skill level

### Essential Videos

#### Survey123 & Field Maps
- [**Survey123 Basics**](https://mediaspace.esri.com/playlist/details/1_6l4iepo8/categoryId/238781803) (5 min)
- [**Field Maps Walkthrough**](https://www.esri.com/en-us/arcgis/products/arcgis-field-maps/resources#settingup) (12 min)
- [**Creating Your First Survey**](https://survey123.arcgis.com/share/f2093d08a49a4cb79d4093c1ba57a859) (5 min)

#### 🆕 DGNSS / Emlid Reach RS3 (Required for high-accuracy work)
- **[Reach RS3 Base and Rover Setup](https://www.youtube.com/watch?v=6Ju4bLvkdRc) (8 min) - MUST WATCH**
- [**What is a Differential GPS?**](https://www.youtube.com/watch?v=8DAImUwJ_gE) (2 min)
- [**Emlid RS3 Documentation**](https://docs.emlid.com/reachrs3/) - Complete reference
- [**Emlid Flow App Guide**](https://docs.emlid.com/emlid-flow/survey-with-ef/points/collector/)
- [**OPUS Workflow**](https://docs.emlid.com/reachrs3/base-setup/determining-base-position/online-post-processing-services/opus-workflow/)

#### 🆕 Garmin Handheld GPS
- **[Transferring Placenames to Garmin](https://youtu.be/0yBIUm6zAPk) (6 min)**: ArcGIS Pro → KML → BaseCamp → Garmin ([chapter links](./lessons/04b-placenames-to-garmin.md#video-walkthrough))

#### Integration & Advanced
- [**Survey123 + RS3 Integration**](https://docs.emlid.com/reachrs3/integration/arcgis-survey123/)
- [**Skydio X10 Drone RTK**](https://docs.emlid.com/reachrs3/integration/skydio-rtk/)
- [**Publishing Dashboards**](./videos/07-dashboard.md) (25 min)

*Note: Video links include transcripts and captions. See [Complete Video Index](./videos/video-index.md) for 20+ organized tutorials.*

---

## 🛠️ Hands-On Activities

### Activity 1: Survey Design
**Time:** 45 minutes

Create a damage assessment survey form with these fields:
- Date (auto-generated)
- Location (geopoint)
- Asset Type (building, road, dock, fish camp, other)
- Damage Severity (minor, moderate, severe, destroyed)
- Comments (text)
- Photos/Videos (image upload)

**Deliverable:** Published survey form accessible in mobile app

[📋 Activity Instructions](./activities/activity-01-survey-design.md) | [✅ Checklist](./activities/activity-01-checklist.md)

---

### Activity 2: Offline Map Creation (Not Finished)
**Time:** 30 minutes

Build offline map areas for:
- Quinhagak village
- Old airstrip area  
- Coastal camps and docks

**Deliverable:** Downloaded offline maps ready for field use

[📋 Activity Instructions](./activities/activity-02-offline-maps.md)

---

### Activity 3: Practice Field Collection (Not finished)
**Time:** 2 hours

Conduct a practice survey around the Red Building:
- Collect **10 field points** minimum
- Include photos for each point
- Document at least one example each of: building, infrastructure, erosion
- Use Emlid Reach RS3 if available

**Deliverable:** Synchronized field data with complete attributes

[📋 Activity Instructions](./activities/activity-03-field-practice.md) | [📊 Sample Data](./activities/sample-data/)

---

### Activity 4: Create a Recovery StoryMap (Not Finished)
**Time:** 1.5 hours

Build a community-facing map showing:
- Collected damage points
- Before/after imagery using Esri Wayback
- Photos and descriptions
- Recovery priorities

**Deliverable:** Published StoryMap titled "Quinhagak Typhoon Damage (2025)"

[📋 Activity Instructions](./activities/activity-04-storymap.md) | [🎨 Design Templates](./activities/storymap-templates/)

---

### Activity 5: Garmin Data Transfer Workshop
**Time:** 180 minutes
**Training Date:** November 13, 2025

**The Task:** Learn complete workflows for transferring data between Garmin handheld GPS devices, ArcGIS Pro, and ArcGIS Online

This hands-on workshop covers:
1. **Garmin → GIS workflow:**
   - Extract GPX from Garmin 67i containing SAR winter trails
   - Install and use Garmin Basecamp
   - Convert GPX to ArcGIS Pro layers
   - Edit symbology and trail segments
   - Export back to GPX
   - Load to another Garmin device

2. **ArcGIS Online → Garmin workflow:**
   - Clone the Quinhagak Yuuyaraq Place Names layer
   - (Collected by Joe Pleasant for NVK Elder Place Name project, 1990)
   - Convert to GPX format
   - Edit symbology in Basecamp
   - Load to Garmin device

3. **BirdsEye satellite imagery:**
   - Download high-resolution satellite imagery in Basecamp
   - Load to both Garmin devices for the Quinhagak Traditional Land Use Area

**Real-World Data:**
- Winter trails marked by Quinhagak Search and Rescue volunteers
- Placenames: https://services6.arcgis.com/HDgSl3KvKJMed1UY/arcgis/rest/services/Quinhagak_Yuuyaraq_Place_Names/FeatureServer

**Deliverable:** Both Garmin devices loaded with trails, placenames, and satellite imagery; edited data saved in ArcGIS Pro project

[📋 Activity Instructions](./activities/activity-05-garmin-data-transfer.md)

---

### Activity 6: SWOT Satellite Ground Truthing
**Time:** 4-6 hours
**Training Date:** November 23, 2025

**The Task:** Collect high-accuracy water level measurements at the boat harbor to ground-truth NASA's SWOT (Surface Water and Ocean Topography) satellite data for the NSF Qanirtuuq River avulsion risk modeling project.

This hands-on activity covers:
1. **Planning around satellite passes:**
   - Using SWOT pass time schedules
   - Timing field work for data collection windows

2. **Base station calibration:**
   - Setting up temporary datum with proper settling time (60+ minutes)
   - Understanding temporary vs permanent datums

3. **High-accuracy water level collection:**
   - Collecting centimeter-accurate water surface elevations
   - Multiple points per satellite pass
   - Documenting conditions affecting readings

4. **Post-processing workflow:**
   - Exporting shapefiles from Emlid Flow
   - OPUS/OPURS correction for highest accuracy

**Real-World Impact:**
- Your measurements help NASA calibrate SWOT satellite for Arctic regions
- Data supports avulsion risk modeling for Quinhagak flood planning
- Local contribution to global climate research

**Deliverable:** OPUS-corrected shapefile with water level measurements, field notes, photos, and metadata

[📋 Activity Instructions](./activities/activity-06-swot-ground-truthing.md)

---

## 📚 Resources

### Official Documentation

#### ESRI Resources
- [ArcGIS Field Maps Fundamentals](https://www.esri.com/training/catalog/5e6f5b3011d36d0a34b556c3/arcgis-field-maps-fundamentals/) - Esri Training
- [Survey123 Training Resources](https://www.esri.com/en-us/arcgis/products/arcgis-survey123/resources?rmedium=www_esri_com_EtoF&rsource=/en-us/arcgis/products/survey123/resources) - Additional Survey 123 Resources
- [Survey123 Gallery & Templates](https://doc.arcgis.com/en/survey123/get-started/whatissurvey123.htm) - Survey 123 Official Documentation
- [Offline Collection Guide](https://doc.arcgis.com/en/field-maps/help/offline.htm) - Field Maps documentation
- [ArcGIS Dashboards Overview](https://www.esri.com/en-us/arcgis/products/arcgis-dashboards/overview)
- [Esri Wayback Imagery](https://livingatlas.arcgis.com/wayback/) - Historical satellite images

#### 🆕 DGNSS / High-Accuracy GPS
- [**Emlid Reach RS3 Complete Documentation**](https://docs.emlid.com/reachrs3/) - Primary reference
- [**Base Station Setup Guide**](https://docs.emlid.com/reachrs3/base-setup/)
- [**Choosing Base Setup Method**](https://docs.emlid.com/reachrs3/base-setup/choosing-base-setup-method/)
- [**NOAA OPUS Service**](https://www.ngs.noaa.gov/OPUS/) - Precise positioning
- [**NGS Datums and Coordinate Systems**](https://geodesy.noaa.gov/datums/)
- [**NOAA Geodetic Toolkit**](https://geodesy.noaa.gov/TOOLS/) - Alaska resources

#### 🆕 Handheld Garmin GPS
- [**Garmin Basecamp Software**](https://www.garmin.com/en-US/software/basecamp/) - Free download
- [**GPSMAP 67i User Manual**](https://www8.garmin.com/manuals/webhelp/GPSMAP67i/EN-US/)
- [**GPX to Features Tool**](https://pro.arcgis.com/en/pro-app/latest/tool-reference/conversion/gpx-to-features.htm) - ArcGIS Pro
- [**Features to GPX Tool**](https://pro.arcgis.com/en/pro-app/latest/tool-reference/conversion/features-to-gpx.htm) - ArcGIS Pro
- [**BirdsEye Satellite Imagery**](https://www.garmin.com/en-US/p/10451) - Garmin support

### Quick Reference Guides
- [📄 **Field Data Collection Terminology**](./lessons/terminology.md) - **Start here for definitions**
- [📄 Survey123 Field Types Cheat Sheet](https://doc.arcgis.com/en/survey123/browser/create-surveys/quickreferencecreatesurveys.htm)
- [📄 How a GPS works](https://geospatial.trimble.com/en/resources/blog/gps-101-learn-how-gps-works)
- [📄 Upload Types for Survey 123](https://doc.arcgis.com/en/survey123/browser/create-surveys/mediafiles.htm)
- [📄 Emlid RS3 Quick Start](https://docs.emlid.com/reachrs3/quickstart/) - Field setup checklist

### Sample Forms
- [Lost Person Behavior Form](https://arcg.is/0TrnDv0) 

---

## 📝 Assessment

To complete this module, you must:

1. ✅ Complete and publish a Survey123 form to ArcGIS Online
2. ✅ Collect a minimum of **10 field points** with complete attributes and photos
3. ✅ Publish a **StoryMap** or **Dashboard** visualizing collected data
4. ✅ Submit a brief report summarizing your work on this project in a professional email

### Reflection Questions for the Report (Not Finished)

Your reflection report should address:

1. What are the advantages of using mobile GIS tools after a disaster?
2. How can damage mapping support Yup'ik-led recovery and planning?
3. How would you adapt this workflow for other events (erosion, flooding, future storms)?
4. What challenges did you face during field data collection?
5. How might this approach help preserve traditional knowledge?

[📄 Assessment Rubric](./assessment/rubric.md) |

---

## 💡 Tips for Success

### Survey Design
- Keep field names short and clear (`damage_type`, `severity`, `photo`)
- Test your survey before going to the field
- Include helpful hints in question descriptions
- Make required fields obvious

### 🆕 DGNSS / High-Accuracy GPS
- **Always record base station coordinates** - Take photo and write it down
- **Measure antenna heights carefully** - Use tape measure, not estimates
- **Level your equipment** - Check bubble level before starting
- **Wait for "Fix" solution** - Don't collect points on Float or Single
- **Manually enter known point coordinates** - Don't rely on auto-positioning
- **Document everything** - Photos, notes, conditions, setup details

### Offline Workflows
- Download maps while connected to Wi-Fi
- Verify map scale and detail levels
- Test offline sync before leaving town
- Carry backup power for devices

### Field Photography
- Take multiple angles of each site
- Include reference objects for scale
- Label photos with short descriptions
- Keep lens clean (especially in rain/snow)

### Data Quality
- Be consistent in how you classify damage
- Fill out all required fields completely
- Double-check coordinates and accuracy
- Review data before syncing
- Verify datum and coordinate system match project requirements

---

## 🔧 Troubleshooting

### Common Issues

**Survey won't download to mobile device**
- Check internet connection
- Verify you're signed in to the correct account
- Try refreshing the survey list
- [See detailed guide →](./troubleshooting/survey-download.md)

**GPS accuracy is poor (>5 meters)**
- Move away from buildings and trees
- Wait for more satellites (15+ recommended)
- Consider using external GNSS receiver
- [See detailed guide →](./troubleshooting/gps-accuracy.md)

**Data won't sync to ArcGIS Online**
- Check internet connectivity
- Verify storage space on device
- Check for conflicting edits
- [See detailed guide →](./troubleshooting/sync-issues.md)

**Offline maps are too large to download**
- Reduce the map extent/area
- Lower the detail level
- Remove unnecessary layers
- [See detailed guide →](./troubleshooting/offline-storage.md)

[📋 Full Troubleshooting Guide](./troubleshooting/README.md)

---

## 🌟 Real-World Applications

This workflow can be adapted for many community needs:

- **Erosion monitoring** along rivers and coastlines
- **Infrastructure inspections** (roads, buildings, docks)
- **Subsistence resource mapping** (fish camps, berry patches, hunting areas)
- **Cultural site documentation** (with appropriate permissions)
- **Search and rescue** coordination
- **Flood damage assessment**
- **Wildlife observation** tracking

---

## 📂 Module Files

```
module-02-field-data-collection/
├── README.md (this file)
├── lessons/
│   ├── 01-survey-design.md
│   ├── 02-offline-maps.md
│   ├── 03-dgnss-field-collection.md
│   ├── 04-handheld-garmin-collection.md
│   ├── 04b-placenames-to-garmin.md
│   ├── 05-field-techniques.md
│   ├── 06-data-sync.md
│   ├── 07-visualization.md
│   └── terminology.md
├── videos/
│   ├── video-index.md
│   └── transcripts/
├── activities/
│   ├── activity-01-survey-design.md
│   ├── activity-02-offline-maps.md
│   ├── activity-03-field-practice.md
│   ├── activity-04-storymap.md
│   ├── activity-05-garmin-data-transfer.md
│   ├── activity-06-swot-ground-truthing.md
│   └── sample-data/
├── resources/
│   ├── samples/
│   ├── cheat-sheets/
│   └── references/
├── assessment/
│   ├── rubric.md
│   └── submission-template.md
└── troubleshooting/
    └── README.md
```

---

## Next Steps

After completing this module:

- ✨ **Continue to:** [Module 3: Digitizing Paper Maps](../03-digitizing-paper-maps/)
- 🔄 **Review:** [Module 1: ArcGIS Online Basics](../01-arcgis-online-basics/)
<!-- - 📚 **Explore:** [Case Study: Typhoon Damage 2025](../../case-studies/typhoon-damage-2025/) -->

---

## Instructor Notes

[📖 View instructor-specific notes and teaching tips](./instructor-notes.md)

---

**Module Version:** 1.0  
**Last Updated:** October 2025  
**Maintainer:** Nalaquq Training Team