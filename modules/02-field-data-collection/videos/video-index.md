# Module 02 Videos

**Module:** Field Data Collection
**Total Videos:** 20+
**Formats:** YouTube, ESRI Training, Emlid Documentation

---

## Survey123 & Field Maps

### Getting Started
- [**Survey123 Basics**](https://mediaspace.esri.com/playlist/details/1_6l4iepo8/categoryId/238781803) - 5 min
  - Introduction to Survey123 platform
  - Creating your first survey

- [**Field Maps Walkthrough**](https://www.esri.com/en-us/arcgis/products/arcgis-field-maps/resources#settingup) - 12 min
  - Overview of Field Maps capabilities
  - Basic navigation and features

### Hands-On Demonstrations
- [**Creating Your First Survey**](https://survey123.arcgis.com/share/f2093d08a49a4cb79d4093c1ba57a859) - 5 min
  - Step-by-step survey creation
  - Question types and configuration

- [**Downloading Offline Maps**](./04-offline-maps.md) - 10 min
  - Preparing maps for offline use
  - Managing offline areas

- [**Collecting Data in the Field**](./05-field-collection.md) - 18 min
  - Best practices for field data collection
  - Photo documentation techniques

- [**Publishing a Damage Assessment Dashboard**](./07-dashboard.md) - 25 min
  - Creating real-time dashboards
  - Visualizing collected data

### Advanced Topics
- [**Working Without Internet**](./08-offline-workflows.md) - 8 min
  - Offline workflow strategies
  - Syncing and troubleshooting

- [**Quality Control for Field Data**](./09-quality-control.md) - 10 min
  - Data validation techniques
  - Ensuring accuracy and completeness

---

## DGNSS & High-Accuracy GPS

### Emlid Reach RS3

#### Setup & Configuration
- [**Reach RS3 Base and Rover Setup and Config**](https://www.youtube.com/watch?v=6Ju4bLvkdRc) - 8 min
  - **MUST WATCH** before field work
  - Complete setup walkthrough
  - Base station and rover configuration
  - Emlid Flow app basics

- [**What is a Differential GPS?**](https://www.youtube.com/watch?v=8DAImUwJ_gE) - 2 min
  - Concept explanation
  - Why DGNSS is more accurate than regular GPS
  - Real-world applications

#### Official Documentation (Video Guides Included)

- [**Emlid RS3 Documentation Homepage**](https://docs.emlid.com/reachrs3/)
  - Complete reference guide
  - Includes video tutorials throughout
  - Troubleshooting guides

- [**Base Station Setup**](https://docs.emlid.com/reachrs3/base-setup/)
  - Detailed base station procedures
  - Leveling and positioning
  - Antenna height measurement

- [**Choosing Base Setup Method**](https://docs.emlid.com/reachrs3/base-setup/choosing-base-setup-method/)
  - Average Single vs Manual vs NTRIP
  - When to use each method
  - Known point workflows

- [**OPUS Workflow**](https://docs.emlid.com/reachrs3/base-setup/determining-base-position/online-post-processing-services/opus-workflow/)
  - Submitting base station data to NOAA
  - Getting precise coordinates
  - Post-processing with OPUS

#### Emlid Flow App

- [**How to Use Emlid Flow App**](https://docs.emlid.com/emlid-flow/survey-with-ef/points/collector/)
  - Point collection workflow
  - Project management
  - Data export options

#### Integration Guides

- [**Survey123 Integration**](https://docs.emlid.com/reachrs3/integration/arcgis-survey123/)
  - Connecting RS3 to Survey123
  - Getting cm-accuracy with custom forms
  - Bluetooth pairing and configuration

- [**Skydio X10 Drone RTK Integration**](https://docs.emlid.com/reachrs3/integration/skydio-rtk/)
  - Real-time kinematic for drone flights
  - RTK setup for aerial surveys
  - Improving drone positioning accuracy

---

## Garmin Handheld GPS

### Placenames to Garmin

- [**Transferring Placenames to Garmin**](https://youtu.be/0yBIUm6zAPk) - 6 min
  - **Watch before the Garmin Data Transfer Workshop**
  - Silent screen recording with on-screen captions
  - ArcGIS Pro → Export Features → Layer to KML → BaseCamp → Garmin
  - Companion guide with screenshots: [Lesson 4B](../lessons/04b-placenames-to-garmin.md)
  - Chapters:
    - [0:00](https://youtu.be/0yBIUm6zAPk?t=0) Open ArcGIS Pro and create a Map project
    - [0:54](https://youtu.be/0yBIUm6zAPk?t=54) Add the placenames shapefile
    - [2:06](https://youtu.be/0yBIUm6zAPk?t=126) Export Features, keeping only Name, OfficialDe, and Notes
    - [3:12](https://youtu.be/0yBIUm6zAPk?t=192) Layer to KML
    - [4:18](https://youtu.be/0yBIUm6zAPk?t=258) Import the KML into BaseCamp
    - [5:00](https://youtu.be/0yBIUm6zAPk?t=300) Connect the Garmin and send places to the device
    - [5:54](https://youtu.be/0yBIUm6zAPk?t=354) Eject the device

---

## ESRI Training Courses

### Beginner
- [**ArcGIS Survey123 Basics**](https://www.esri.com/training/catalog/62d6eb926373de7c095c3d35/arcgis-survey123-basics/)
  - Free ESRI course
  - Comprehensive introduction
  - Includes exercises

- [**ArcGIS Field Maps Fundamentals**](https://www.esri.com/training/catalog/5e6f5b3011d36d0a34b556c3/arcgis-field-maps-fundamentals/)
  - Official ESRI training
  - Complete workflow coverage

### Intermediate
- [**Create Smart Surveys and Forms**](https://www.esri.com/training/catalog/5e14de9636e7e15d09b53b62/create-smart-surveys-and-forms-using-arcgis-survey123/)
  - Advanced survey design
  - Logic and calculations
  - Custom appearances

- [**Take Your Web Maps Offline**](https://www.esri.com/training/catalog/5fd937612d92684528c560c6/take-your-web-maps-offline-with-arcgis-field-maps/)
  - Offline area creation
  - Sync strategies
  - Troubleshooting

### Advanced
- [**Automate Email Notifications**](https://www.esri.com/training/catalog/5c392a12dd8b97414e076ae8/automate-email-notifications-with-arcgis-survey123/)
  - Power Automate integration
  - Webhooks
  - Notification workflows

- [**Limiting Access to Public Survey Responses**](https://www.esri.com/training/catalog/618ac4de4a893555070a7a39/limiting-access-to-public-survey123-responses/)
  - Privacy and security
  - Permission configuration
  - Public submission with private viewing

---

## Additional Resources

### Mapping & Visualization
- [**Mapping and Visualization Learning Path**](https://learn.arcgis.com/en/paths/mapping-and-visualization/)
  - Map design principles
  - Basemap selection
  - Layer configuration

- [**Getting Started with Web Maps**](https://doc.arcgis.com/en/arcgis-online/get-started/get-started-with-maps-mv.htm)
  - Map viewer basics
  - Adding layers
  - Configuring popups

### Blog Posts & Articles
- [**Building Engaging User Experiences**](https://www.esri.com/arcgis-blog/products/arcgis-hub/constituent-engagement/building-engaging-user-experiences)
  - Survey design best practices
  - User engagement strategies

- [**6 Tips for Public Surveys**](https://resources.esri.ca/getting-technical/6-tips-for-your-public-surveys-built-with-arcgis-survey123-2)
  - Canadian ESRI best practices
  - Public-facing survey considerations

### Technical References
- [**GPS 101: How GPS Works**](https://geospatial.trimble.com/en/resources/blog/gps-101-learn-how-gps-works)
  - GPS fundamentals
  - Satellite positioning explained
  - Error sources

- [**NOAA Geodesy Educational Resources**](https://geodesy.noaa.gov/corbin/class_description/)
  - Datums and coordinate systems
  - Vertical reference systems
  - Survey standards

---

## Videos by Topic

### For Quick Reference

**"I need to learn Survey123"**
→ Start with: Survey123 Basics (free course)
→ Then: Create Smart Surveys and Forms

**"I need to use the Emlid RS3"**
→ **MUST WATCH:** RS3 Base and Rover Setup (8 min)
→ Then: Read RS3 Documentation Homepage
→ Reference: OPUS Workflow when needed

**"I need to collect data offline"**
→ Take Your Web Maps Offline
→ Then: Working Without Internet (8 min)

**"I need to create GCPs for a drone"**
→ Reach RS3 Setup
→ Skydio X10 Integration
→ How to Use Emlid Flow App

**"I need to put placenames or trails on a Garmin"**
→ **Transferring Placenames to Garmin** (6 min)
→ Then: [Lesson 4B](../lessons/04b-placenames-to-garmin.md) step-by-step screenshots

**"I need to understand GPS accuracy"**
→ What is a Differential GPS? (2 min)
→ GPS 101: How GPS Works

---

## Playlists by Skill Level

### Level 1: Never used these tools
1. Survey123 Basics
2. Field Maps Walkthrough
3. Creating Your First Survey
4. What is a Differential GPS?

### Level 2: Basic experience with Survey123/Field Maps
1. Create Smart Surveys and Forms
2. Take Your Web Maps Offline
3. Reach RS3 Base and Rover Setup
4. How to Use Emlid Flow App

### Level 3: Ready for advanced workflows
1. Automate Email Notifications
2. OPUS Workflow
3. Survey123 Integration (with RS3)
4. Skydio X10 RTK Integration

---

## Recommended Viewing Order for Quinhagak Training

### Day 1: Survey Design & Field Maps
- [ ] Survey123 Basics (free course)
- [ ] Creating Your First Survey (5 min)
- [ ] Collecting Data in the Field (18 min)

### Day 2: DGNSS Training
- [ ] **What is a Differential GPS?** (2 min)
- [ ] **Reach RS3 Base and Rover Setup** (8 min) - REQUIRED
- [ ] How to Use Emlid Flow App
- [ ] GPS 101: How GPS Works (optional)

### Garmin Data Transfer Workshop
- [ ] **Transferring Placenames to Garmin** (6 min) - REQUIRED

### Day 3: Advanced Integration
- [ ] Survey123 Integration (RS3)
- [ ] OPUS Workflow
- [ ] Skydio X10 RTK Integration (if using drone)

### Ongoing Reference
- Emlid RS3 Documentation Homepage (bookmark)
- Base Station Setup Guide (print for field reference)

---

## Notes

- **Transcripts:** Most ESRI videos include captions and transcripts
- **Certificates:** ESRI training courses provide certificates upon completion
- **Offline viewing:** Consider downloading key videos for field reference
- **Emlid videos:** Many Emlid docs pages have embedded video walkthroughs
- **Updates:** Check Emlid documentation regularly for firmware update videos

---

**Version:** 2.0
**Last Updated:** November 2025
**Contributors:** Updated based on Quinhagak DGNSS field training
