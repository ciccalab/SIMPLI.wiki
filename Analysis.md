# SIMPLI Analysis Steps
+ A) [Raw image processing](#raw_image_processing)
    + (A.1) [Image extraction](##image_extraction)
    + (A.2) [Image normalisation](##image_normalisation)
    + (A.3) [Image thresholding and masking](##image_thresholding_and_masking)
+ B) [Pixel-based analysis](#pixel_analysis)
    + (B.1) [Measurement of positve-marker areas](##measurement_of_positve_marker_areas)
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

Inputs and parameters:
+
+
+

Outputs:
+ Images: Images can be output in two different formats:
    + single channel tiff files (one for each of the selected channels)
    + .ome.tiff files (one per sample, the order of channels is the same as in the the `channel_metadata` file).
+ Metadata: Metadata for each image: raw_tiff_metadata.csv

The output of this process is located at: `$output_folder/Images/Raw/`


## A.2) Image normalisation <a name="#image_normalisation"></a>
Normalized tiff images, according to the [raw_metadata_file and the tiff_type](https://github.com/ciccalab/SIMPLI/wiki/Run/) parameters, they can have the following formats:
* .tiff: single channel tiff files, one for each of the selected channels.
* .ome.tiff: one file, order of channels in the .ome.tiff file is the same as the metadata file.

The images have an associated metadata file: `normalized_tiff_metadata.csv`<br>
These images and their metadata are saved at: `$output_folder/Images/Normalized/`

## A.3) Image thresholding and masking <a name="#image_thresholding_and_masking"></a>
Tiff images preprocessed with CellProfiler3:
* Single channel tiff files, as specified in the CellProfiler4 [cp4_preprocessing_cppipe](https://github.com/ciccalab/SIMPLI/wiki/Custom-CellProfiler4-pipelines-for-SIMPLI) pipeline.<br>
The images are named according to this convention: `SAMPLE-LABEL-Preprocessed.tiff`

The images have an associated metadata file: `preprocessed_tiff_metadata.csv`<br>
These images and their metadata are saved at: `$output_folder/Images/Preprocessed/`

# B) Pixel-based analysis <a name="pixel_analysis"></a>

## B.1) Measurement of positve-marker areas <a name="#measurement_of_positve_marker_areas"></a>

The area measurements are saved in `$output_folder/area_measurements.csv`. The file has the following columns: 
* sample_name
* main_marker = combination of markers used to normalize the `marker` `area`.
* marker = main combination of markers measured.
* area = Area positive for the `marker` combination of markers.
* main_marker_area = Area positive for the `main_marker` combination of markers.
* total_ROI_area = Total area of the ROI.
* percentage = `marker` / `main_marker` * 100.

All areas are in pixel<sup>2</sup>.
## B.2) Pixel-based analysis visualisation <a name="#pixel_analysis_visualisation"></a>
These boxplots are generated only if there is a [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) with 2 different categories of samples, and at least one sample per category.<br>
For each valid [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) a pdf file for each `main_marker` is produced. The pdf contains one boxplot for each `marker` [associated](https://github.com/ciccalab/SIMPLI/wiki/Input#area-measurements-metadata-file) to that `main_marker`. The FDR is calculated using the Benjamini-Hochberg procedure for all the `markers` associated to a `main_marker`.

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

