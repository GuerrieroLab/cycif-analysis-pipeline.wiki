# Run MCMICRO

This page describes a general-purpose workflow for preparing, running, and collecting results from the [MCMICRO](https://mcmicro.org/) image processing pipeline. It includes data transfer, configuration setup, job submission, and output archiving.

---

## 1. Transfer Raw Data

Copy `.ome.tif` images and their corresponding `markers.csv` files from the original storage location to a working directory. For each sample, place the OME‑TIFF file inside a `registration/` folder.

**Example:**

```bash
# Define source and destination locations
SRC="/path/to/raw_data"
DEST="/path/to/work_dir"

for b in B1 B2; do
  for sample in "$SRC/$b"/*; do
    name=$(basename "$sample")
    mkdir -p "$DEST/$b/$name/registration"
    mv "$DEST/registration_1/${name}.ome.tif" "$DEST/$b/$name/registration/" \
      || mv "$DEST/registration_2/${name}.ome.tif" "$DEST/$b/$name/registration/"
    cp "$SRC/$b/$name/markers.csv" "$DEST/$b/$name/"  # if present
  done
done
```
## 2. Prepare Configuration

Copy your local configuration folder (YAML files, sbatch scripts, parameter files, etc.) to the cluster where MCMICRO will run:

```bash
scp -r /path/to/config user@cluster:/path/to/config_destination
```

## 3. Validate Marker Files
Before submitting jobs, confirm that each image’s channel count matches the number of rows in its markers.csv. If discrepancies are found, replace the marker file with a verified version.

```bash
for d in /path/to/work_dir/*-1; do
  if [ -f "$d/markers.csv" ]; then
    awk 'BEGIN{ print "cycle,marker_name" }
         { printf "%d,%s\n", int((NR-1)/4)+1, $0 }' "$d/markers.csv" > "$d/markers.tmp"
    mv "$d/markers.tmp" "$d/markers.csv"
  fi
done
```
## 4. Submit MCMICRO Jobs
On the cluster, submit each sample to MCMICRO via a batch script. The script loads required modules and calls nextflow.
Example sbatch script:

```bash
#!/bin/sh
#SBATCH -p short
#SBATCH -t 0-12:00
#SBATCH --mem=8G

module purge
module load java/jdk-11.0.11

work_dir=$1
config_dir=$2
sample=$3

cd $work_dir/$sample
nextflow run labsyspharm/mcmicro \
  -r master \
  --in "$work_dir/$sample" \
  -profile O2,GPU \
  -params-file $config_dir/config.yaml \
  -c $config_dir/small.config

Submit jobs only when quantification outputs are absent:

cd "$WORK_DIR"
for smpl in *; do
  if ! ls "$WORK_DIR/$smpl/quantification/"*unmicst_cell.csv >/dev/null 2>&1; then
    sbatch -J "job_$smpl" "$CONFIG_DIR/sbatch_script.sh" "$WORK_DIR" "$CONFIG_DIR" "$smpl"
  fi
done
```

## 5. Archive and Transfer Outputs
Once processing completes, move finished sample folders to an archive location and copy results back to long‑term storage for safekeeping. Afterwards, retrieve the quantification/*.csv files for downstream analysis.

These tasks are summarized in the README under steps 5–7:
```bash
Organize processed folders into an archive/ directory.

Copy processed data back to permanent storage.

Download the final quantification tables.
```
Following these steps yields MCMICRO output files (registration and segmentation *ome.tif* and quantification *csv*) ready for ROI review, gating, and further analysis in your own workflows.
