# Lesson 4B: Loading Placenames, Trails, and Other Data onto a Garmin Handheld

**Module:** 02 - Field Data Collection
**Duration:** 45 minutes (full workflow) / 20 minutes (BaseCamp-only workflow)
**Difficulty:** Beginner
**Prerequisites:** [Lesson 4: Handheld Garmin GPS Data Collection](./04-handheld-garmin-collection.md)

> **Source:** Adapted from Nalaquq's *Place Names Update and Upload Manual* and *Place Names Upload Manual* (2023 Edition, compiled by Jonathan Lawson). All screenshots are from those manuals.

---

## One Workflow for Any Garmin Data

**Use this lesson whenever you need to put geographic data onto a Garmin handheld.** The steps are the same whatever the data is:

| Data | Examples |
|------|----------|
| **Placenames** | Quinhagak Yuuyaraq placenames, fish camps, cabins, landmarks |
| **Trails and routes** | SAR winter snowmachine trails, river travel routes, trail-marking lines |
| **Other points and lines** | Dangerous crossings, survey sites, hazards, boundaries, research sites |

It also works with all three common Garmin-friendly file formats:

| Format | What it is | Where it usually comes from |
|--------|------------|-----------------------------|
| **KML** (`.kml`) | Keyhole Markup Language: a plain-text file of points, lines, and shapes | ArcGIS Pro *Layer to KML*, Google Earth, emailed from Nalaquq |
| **KMZ** (`.kmz`) | A zipped KML, sometimes with symbols or images inside | ArcGIS Pro *Layer to KML* (default), Google Earth, ArcGIS Online |
| **GPX** (`.gpx`) | GPS Exchange Format: Garmin's native waypoint, track, and route file | ArcGIS Pro *Features to GPX*, another Garmin, CalTopo, Gaia GPS |

**If you already have a KML, KMZ, or GPX file**, skip ArcGIS Pro and go straight to [Part 4](#part-4-install-garmin-basecamp). BaseCamp imports all three formats the same way.

**If your data is in ArcGIS** (a shapefile, a geodatabase, or an ArcGIS Online layer), Parts 1 – 3 show how to turn it into a file BaseCamp can read.

### How the workflow fits together

1. **ArcGIS Pro** (optional): Trim the layer to the fields the Garmin needs, then export it as **KML/KMZ** (*Layer to KML*) or **GPX** (*Features to GPX*).
2. **Garmin BaseCamp:** Import the file into a BaseCamp list.
3. **Garmin device:** Send the list (or selected items) from BaseCamp to the Garmin.

The screenshots and video use the Quinhagak placenames as the example. For trails, routes, and other lines, the steps are the same, plus a few extra notes in [Sending Trails and Routes](#sending-trails-and-routes).

### Which path should I follow?

| You are... | You have... | Follow |
|------------|-------------|--------|
| Nalaquq staff or a trainee updating the master placename list | The placenames **shapefile** and ArcGIS Pro | **Parts 1 – 6** (full workflow) |
| A community member or partner outside Quinhagak | A **.kml file** emailed from Nalaquq | **Parts 4 – 6** only (no ArcGIS needed) |
| Anyone with trails, routes, or other data | A **.kml, .kmz, or .gpx** file from any source | **Parts 4 – 6**, then [Sending Trails and Routes](#sending-trails-and-routes) for lines |
| Anyone with trails, routes, or other data | A layer in **ArcGIS Pro or ArcGIS Online** | **Parts 1 – 6** (use your layer in place of placenames) |

> **Need the KML?** If you are outside Quinhagak and don't have the placenames file yet, email Nalaquq and ask for the current placenames `.kml` file.

---

## Video Walkthrough

<div class="qc-video">
  <iframe src="https://www.youtube-nocookie.com/embed/0yBIUm6zAPk" title="Transferring Placenames to Garmin" loading="lazy" allow="accelerometer; clipboard-write; encrypted-media; gyroscope; picture-in-picture" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

*Video not showing? [Watch Transferring Placenames to Garmin on YouTube](https://youtu.be/0yBIUm6zAPk) (6 min).*

The video is a silent screen recording with on-screen captions. It walks through the whole workflow with placenames, from opening ArcGIS Pro to ejecting the Garmin. Use the chapter links to jump to the step you need:

| Time | Step | Lesson Part |
|------|------|-------------|
| [0:00](https://youtu.be/0yBIUm6zAPk?t=0) | Open ArcGIS Pro | Part 1 |
| [0:18](https://youtu.be/0yBIUm6zAPk?t=18) | Create and name a new Map project | Part 1 |
| [0:54](https://youtu.be/0yBIUm6zAPk?t=54) | Map tab → Add Data → Data | Part 1 |
| [1:24](https://youtu.be/0yBIUm6zAPk?t=84) | Find and select the placenames shapefile | Part 1 |
| [2:06](https://youtu.be/0yBIUm6zAPk?t=126) | Select the placenames layer → Data tab → Export Features | Part 2 |
| [2:24](https://youtu.be/0yBIUm6zAPk?t=144) | Remove extra fields (keep Name, OfficialDe, Notes) | Part 2 |
| [3:12](https://youtu.be/0yBIUm6zAPk?t=192) | Command search for "Layer to KML" | Part 3 |
| [3:24](https://youtu.be/0yBIUm6zAPk?t=204) | Drag the exported layer into Input Layer | Part 3 |
| [3:30](https://youtu.be/0yBIUm6zAPk?t=210) | Choose output location, name, and KML file type | Part 3 |
| [4:12](https://youtu.be/0yBIUm6zAPk?t=252) | Click Run | Part 3 |
| [4:18](https://youtu.be/0yBIUm6zAPk?t=258) | Close ArcGIS Pro and open BaseCamp | Part 5 |
| [4:36](https://youtu.be/0yBIUm6zAPk?t=276) | Import the KML file into BaseCamp | Part 5 |
| [5:00](https://youtu.be/0yBIUm6zAPk?t=300) | Plug in the Garmin and wait for BaseCamp to detect it | Part 6 |
| [5:12](https://youtu.be/0yBIUm6zAPk?t=312) | Device → Send to Device → Send Places to Device | Part 6 |
| [5:24](https://youtu.be/0yBIUm6zAPk?t=324) | Select the storage location on the device | Part 6 |
| [5:36](https://youtu.be/0yBIUm6zAPk?t=336) | Confirm placenames are on the device | Part 6 |
| [5:54](https://youtu.be/0yBIUm6zAPk?t=354) | Eject the device before unplugging | Part 6 |

---

## Software Needed

- **ArcGIS Pro** (Parts 1 – 3 only)
- **Garmin BaseCamp** (free). See [Part 4](#part-4-install-garmin-basecamp)
- Your data: a **shapefile or ArcGIS layer** (full workflow) **or** a **.kml, .kmz, or .gpx file** (BaseCamp-only workflow)
- A Garmin handheld GPS and its USB cable (the screenshots show a Garmin Montana 700i; the GPSMAP 67i works the same way)

---

## Part 1: Create an ArcGIS Pro Project and Add the Placenames Shapefile

**Step 1:** Open ArcGIS Pro.

**Step 2:** Under **New Project**, click **Map**, then name the project and click OK.

![ArcGIS Pro start page with the Map template circled under New Project](../../../assets/images/garmin-placenames/arcgis-01-new-map-project.png)

**Step 3:** Click the **Map** tab on the ribbon.

![ArcGIS Pro ribbon with the Map tab circled](../../../assets/images/garmin-placenames/arcgis-02-map-tab.png)

**Step 4:** Click the **Add Data** button.

![Add Data button circled on the Map tab](../../../assets/images/garmin-placenames/arcgis-03-add-data-button.png)

> If a file browser opens right away instead of a drop-down menu, skip Step 5 and go to Step 6.

**Step 5:** Choose **Data** from the drop-down menu.

![Add Data drop-down menu with the first option, Data, circled](../../../assets/images/garmin-placenames/arcgis-04-add-data-menu.png)

**Step 6:** In the file browser, go to the folder that holds the placenames shapefile and select it (for example `placenames.shp`).

![Add Data browser showing placenames.shp selected](../../../assets/images/garmin-placenames/arcgis-05-browse-shapefile.png)

**Step 7:** Leave the file type selector on **Default**. Check that the file name appears in the **Name** box, then click **OK**.

![Add Data dialog with the Name box, the Default file type, and the OK button circled](../../../assets/images/garmin-placenames/arcgis-06-add-data-ok.png)

The placenames layer should now appear in the **Contents** pane, and the points should appear on the map.

![The placenames layer in the Contents pane with points shown along the Kuskokwim Bay coast](../../../assets/images/garmin-placenames/arcgis-07-placenames-layer-added.png)

---

## Part 2: Remove Extra Fields from the Shapefile

The Garmin only needs a name and a short description for each place. Removing the other fields keeps the KML small and the Garmin's waypoint pages easy to read.

**Step 1:** Click the placenames layer in the **Contents** pane to select it.

![The placenames layer highlighted in the Contents pane](../../../assets/images/garmin-placenames/arcgis-08-select-layer.png)

**Step 2:** Click the **Data** tab, which appears under *Feature Layer* on the ribbon.

![Data tab circled on the ribbon](../../../assets/images/garmin-placenames/arcgis-09-data-tab.png)

**Step 3:** Click **Export Features**.

![Export Features button highlighted on the Data tab](../../../assets/images/garmin-placenames/arcgis-10-export-features.png)

**Step 4:** In the Export Features pane, expand **Fields**. Under *Output Fields*, delete every field except **Name**, **OfficialDe**, and **Notes**. Delete a field by selecting it and pressing the delete key or the remove (✕) button.

![Export Features pane with the Fields section expanded and the full list of output fields highlighted](../../../assets/images/garmin-placenames/arcgis-11-export-fields-remove.png)

Before you click **OK**, the field list should look like this:

![Export Features pane with only Name, OfficialDe, and Notes left under Output Fields](../../../assets/images/garmin-placenames/arcgis-12-export-fields-final.png)

**Step 5:** Click **OK**. A new layer (for example `placenames_ExportFeatures`) is added to the map.

> ⚠️ **Important:** In Part 3, export the **new** `placenames_ExportFeatures` layer to KML, **not** the original placenames layer.

---

## Part 3: Export the Layer as a KML File

**Step 1:** Click in the **Command Search** bar at the top of the ArcGIS Pro window (shortcut: Alt+Q).

![Command Search bar circled at the top of ArcGIS Pro](../../../assets/images/garmin-placenames/arcgis-13-command-search.png)

**Step 2:** Type **Layer to KML** and select the *Layer To KML (Conversion Tools)* result.

![Command Search results with Layer To KML (Conversion Tools) listed first](../../../assets/images/garmin-placenames/arcgis-14-layer-to-kml-search.png)

The **Layer To KML** tool opens in the Geoprocessing pane on the right.

![Layer To KML tool open in the Geoprocessing pane](../../../assets/images/garmin-placenames/arcgis-15-layer-to-kml-pane.png)

**Step 3:** Drag the exported placenames layer from the Contents pane into the **Input Layer** box.

![Arrow showing the layer being dragged from Contents into the Input Layer box](../../../assets/images/garmin-placenames/arcgis-16-drag-input-layer.png)

**Step 4:** Click the folder icon next to **Output File**.

![Folder icon next to the Output File box circled](../../../assets/images/garmin-placenames/arcgis-17-output-file-browse.png)

**Steps 5 – 8:** In the save window:
- Choose a folder you'll remember (you'll need it in BaseCamp)
- Type a name for the file (for example `place_names_workflow`)
- Set the file type to **Keyhole Markup Language Files (KML)**
- Click **Save**

![Output file save window with the file name, the KML file type, and the Save button highlighted](../../../assets/images/garmin-placenames/arcgis-18-save-kml.png)

**Step 9:** Check that the Input Layer and Output File paths are correct, then click **Run**.

![Layer To KML pane with the Input Layer, Output File, and Run button highlighted](../../../assets/images/garmin-placenames/arcgis-19-run-layer-to-kml.png)

When the tool finishes, close ArcGIS Pro. Your `.kml` file is ready for BaseCamp.

---

## Part 4: Install Garmin BaseCamp

*Skip this part if BaseCamp is already installed.*

**Step 1:** Open the BaseCamp page: <https://www.garmin.com/en-US/software/basecamp/>

![Garmin BaseCamp software web page](../../../assets/images/garmin-placenames/basecamp-01-download-page.png)

**Step 2:** Scroll down to **Download for Free** and click **DOWNLOAD NOW** under **Windows** or **Mac**, depending on your computer.

![Download for Free section with Windows and Mac requirements and DOWNLOAD NOW buttons](../../../assets/images/garmin-placenames/basecamp-02-download-now.png)

**Step 3:** On the Updates & Downloads page, click the blue **Download** button to get the newest version.

![BaseCamp Updates and Downloads page with the Download button circled](../../../assets/images/garmin-placenames/basecamp-03-download-button.png)

**Step 4:** Open your **Downloads** folder and double-click the BaseCamp installer (`.exe` on Windows).

**Step 5:** Follow the install wizard. BaseCamp is now installed.

---

## Part 5: Import the KML, KMZ, or GPX File into BaseCamp

**Step 1:** Open BaseCamp.

**Step 2:** In the **Library** pane, find the list under **My Collection** where you want to add the places, and select it (for example `place_names_workflow`). To start a new list, use **File → New → List**.

![BaseCamp Library pane with a list under My Collection highlighted](../../../assets/images/garmin-placenames/basecamp-04-my-collection.png)

**Step 3:** Click **File → Import into '*list name*'**.

![BaseCamp File menu with Import into 'place_names_workflow' highlighted](../../../assets/images/garmin-placenames/basecamp-05-file-import.png)

**Step 4:** In the Import File window, go to your `.kml`, `.kmz`, or `.gpx` file and click **Open**. This is the file you saved in Part 3, or the file someone sent you. If you can't see your file, check that the file-type drop-down at the bottom of the window is set to *All Supported Formats*.

![Import File window with place_names_workflow.kml selected and the Open button highlighted](../../../assets/images/garmin-placenames/basecamp-06-select-kml.png)

The new data should now appear on the BaseCamp map and in the list at the bottom of the Library pane. Points come in as waypoints, and lines usually come in as tracks.

---

## Part 6: Send the Placenames to the Garmin Device

**Step 1:** Open BaseCamp (if it isn't already open).

**Step 2:** Plug the Garmin into the computer with its USB cable.

> **Note:** An error message sometimes appears when the device connects ("The following items cannot be transferred..."). **Click OK to dismiss it.** The transfer will still work.
>
> ![BaseCamp error: The following items cannot be transferred: Waypoints, Routes, Tracks](../../../assets/images/garmin-placenames/basecamp-07-connect-error.png)

When the device is connected, it appears under **Devices** in the Library pane, with its **Internal Storage** and **Memory Card** (if it has one).

![Garmin Montana 700i listed under Devices with Internal Storage and Memory Card](../../../assets/images/garmin-placenames/basecamp-08-device-connected.png)

**Step 3:** Click the **Device** menu.

![Device menu open in BaseCamp](../../../assets/images/garmin-placenames/basecamp-09-device-menu.png)

**Step 4:** Choose **Send to Device → Send 'Places' to Device...**

![Send to Device submenu with Send 'Places' to Device highlighted](../../../assets/images/garmin-placenames/basecamp-10-send-places.png)

**Step 5:** Select your device and the memory location to save the placenames to (Internal Storage or Memory Card), then click **OK**.

![Select Device window with the Garmin and its Memory Card listed and the OK button highlighted](../../../assets/images/garmin-placenames/basecamp-11-select-device-memory.png)

The placenames should now appear under the memory location you chose, in the device section on the left of BaseCamp.

**Step 6:** Right-click the device's **Internal Storage** folder and choose **Eject**. Unplug the Garmin only after you eject it.

![Right-click menu on Internal Storage with Eject highlighted](../../../assets/images/garmin-placenames/basecamp-12-eject-device.png)

### Check on the Device

1. Turn on the Garmin.
2. Open **Waypoint Manager** (or **Where To? → Waypoints**).
3. Scroll through the list. You should see the Yup'ik placenames.
4. Open one placename and check that the description (OfficialDe / Notes) came through.

---

## Sending Trails and Routes

You can move trails, travel routes, and SAR tracks with the same ArcGIS Pro → BaseCamp → Garmin pipeline:

1. **Export the line layer.** Use **Layer to KML** as in Part 3, or use **Features to GPX** (see *Workflow 2: ArcGIS → Garmin* in [Lesson 4](./04-handheld-garmin-collection.md)). GPX is Garmin's native format and often imports lines more cleanly.
2. **Import into BaseCamp** as in Part 5. Put trails in their own list (for example `Winter Trails 2025`) so they stay separate from placenames. Lines usually come in as **tracks**.
3. **Select the trails** in the list, then choose **Device → Send to Device → Send Selection to Device...** Use **Send Selection**, not *Send 'Places'*. That way only the selected items are sent.
4. **Pick the memory location, click OK, and eject**, as in Part 6.
5. **On the device**, imported lines appear in **Track Manager**. If someone needs a *route* (turn points to navigate between) instead of a track, convert it in BaseCamp before sending: right-click the track → **Create Route From Selected Track**.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| An error pops up when the Garmin connects | Click OK. This is a known BaseCamp message and the transfer still works. |
| Device doesn't appear under Devices | Try a different USB port or cable, restart BaseCamp, and make sure the Garmin is turned on |
| File imports but nothing shows | Check that you exported the `ExportFeatures` layer. If a KMZ won't import, re-run Layer to KML and save as **KML**, or export with **Features to GPX** instead |
| Too many fields or long descriptions on the device | Redo Part 2 and keep only Name, OfficialDe, and Notes |
| Placenames are missing on the device | Check that you sent them to the memory location you're looking at (Internal Storage vs. Memory Card) |
| Duplicate placenames on the device | Older copies are already on the device. Delete the old list from the device in BaseCamp before you send again. |
| Some characters look wrong on the device | Some Garmin screens can't show every special character. Check spelling against the master list. |

---

## Skills Checklist

**Full workflow (ArcGIS Pro):**
- [ ] Created an ArcGIS Pro project and added the placenames shapefile
- [ ] Used Export Features to keep only Name, OfficialDe, and Notes
- [ ] Exported the trimmed layer to KML with Layer to KML

**BaseCamp and device:**
- [ ] Installed Garmin BaseCamp
- [ ] Imported a KML, KMZ, or GPX file into a My Collection list
- [ ] Sent placenames to a Garmin with *Send 'Places' to Device*
- [ ] Ejected the device safely
- [ ] Found the placenames on the Garmin's Waypoint Manager

---

## Related Content

- [Lesson 4: Handheld Garmin GPS Data Collection](./04-handheld-garmin-collection.md): accuracy, collecting waypoints and tracks, and GPX workflows
- [Activity 5: Garmin Data Transfer Workshop](../activities/activity-05-garmin-data-transfer.md): hands-on practice with SAR trails and placenames
- [Module 4, Activity 9: Community Placename and Trail Mapping](../../04-spatial-analysis-arcgis-pro/activities/activity-09-placename-trail-mapping.md)

---

**Version:** 1.0
**Last Updated:** December 2026
**Location:** Quinhagak, Alaska
