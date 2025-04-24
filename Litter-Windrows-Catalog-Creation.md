## Pipeline Description

The code is designed to run on Kaggle, where the datasets containing imagery for selected regions from
the Windrows Litter Catalog dataset can be added as input to the notebook.  
Datasets added as input to a kaggle notebook are automatically available in the read-only /kaggle/input folders 
and do not reduce the space available in the /kaggle/working directory (around 20 GB) reserved to the user.  
**Note:**  in the following the term _tile_ is used to refer to the 110KMx110KM region covered by a Sentinel-2 L1C SAFE file.  

Prerequisites : 
1. Add one of the Sentinel-2 L1C SAFE files Kaggle datasets we collected, corresponding to selected regions from LWR annotations
2. Add the Kaggle dataset of [LWR annotations in parquet format](https://www.kaggle.com/datasets/elenaandreini/lw-parquet)  
3. Add as your DagsHub username and authentication token as secrets to the notebooks (click on Add-ons and add the secrets in the right pane). Call the secrets respectively DAGSHUB_USERNAME, DAGSHUB_TOKEN

The main logical steps of the pipeline are as follows :
1. Clone the acolite repository
2. Install and import needed dependencies
3. Set the DagsHub authentication token (used later to upload batches to a central location)
4. Define the SAFE files dataset location (`safe_files_dir`  variable)
5. Define the files to process (`tiles ` variables). In the example notebook this is all tiles in the Calabria dataset.
6. Define the dictionary of the ACOLITE settings (mostly taken from the MAP-Mapper paper)
7. Define the parquet dataset location (`parquet_annotations_dir ` variable) and the list of annotation files (`annotations_files ` variable)
8. Process each tile in the batch (ACOLITE correction, 256x256 patches and mask creation)
9. Upload to DagsHub.

Tile processing : 
1. Create output directories for temporary outputs (`/kaggle/working/stacked`) and for patches and masks (`/kaggle/working/patches`)
2. Filter the parquet annotation dataset so that only annotations for the current tile are retained
3. Create a mask (binary image, 0-valued pixels denote background, 1-valued pixels denote debris) for the whole tile based on the filtered annotations. All pixels, independently of the dimension of clusters they belong to, are taken into account.
3. Skip the tile if no debris pixels are present (that should not happen)
4. Based on the mask, identify 256x256 regions containing debris pixels. For the sake of simplicity, the patches are searched in a grid with x and y steps equal to 256
5. Split the tile in sub-tiles of 30KMx30KM, overlapping by 3KM. This ensures that there is at least one sub-tile containing entirely a 256x256 patch. The size of the sub-tile is choses at is seems to provide a reasonable size and a reasonable performance in terms of disk space and time. 
6. Assign each of the 256x256 patches to one of the sub-tiles
7. Iterate over the sub-tiles and 
    - Add the `limit` to the ACOLITE settings dictionary, so that only the region of the current sub-tile is processed
    - Apply ACOLITE correction
    - Stack all output bands and a single file. A check on the percentage of invalid pixels is performed, if such value is above a given threshold the sub-tile is skipped
    - Crop patches corresponding to the 256x256 regions with debris pixels found earlier
    - Crop the tile mask corresponding to the same 256x256 regions
    - Save patches and masks in the `/kaggle/working/patches` directory. Each pair patch-mask is saved to a subfolder which depends on the tile name, and the patch-mask filenames include the left-bottom coordinate of the patch relative to the tile image

**Note:** 
The upload to DagsHub is done at the end of processing, as doing it in the `process_batch` functions produced some errors. Deeper investigation needed here.