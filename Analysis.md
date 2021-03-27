# SIMPLI Analysis Steps
+ A) [Raw image processing](#raw_image_processing)
    + (A.1) [Image extraction](##image_extraction)
    + (A.2) [Image normalisation](##image_normalisation)
    + (A.3) [Image thresholding and masking](##image_thresholding_and_masking)
+ B) [Pixel-based analysis](#pixel_analysis)
    + (B.1) [Measurement of positve-marker areas](##measurement_of_positive_marker_areas)
    + (B.2) [Pixel-based analysis visualisation](##pixel_analysis_visualisation)
+ C) [Cell-based analysis](#cell_analysis)
    + (C.1) [Cell segmentation](##cell_segmentation)
    + (C.2) [Cell masking](##cell_masking)
    + (C.3) [Cell masking visualisation](##cell_masking_visualisation)
    + (C.4A.1) [Unsupervised clustering](##unsupervised_clustering)
    + (C.4A.2) [Unsupervised clustering visualisation](##unsupervised_clustering_visualisation)
    + (C.4B.1) [Expression thresholding](##expression_thresholding)
    + (C.4B.2) [Expression thresholding visualisation](##expression_thresholding_visualisation)
    + (C.5A.1) [Homotypic spatial analysis](##homotypic_spatial_analysis)
    + (C.5A.2) [Homotypic spatial analysis visualisation](##homotypic_spatial_analysis_visualisation)
    + (C.5B.1) [Heterotypic spatial analysis](##heterotypic_spatial_analysis)
    + (C.5B.2) [Heterotypic spatial analysis visualisation](##heterotypic_spatial_analysis_visualisation)

# A) Raw image processing <a name="raw_image_processing"></a>
The first step in SIMPLI analysis workflow is the preprocessing of raw images and it consists of 3 processes:
+ (A.1) [Image extraction](##image_extraction)
+ (A.2) [Image normalisation](##image_normalisation)
+ (A.3) [Image thresholding and masking](##image_thresholding_and_masking)

## A.1) Image Extraction <a name="#image_extraction"></a>
In this process tiff files are extracted from the raw acquisition data from imaging mass cytometry (IMC) experiments. This process should be skipped if the input data does not consist of raw IMC data. See the [input page](https://github.com/ciccalab/SIMPLI/wiki/Input) for more details.

**Inputs and parameters:**
+ `raw_metadata_file`  with the [ROI metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#raw-imc-metadata-file).
+ `channel_metadata_file`  with the [metal and channel metadata]https://github.com/ciccalab/SIMPLI/wiki/Input#channel-metadata-file).
+ `tiff_type` type of tiff [output](https://github.com/ciccalab/SIMPLI/wiki/Run#output) (`"single"` or `"ome"`).  

**Outputs:**
+ Images: Images (uncompressed 16 bit tiff) can be output in two different formats:
    + single channel tiff files (one for each of the selected channels) (`$output_folder/Images/Raw/sample_name/sample_name-label-raw.tiff             `)
    + .ome.tiff files (one per sample, the order of channels is the same as in the the `channel_metadata` file). (`$output_folder/Images/Raw/sample_name/sample_name-all_raw.ome.tiff`)
+ Metadata:
    + Metadata for all images from all samples: `$output_folder/Images/Raw/raw_tiff_metadata.csv`  
    + By sample metadata for the raw images is also output at at:  
      `$output_folder/Images/Raw/sample_name/sample_name-raw_tiff_metadata.csv` 

The output of this process is located at: `$output_folder/Images/Raw/`  

This process can be skipped by setting the `skip_conversion` [parameter](https://github.com/ciccalab/SIMPLI/wiki/Run#selection-of-analysis-steps) to `true`.


## A.2) Image normalisation <a name="#image_normalisation"></a>
This process performs 99th percentile normalisation of the raw tiff images generated in the [Image extraction](##image_extraction) process or specified by the user with if the [image extraction](##image_extraction) process is skipped.

**Inputs and parameters:**
+ `raw_metadata_file`  with the [raw tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `tiff_type` type of tiff [output](https://github.com/ciccalab/SIMPLI/wiki/Run#output) (`"single"` or `"ome"`).  

**Outputs:**
+ Normalised Images: Images (uncompressed 16 bit tiff) can be output in two different formats:
    + single channel tiff files (one for each of the selected channels) (`$output_folder/Images/Normalized/sample_name/sample_name-label-normalized.tiff             `)
    + .ome.tiff files (one per sample, the order of channels is the same as in the the `channel_metadata` file). (`output_folder/Images/Normalized/sample_name/sample_name-ALL-normalized.ome.tiff`)
+ Metadata:
   + Metadata for all images from all samples: `$output_folder/Images/Normalized/normalized_tiff_metadata.csv`  
   + By sample metadata for the raw images is also output at at:  
       + `$output_folder/Images/Raw/sample_name/sample_name-normalized_tiff_metadata.csv` in long format.
       + `$output_folder/Images/Raw/sample_name/sample_name-normalized_tiff_metadata.csv` in CellProfiler4 compatible wide format.

The output of this process is located at: `$output_folder/Images/Normalized/`  

This process can be skipped by setting the `skip_normalization` [parameter](https://github.com/ciccalab/SIMPLI/wiki/Run#selection-of-analysis-steps) to `true`.

## A.3) Image thresholding and masking <a name="#image_thresholding_and_masking"></a>

This process is used to perform the image preprocessing that will generate the final images, which can then be used as input for the [pixel-based](#pixel_analysis) or the [cell-based](#cell_analysis) analysis. The input images for this process can be derived from:
+ images generated in the [Image normalisation](##image_normalisation) process.
+ images generated in the [Image extraction](##image_normalisation) process if the [Image normalisation](##image_normalisation) process is skipped.
+ images specified by the user with the `normalized_metadata_file` file if the [image extraction](##image_extraction) and the [image normalisation](##image_normalisation) processes are skipped.

**Inputs and parameters:**
+ `cp4_preprocessing_cppipe` Path to the CellProfiler4 pipeline file used for image preprocessing. See the [CellProfiler4 pipeline page](https://github.com/ciccalab/SIMPLI/wiki/CellProfiler4-pipelines#image-preprocessing-pipeline) for its requirements.
+ `normalized_metadata_file` with the [raw tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).

**Outputs:**
+ Preprocessed Images: (uncompressed 16 bit single-channel tiff)  
    `$output_folder/Images/Preprocessed/sample_name/sample_name-label-Preprocessed.tiff`
+ Metadata:
    + Metadata for all images from all samples `$output_folder/Images/Preprocessed/preprocessed_tiff_metadata.csv`  
    + By sample metadata for the raw images is also output at at:  
       + `$output_folder/Images/Preprocessed/sample_name/sample_name-preprocessed_metadata.csv` in long format.
       + `$output_folder/Images/Preprocessed/sample_name-cp4-preprocessed_metadata.csv` in CellProfiler4 compatible wide format.

The output of this process is located at: `$output_folder/Images/Preprocessed/`  

This process can be skipped by setting the `skip_preprocessing` [parameter](https://github.com/ciccalab/SIMPLI/wiki/Run#selection-of-analysis-steps) to `true`.

# B) Pixel-based analysis <a name="pixel_analysis"></a>
The pixel-based approach implemented in SIMPLI enables the quantification of pixels which are positive for a specific marker or combination of markers. These marker-positive areas can be normalised over the area of the whole image, or the areas of an image mask defined by a the combination of any of the input images with logical operators.

## B.1) Measurement of positve-marker areas <a name="#measurement_of_positive_marker_areas"></a>
This process measures the areas of interest and normalises them on the selected image masks according to the input metadata. The input images for this process can be derived from:
+ images generated in the [image thresholding and masking](##image_thresholding_and_masking) process.
+ images specified by the user with the `preprocessed_metadata_file` file if the [image thresholding and masking](##image_thresholding_and_masking) process is skipped.

**Inputs and parameters:**
+ `preprocessed_metadata_file` with the [tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `area_measurements_metadata` Path to the `area_measurements_metadata` file, it has two columns:
    + `marker` = Marker or combination of markers whose area should be measured.
    + `main_marker` = Marker or combination of markers whose area should be used to normalise the area of marker. If `main_marker` is the same as `marker` then the whole area of the image is used for normalisation.  

`marker` and `main_marker` value should be either a value from the `label` column of the `preprocessed_metadata_file` or a combination of those values with logical operators (AND = `&`, OR = `|`, NOT = `!`, `()` = round brackets). 


**Outputs:**
The area measurements are saved in `$output_folder/area_measurements.csv`. The file has the following columns: 
* `sample_name` = Sample name.
* `main_marker` = Combination of markers used to normalize the `marker` `area`.
* `marker` = Main combination of markers measured.
* `area` = Area positive for the `marker` combination of markers.
* `main_marker_area` = Area positive for the `main_marker` combination of markers.
* `total_ROI_area` = Total image area for this sample.
* `percentage` =  Area of the marker (`area`) / area of the main marker (`main_marker_area`) * 100.

All areas are in pixel<sup>2</sup>.

This process can be skipped by setting the `skip_area` [parameter](https://github.com/ciccalab/SIMPLI/wiki/Run#selection-of-analysis-steps) to `true`.

## B.2) Pixel-based analysis visualisation <a name="#pixel_analysis_visualisation"></a>
Generate boxplots showing the comparisons of the distributions of normalised marker-positive areas between 2 categories of samples.
The input data for this process can be derived from:
+ images generated in the [image thresholding and masking](##image_thresholding_and_masking) process.
+ images specified by the user with the `preprocessed_metadata_file` file if the [image thresholding and masking](##image_thresholding_and_masking) process is skipped.

**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis.
+ `area_measurements_file` Path to the `area_measurements_file` it should have the following columns:
   + `sample_name` = Sample name, should match a value in the `sample_metadata_file`[metadata file](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file).
   + `main_marker` = Marker or combination of marker used for normalisation. 
   + `marker` = Marker or combination of marker used to calculate the area.
   + `percentage` = Area of the marker / area of the main marker * 100.  

FDR is calculated using the number of different `marker` values for each value of `main_marker`.

**Outputs:**
The area measurements are saved in `$output_folder/Plots/Area_Plots/Boxplots/` a separate folder is created for each `main_marker`.
For each `main_marker` a pdf file (`$output_folder/Plots/Area_Plots/Boxplots/main_marker/main_marker_area_boxplots.pdf`) containing a boxplot for each value of `marker` associated to that `main_marker`.

The output of this process is located at: `$output_folder/Plots/Area_Plots/Boxplots/`  

This process can be skipped by setting the `skip_area_visualization` [parameter](https://github.com/ciccalab/SIMPLI/wiki/Run#selection-of-analysis-steps) to `true`.

# C) Cell-based analysis <a name="cell_analysis"></a>

## C.1) Cell segmentation <a name="#cell_segmentation"></a>
**Cell masks**
Cell masks in uint16 tiff format. To each cell is associated a unique identity number from 1 to 2<sup>16</sup>-1. All the pixel belonging to a given cell have their value set to its identity number. Pixels not belonging to any cell are set to 0. These images are compatible with several other tools for downstream analysis including:
* [Histocat](https://github.com/BodenmillerGroup/histoCAT) 
* [cytomapper](https://github.com/BodenmillerGroup/cytomapper)
* [CellProfiler4](https://github.com/BodenmillerGroup/cytomapper): The cells can be imported as objects from the image.

The cell masks are saved in `$output_folder/Segmentation/SAMPLE/SAMPLE-Cell_Mask.tiff`
The CellProfiler3 measurements by sample are saved in `$output_folder/Segmentation/SAMPLE/SAMPLE-Cells.csv`

## C.2) Cell masking <a name="#cell_masking"></a>
The cell type level table is a .csv table with a row for each cell and the following annotations:
* `ImageNumber`: CellProfiler3 specific image identifier.
* `ObjectNumber`: Unique identity number from 1 to 2<sup>16</sup>-1, matches the corresponding pixels in the cell masks.
* `Metadata_sample_name`
* CellProfiler4 area shape measurements (optional): Can be included if the user plans to use them for downstream analysis
* CellProfiler4 marker intensity measurements:  Name used to identify the cell type during the analysis.
* `cell_type`: Name used to identify the cell type during the analysis.
* `CellName`: Cell identity string in the form: `Metadata_sample_name`_`ObjectNumber`

The exact set of fields and their order depends on the CellProfiler3 [pipeline](https://github.com/ciccalab/SIMPLI/wiki/Custom-CellProfiler3-pipelines-for-SIMPLI) `params.cp3_segmentation_cppipe`<br>
The cell type level table is saved at: `$output_folder/annotated_cells.csv`

## C.3) Cell masking visualisation <a name="#cell_masking_visualisation"></a>
The cell type level plots are saved in `$output_folder/Plots/Cell_Type_Plots/` and they are divided in:
* **Barplots:** `$output_folder/Plots/Cell_Type_Plots/Barplots/barplots.pdf`<br>
    A .pdf file with barplots with the proportions of all cell types + unassigned cells in:
    * Each sample: one bar per sample.
    * Each category (optional): one bar per category, only for [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) with 2 categories.

* **Overlays:** `$output_folder/Plots/Cell_Type_Plots/Overlays/`
    * One overlay-SAMPLE.tiff image per sample. Each cell is coloured by cell type according to the color specified in the [cell types metadata file](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file)
    * overlay_legend.pdf: legend mapping each cell type to its color. 

* **Boxplots (Optional):** `$output_folder/Plots/Cell_Type_Plots/Boxplots/`<br>
    For each [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) with 2 categories, a .pdf file 
    is produced with one boxplot for each cell type + unassigned cells. The FDR is calculated with the Benjamini-Hochberg procedure. 


## C.4A.1) Unsupervised clustering <a name="#unsupervised_clustering"></a>
The Cell clustering level table is a .csv table with a row for each cell in the cell types that underwent clustering and the following annotations:
* `CellName`: Cell identity string in the form: `Metadata_sample_name`_`ObjectNumber`
* `Metadata_sample_name`
* Clustering resolution columns: res-RESOLUTION-ids for each [clustered cell type](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file). Clusters are numbered from 0, the same numbering is used in the plots.  
* `ImageNumber`: CellProfiler4 specific image identifier.
* `ObjectNumber`: Unique identity number from 1 to 2<sup>16</sup>-1, matches the corresponding pixels in the cell masks.
* CellProfiler4 area shape measurements (optional): Can be included if the user plans to use them for downstream analysis
* CellProfiler4 marker intensity measurements:  Name used to identify the cell type during the analysis.
* `cell_type`: Name used to identify the cell type during the analysis.

The exact set of fields and their order depends on the CellProfiler4 [pipeline](https://github.com/ciccalab/SIMPLI/wiki/Custom-CellProfiler4-pipelines-for-SIMPLI) `params.cp4_segmentation_cppipe`<br>
The annotated cell table is saved at: `$output_folder/Cell_Clusters/clustered_cells.csv`
The same data in .csv and .RData format ([Seruat object](https://github.com/satijalab/seurat/wiki/Seurat)) is saved separately by cell type in: `$output_folder/Cell_Clusters/CELL_TYPE`

## C.4A.2) Unsupervised clustering visualisation <a name="#unsupervised_clustering_visualisation"></a>

The cell cluster level plots are saved in `$output_folder/Plots/Cell_Cluster_Plots/` and they are divided in:
* **UMAPs:** `$example_output/Plots/Cell_Cluster_Plots/CELL_TYPE/UMAPs/`<br>
    For each clustering resolution a .pdf file with UMAP plots colored by: 
    * Sample
    * Cluster: clusters at this level of resolution.
    * Marker: [markers used for the clustering](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file).

* **Boxplots (Optional):** `$output_folder/Plots/Cell_Type_Plots/Boxplots/`<br>
    For each [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) with 2 categories:<br> 
      For each level of resolution a .pdf file is produced, the file contains:<br>
          - Heatmap: showing for each cluster the expression of the [markers used for the clustering](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file).<br>
          - Boxplots: one for each cluster, with the percentage of cells belonging to that cluster on the total cells in the clustered cell type. The FDR is calculated using the Benjamini-Hochberg procedure for all clusters.

* **Heatmaps (Optional):**
   If there is no [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) with 2 categories:<br> 
   For each level of resolution a .pdf file is produced containing an heatmap showing for each cluster the expression of the [markers used for the clustering](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file).

## C.4B.1) Expression thresholding <a name="#expression_thresholding"></a>

## C.4B.2) Expression thresholding visualisation <a name="#expression_thresholding_visualisation"></a>

## C.5A.1) Homotypic spatial analysis <a name="#homotypic_spatial_analysis"></a>

## C.5A.2) Homotypic spatial analysis visualisation <a name="#homotypic_spatial_analysis_visualisation"></a>

## C.5B.1) Heterotypic spatial analysis <a name="#heterotypic_spatial_analysis"></a>

## C.5B.2) Heterotypic spatial analysis visualisation <a name="#heterotypic_spatial_analysis_visualisation"></a>

