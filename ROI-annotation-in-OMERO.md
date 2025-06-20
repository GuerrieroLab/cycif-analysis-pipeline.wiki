# ROI Annotation in OMERO

This page documents how to upload `.ome.tif` images, inspect image quality, configure channel metadata, and define ROIs using [OMERO](https://www.openmicroscopy.org/omero/) on the O2 cluster at Harvard Medical School.

* Update the following contents by merging [this page](https://github.com/GuerrieroLab/Run_omero).

##	1.	Inspecting Image Quality in OMERO

OMERO provides a convenient interface for reviewing MCMICRO-processed images. The web client allows for ROI annotation, while the command-line interface (CLI) on O2 supports batch image import and metadata editing.

### 1.1 Uploading Images to OMERO via O2

OMERO stores images in a four-level hierarchy:
 - Group (e.g., Ludwig Center)
 - User (your own account)
 - Project (e.g., CyCIF Study)
 - Dataset (e.g., Stained Round 1)
 - Image (e.g., 5633.ome.tif)

You must first switch to the appropriate OMERO group using the CLI. Use omero user info and omero group list to identify your group and group ID. Then switch using omero sessions group <GroupID>.

To upload .ome.tif images:
 - Navigate to your project folder
 - Import images using the omero import command
 - Make sure each file is placed inside its correct registration/ subdirectory

If you do not already have a project and dataset created in OMERO, you can either:
 - Create them using the OMERO web client
 - Or create them via the CLI using omero obj new Project, Dataset, and link them with ProjectDatasetLink

### 1.2 Organizing Channel Metadata

After import, each image lacks channel names. To fix this:
 - Use an R script (e.g., make_channel_yaml.r) to generate .yml files from your markers.csv
 - These YAML files define marker names for each channel

Then, use OMERO CLI to apply the YAML files to their respective images, matching on image ID (which can be found in the OMERO web client).

### 1.3 Group Channels by Cycle (Web Client)

To visually validate registration:
 - Open the image in the OMERO web client
 - Manually group channels per staining cycle
 - Be sure to click “Save View” so that grouping persists

##	2.	ROI Selection for Downstream Filtering

After images are uploaded and channels annotated, define ROIs to mark valid vs. invalid tissue regions for downstream analysis.

### 2.1 Visual Inspection Using DNA Channels
 - In OMERO web client, enable “Render in color”
 - Display DNA channels from cycle 1 (e.g., red) and the last successful cycle (e.g., green)
 - Check for alignment, dropout, or misregistration

### 2.2 Define Positive and Negative ROIs

Use the polygon selection tool to draw ROIs:
 - Positive ROIs (labeled as posN) include usable areas of tissue
 - Negative ROIs (labeled as negN) exclude regions with folds, dropout, or artifacts

Each ROI label should follow the naming convention: posN or negN, where N refers to the final usable cycle. Cells included in posN but excluded from negN are retained in downstream analysis. You may also make the ROI fill color transparent for clearer labeling.

### 2.3 Export ROI Coordinates

Use the [export_omero_roi.js]() script to extract coordinates of all defined ROIs. The script can batch-process multiple samples. However, it occasionally skips samples, so it is recommended to run it on small batches (e.g., 5 samples at a time) to easily detect and retry any failures.
##	3.	Output

By completing this step, you should have:
 - Uploaded .ome.tif images stored under the correct OMERO project/dataset
 - Annotated and grouped channels by cycle
 - Defined posN and negN ROIs per image
 - Exported ROI coordinates for filtering cells in downstream quantification tables
