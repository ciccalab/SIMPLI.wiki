# SIMPLI's example workflow and dataset
Each installation of SIMPLI includes a self-containe example/test dataset and all the metadata and configuration files required for its analysis.

## SIMPLI's example data and configuration
The example dataset provided with SIMPLI consists of two Imaging Mass Cytometry derived images of normal colon mucosa. The images are derived from the 
ablation of two ROIs from two different FFPE blocks from two individuals who underwent surgery for the removal of colorectal cancers.

### Imaging mass citometry antibody panel
The two example images contain the channels, with the intensities associated to this panel of metal conjugated antibodies.

| Metal         | Marker        | Target Cells / Features      |
| ------------- | ------------- | -------------                |
| Ir191         | DNA1          |  All nucleated cells         |  
| Sm152         | CD45          |   All leukocytes             |
| Yb173         | CD45RO        |     T cells                  |
| Er166         | CD45RA        |       T cells                |    
| Er170         | CD3           |     T cells                  |        
| Dy162         | CD8a          |   T cells                    |
| Ho165         | PD1           |       T cells                |   
| Gd156         | CD4           |   T cells, Macrophages       |         
| Gd155         | FoxP3         |           T cells            |
| Yb171         | CD27          |     B cells, T cells         |            
| Dy161         | CD20          |   B cells                    |  
| Pr141         | IgA           |   B cells                    | 
| Tm169         | IgM           |     B cells                  | 
| Tb159         | CD68          |   Macrophages                |   
| Nd146         | CD16          |   Macrophages                | 
| Lu175         | CD11c         | Macrophages, Dendritic cells |   
| Nd150         | PDL1          | Macrophages, Dendritic Cells |    
| Nd148         | PanKeratin    |     Epithelial Cells         |   
| Gd158         | eCadherin     |    Epithelial Cells          |  
| Er168         | Ki67          |      Proliferating cells     |   
| Nd143         | Vimentin      |   Stromal cells              |   
| Dy164         | CD34          |       Endothelial cells      | 
| Nd142         | SMA           |   Smooth muscle              |               
| Yb176         | CollagenIV    | Basement membrane cells      |      
| Yb174         | CAMK4         |     Various                  |  
| Sm154         | VEGFc         |         Various              |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          
| Sm147         | IFNA5         |           Various            |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 
### Raw image files 
The raw images files used in SIMPLI's example workflow are two `.txt` IMC acquisition files with one Region Of Interest (ROI) each. These files are available in [SIMPLI's repository](https://github.com/ciccalab/SIMPLI/tree/master/test/raw_data) and in your local SIMPLI installation folder: `SIMPLI/test/raw_data/`.

### Example Metadata and Configuration
The [metadata and configuration files](https://github.com/ciccalab/SIMPLI/tree/master/test) required for running an analysis of the example dataset are stored at `SIMPLI/test/` and include:
+ [Configuration file](https://github.com/ciccalab/SIMPLI/wiki/Run) with all the parameters for running SIMPLI.
+ [CellProfiler4 pipelines](https://github.com/ciccalab/SIMPLI/wiki/CellProfiler4-pipelines) for image preprocessing and cell-data extraction.
+ [Metadata files for each step of the analysis](https://github.com/ciccalab/SIMPLI/wiki/Analysis).

### Running the example analysis
The most recent version of SIMPLI be downloaded and run from directly from this repository with:

`nextflow run https://github.com/ciccalab/SIMPLI -profile test`

In alternative the example analysis can be run from an existing installation of SIMPLI with:

`nextflow main.nf -profile test` 

# Analysis of two normal colon mucosa samples with SIMPLI.

## SIMPLI Analysis Steps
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
    + (C.4) [Cell phenotyping] (##cell_phenotyping)
    + (C.4A.1) [Unsupervised clustering](##unsupervised_clustering)
    + (C.4A.2) [Unsupervised clustering visualisation](##unsupervised_clustering_visualisation)
    + (C.4B.1) [Expression thresholding](##expression_thresholding)
    + (C.4B.2) [Expression thresholding visualisation](##expression_thresholding_visualisation)
    + (C.5A.1) [Homotypic spatial analysis](##homotypic_spatial_analysis)
    + (C.5) [Spatial analyses] (##spatial_analyses)
    + (C.5A.1) [Homotypic spatial analysis](##homotypic_spatial_analysis)
    + (C.5A.2) [Homotypic spatial analysis visualisation](##homotypic_spatial_analysis_visualisation)
    + (C.5B.1) [Heterotypic spatial analysis](##heterotypic_spatial_analysis)
    + (C.5B.2) [Heterotypic spatial analysis visualisation](##heterotypic_spatial_analysis_visualisation)

## A) Raw image processing <a name="raw_image_processing"></a>
The first step in the example analysis workflow is the preprocessing of raw images and it consists of 3 processes:
+ (A.1) [Image extraction](##image_extraction)
+ (A.2) [Image normalisation](##image_normalisation)
+ (A.3) [Image thresholding and masking](##image_thresholding_and_masking)

### A.1) Image Extraction <a name="#image_extraction"></a>
In this process tiff files are extracted from the raw acquisition data from imaging mass cytometry:

**Inputs and parameters:**
+ `raw_metadata_file`  =  [test/meatdata/raw_file_metadata.csv](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/raw_file_metadata.csv): [ROI metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#raw-imc-metadata-file).
+ `channel_metadata_file` = [test/meatdata/channel_metadata.csv](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/channel_metadata.csv): [metal and channel metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#channel-metadata-file).
+ `tiff_type` type of tiff = `"single"`  

**Outputs:**
+ Images: Uncompressed single channel 16 bit tiff files (one for each of the 27 selected channels) (`$test_output/Images/Raw/sample_name/sample_name-label-raw.tiff`)
+ Metadata:
    + Metadata for all images from both samples: `$test_output/Images/Raw/raw_tiff_metadata.csv`  
    + By sample metadata for the raw images is also output at at:  
      `$test_output/Images/Raw/sample_name/sample_name-raw_tiff_metadata.csv`
 
### A.2) Image normalisation <a name="#image_normalisation"></a>
This process performs 99th percentile normalisation of the raw tiff images generated in the [Image extraction](##image_extraction) process. 

**Inputs and parameters:**
+ `raw_metadata_file`  with the [raw tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `tiff_type` = `"single"`  

**Outputs:**
+ Normalised Images: Images (uncompressed 16 bit tiff) can be output in two different formats:
    + single channel tiff files (one for each of the selected channels) (`$output_folder/Images/Normalized/sample_name/sample_name-label-normalized.tiff`)
    + .ome.tiff files (one per sample, the order of channels is the same as in the the `channel_metadata` file). (`output_folder/Images/Normalized/sample_name/sample_name-ALL-normalized.ome.tiff`)
+ Metadata:
   + Metadata for all images from all samples: `$output_folder/Images/Normalized/normalized_tiff_metadata.csv`  
   + By sample metadata for the normalised images is also output at at:  
       + `test_output/Images/Normalized/sample_name/sample_name-normalized_tiff_metadata.csv` in long format.
       + `test_output/Images/Normalized/sample_name/sample_name-normalized_tiff_metadata.csv` in CellProfiler4 compatible wide format.

### A.3) Image thresholding and masking <a name="#image_thresholding_and_masking"></a>

This process is used to perform the image preprocessing that will generate the final images, which then will be used as input for the [pixel-based](#pixel_analysis) or the [cell-based](#cell_analysis) analysis. The input images for this process are derived from the images generated in the [Image normalisation](##image_normalisation) process.

**Inputs and parameters:**
+ `normalized_metadata_file` with the [tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `cp4_preprocessing_cppipe` =  [test/cellprofiler_pipelines/preprocessing_example.cppipe](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/cellprofiler_pipelines/preprocessing_example.cppipe). See the [CellProfiler4 pipeline page](https://github.com/ciccalab/SIMPLI/wiki/CellProfiler4-pipelines#image-preprocessing-pipeline) for its requirements.

In this example for each marker we:
1. Generate a mask without background noise by thresholding with the [Threshold](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/imageprocessing.html#threshold) CellProfiler4 module.
2. Mask the normalised image with the mask to remove its background noise with the[MaskImage](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/imageprocessing.html#maskimage) CellProfiler4 module.
3. Save the resulting image as an uncompressed 16 bit single channel tiff file with the [SaveImages](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/fileprocessing.html#saveimages) CellProfiler4 module.

**Outputs:**
+ Preprocessed Images: (uncompressed 16 bit single-channel tiff)  
    `test_output/Images/Preprocessed/sample_name/sample_name-label-Preprocessed.tiff`
+ Metadata:
    + Metadata for all images from all samples `$output_folder/Images/Preprocessed/preprocessed_tiff_metadata.csv`  
    + By sample metadata for the raw images is also output at at:  
       + `test_output/Images/Preprocessed/sample_name/sample_name-preprocessed_metadata.csv` in long format.
       + `test_output/Images/Preprocessed/sample_name-cp4-preprocessed_metadata.csv` in CellProfiler4 compatible wide format.

## B) Pixel-based analysis <a name="pixel_analysis"></a>
The pixel-based approach implemented in SIMPLI enables the quantification of pixels which are positive for a specific marker or combination of markers. These marker-positive areas can be normalised over the area of the whole image, or the areas of an image mask defined by a the combination of any of the input images with logical operators.

### B.1) Measurement of positve-marker areas <a name="#measurement_of_positive_marker_areas"></a>
This process measures the areas of interest and normalises them on the selected image masks according to the input metadata. The input images for this process is derived from images generated in the [image thresholding and masking](##image_thresholding_and_masking) process.

**Inputs and parameters:**
+ `preprocessed_metadata_file` with the [tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `area_measurements_metadata` = `/test/metadata/marker_area_metadata.csv` Path to the `area_measurements_metadata` [file](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/marker_area_metadata.csv).
  
In this example analysis we are measuring the areas of each marker normalised over the areas of the ROI plus the following combinations of markers corresponding to different T cell phenotypes normalised over the area of the T cell population defined by `CD3`: 
+ CD3 & CD45RA,CD3   = Naive T cells.                                                                                                     
+ CD3 & CD8a,CD3     = CD8<sup>+</sup> T cells.                                                                                                     
+ CD3 & CD4 & !CD8a,CD3 = CD4<sup>+</sup>CD8<sup>-</sup> T cells.
We are also measuring the following normalised areas:                                                                                                   
+ CD68 & CD16,CD68 = CD16<sup>+</sup> Macrophages (macrophages are defined as CD68<sup>+</sup> areas).                                                                                                
+ Vimentin,PanKeratin | eCadherin = Vimentin positive areas overlapping epithelial areas (we expect to see very little to no overlap).    

**Outputs:**
The area measurements are saved in `test_output/area_measurements.csv`.

All areas are in pixel<sup>2</sup>.

### B.2) Pixel-based analysis visualisation <a name="#pixel_analysis_visualisation"></a>
Generate boxplots showing the comparisons of the distributions of normalised marker-positive areas between 2 categories of samples.
The input data for this process is derived from 

**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis.
+ `area_measurements_file` Path to the `area_measurements_file`.

FDR is calculated using the number of different `marker` values for each value of `main_marker`.

**Outputs:**
The area measurements are saved in `test_output/Plots/Area_Plots/Boxplots/` a separate folder is created for each `main_marker`.
For each `main_marker` a pdf file (`test_output/Plots/Area_Plots/Boxplots/main_marker/main_marker_area_boxplots.pdf`) containing a boxplot for each value of `marker` associated to that `main_marker`.

## C) Cell-based analysis <a name="cell_analysis"></a>
The cell-based analysis aims to investigate the qualitative and quantitative cell representation within the imaged tissue through (1) cell segmentation, cell phenotyping by unsupervised clustering and expression thresholding and spatial analysis of cell densities (homotypic spatial analysis) and distances (heterotypic spatial analysis).

### C.1) Cell segmentation <a name="#cell_segmentation"></a>
Generate single-cell data is `.csv` format and the cell masks in tiff format. The input data for this process can is derived from images generated in the [image thresholding and masking](##image_thresholding_and_masking) process.

**Inputs and parameters:**
+ `preprocessed_metadata_file` with the [tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `cp4_segmentation_cppipe` = [test/cellprofiler_pipelines/preprocessing_example.cppipe](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/cellprofiler_pipelines/cell_segmentation_example.cppipe) used for cell segmentation. See the [CellProfiler4 pipeline page](https://github.com/ciccalab/SIMPLI/wiki/CellProfiler4-pipelines#cell-segmentation-pipeline) for its requirements.

In this example we:
1. Generate an image corresponding to our cell membranes with the [ImageMath](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/imageprocessing.html#imagemath) CellProfiler4 module, by adding the following channels:
    + CD45
    + Pan-Keratin
    + E-Cadherin
2. Identify the nuclei with the [IdentifyPrimaryObjects](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/objectprocessing.html#identifyprimaryobjects) CellProfiler4 module.
3. Expand the nuclei annotations using the membrane image with the [IdentifySecondaryObjects](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/objectprocessing.html#identifysecondaryobjects) CellProfiler4 module to obtain the cells.
4. Generate the cell masks with the [ConvertObjectsToImage](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/objectprocessing.html#identifyprimaryobjects) CellProfiler4 module.
5. Measure the intensity of each marker in our panel (from the [preprocessed images](##image_thresholding_and_masking) without background noise) with the [MeasureObjectIntensity](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/measurement.html#measureobjectintensity) CellProfiler4 module.
6. Measure the size/shape parameters of each cell with the [MeasureObjectSizeShape](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/measurement.html#measureobjectsizeshape) CellProfiler4 module.
7. Save the cell mask images with the with the [SaveImages](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/fileprocessing.html#saveimages) CellProfiler4 module.
8. Export the single-cell data with all measurements to a `.csv` file (compatible with Excel) with the [ExportToSpreadsheet](https://cellprofiler-manual.s3.amazonaws.com/CellProfiler-4.1.3/modules/fileprocessing.html#exporttospreadsheet) CellProfiler4 module.

**Outputs:**
+ **Single cell data**:
    + Single cell data for all samples: `test_output/Segmentation/unannotated_cells.csv`
    + Single cell data for each sample separately: `test_output/Segmentation/sample_name/sample_name-Cells.csv` 
+ **Cell masks**:  
   Cell masks in uint16 tiff format: `test_output/Segmentation/sample_name/sample_name-Cell_Mask.tiff`
   To each cell is associated a unique identity number from 1 to 2<sup>16</sup>-1. All the pixel belonging to a given cell have their value set to its identity number. Pixels not belonging to any cell are set to 0.  
   These images are compatible with several other tools for downstream analysis including:
   + [CellProfiler4](https://github.com/BodenmillerGroup/cytomapper): The cells can be imported as objects from the image.
   + [Histocat](https://github.com/BodenmillerGroup/histoCAT) 
   + [cytomapper](https://github.com/BodenmillerGroup/cytomapper)

## C.2) Cell masking <a name="#cell_masking"></a>
This process allows to identify cells belonging to different populations or tissue compartments according to the overlap of their areas with those of specific masks. The input images for this process are derived from images generated in the [image thresholding and masking](##image_thresholding_and_masking) process. The input cell masks and single-cell data for this process are derived from the [cell segmentation](##cell_segmentation) process.

**Inputs and parameters:**
+ `preprocessed_metadata_file` with the [tiff image metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#tiff-image-metadata-file).
+ `single_cell_masks_metadata`.
+ `single_cell_data_file`. 
+ `cell_masking_metadata` =  `test/metadata/cell_masking_metadata.csv` [file](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/cell_masking_metadata.csv).

If a cell is positive for more than one cell type, than it is assigned to the cell type defined first (by row order) in the `cell_masking_metadata` file. Cells negative for all cell_types are marked as `UNASSIGNED`.        

In this example analysis we are identifying the following cell types:
1. T Cells by overlap with the `CD3` processed image of at least `10%`.                                                                                               
2. B Cells by overlap with the a mask derived from `CD20 OR CD27`of at least `10%`.                                                                          
3. Macrophages by overlap with the a mask derived from `CD68 AND NOT CD11c` of at least `10%`.                                                                             
4. Dendritic Cells by overlap with a mask derived from `CD11c AND NOT CD68` of at least `10%`.                                                      
5. Epithelial Cells by overlap with a mask derived from `eCadherin OR Pankeratin` of at least `10%`.                                                 
                                                        
**Outputs:**  
The annotated cell table is a .csv table with the same columns as the input table plus the following annotations:
+ `cell_type`: Name used to identify the cell type during the analysis.
+ `CellName`: Unique Cell identity string in the form: `Metadata_sample_name_ObjectNumber`  
The cell type level table is saved at: `test_output/annotated_cells.csv`

## C.3) Cell masking visualisation <a name="#cell_masking_visualisation"></a>
This process allows to plot the results of the [cell masking](##cell_masking) process.

**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis.
+ `single_cell_masks_metadata`.                                                                     
+ `annotated_cell_data_file`.
+ `cell_masking_metadata` =  `test/metadata/cell_masking_metadata.csv` [file](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/cell_masking_metadata.csv).           ` 

**Outputs:**  
The cell type level plots are saved in `test_output/Plots/Cell_Type_Plots/` and they are divided in:
+ **Barplots:** `test_output/Plots/Cell_Type_Plots/Barplots`
    .pdf files with barplots with the proportions of all cell types + unassigned cells in:
    + Each sample: one bar per sample.
    + Category: one bar per category, If the [comparison column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) in the `sample_metadata_file` file contains 2 categories.
    The barplots are divided in the following .pdf files:
        + `dodged_barplots.pdf` = dodged barplots including `"UNASSIGNED"` cells.
        + `dodged_assigned_ony_barplots.pdf` = dodged barplots excluding `"UNASSIGNED"` cells.
        + `stacked_barplots.pdf`  = stacked barplots including `"UNASSIGNED"` cells.
        + `stacked_assigned_only_barplots.pdf`  = stacked barplots excluding `"UNASSIGNED"` cells.

+ **Overlays:** `test_output/Plots/Cell_Type_Plots/Overlays/`  
    + One overlay-sample_name.tiff image per sample. Each cell is coloured by cell type according to the color specified in the [cell types metadata file](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file)
    + overlay_legend.pdf: legend mapping each cell type to its color. 

+ **Boxplots:** `test_output/Plots/Cell_Type_Plots/Boxplots/`  
    A .pdf file is produced with one boxplot for each cell type + unassigned cells. The FDR is calculated with the Benjamini-Hochberg procedure. 

## C.4) Cell Phenotyping <a name="#cell_phenotyping"></a>
In the example analysis we phenotype cells using both phenotyping methods offered by SIMPLI:
+ A) **Unsupervised Clustering**
+ B) **Expression Thresholding**

### C.4A.1) Unsupervised clustering <a name="#unsupervised_clustering"></a>
This process allows to perform unsupervised clustering on cells from one or more set of cells. The input cell data for this process is derived from cell data annotated in the [cell masking](##cell_masking) process.

**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis. If the value of the `comparison` column for the sample is `"NA"`all cells from the sample are excluded from the clustering. 
+ `annotated_cell_data_file`
+ `cell_clustering_metadata` = `test/metadata/cell_thresholding_metadata.csv` [file](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/cell_thresholding_metadata.csv) specifying the clustering parameters.

In this example analysis we are performing unsupervised clustering on T cells with the following markers:
+ [CD3](https://en.wikipedia.org/wiki/CD3_(immunology))
+ [CD45RA](https://en.wikipedia.org/wiki/PTPRC)
+ [CD45RO](https://en.wikipedia.org/wiki/PTPRC)
+ [CD4](https://en.wikipedia.org/wiki/CD4)
+ [CD8a](https://en.wikipedia.org/wiki/CD8A)
+ [Ki67](https://en.wikipedia.org/wiki/Ki-67_(protein))
+ [PD1](https://en.wikipedia.org/wiki/Programmed_cell_death_protein_1)

In the example the clustering is performed at these levels of resolutions:
+ 0.1
+ 0.3
+ 0.5
+ 0.9
+ 1.5

**Outputs:**  
The output files divided by cell type are saved in: `test_output/Cell_Clusters/T_Cells`. This step outputs:
+ Cell cluster table: `T_Cells-clusters.csv` 
+ Cell cluster RData: `T_Cells-clusters.RData` The Seurat 2.3.0 object. See the original [Seurat page]https://github.com/satijalab/seurat/blob/v2.3.0/R/seurat.R) for details. This can be converted to a Seurat object compatible with the latest Seurat version with the [UpdateAssay](https://github.com/satijalab/seurat/blob/master/R/objects.R) function.

A collected clustered cells table is saved at: `test_output/clustered_cells.csv`
 
### C.4A.2) Unsupervised clustering visualization <a name="#unsupervised_clustering_visualisation"></a>
This process allows to plot the results of the [unsupervised clustering](##unsupervised_clustering) process.

**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis. If the value of the `comparison` column for the sample is `"NA"`all cells from the sample are excluded from the clustering. 
+ `clustered_cell_data_file`
+ `cell_clustering_metadata` = `test/metadata/cell_thresholding_metadata.csv` [file](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/cell_thresholding_metadata.csv) specifying the clustering parameters.                                                                             
+ `high_color` = Color for the max expression value in the heatmap or UMAP = "'#FF0000'"`                                                                                         
+ `mid_color` = Color for the midpoint of the expression value in the heatmap or UMAP = `"'#FFFFFF'"`                                                                                          
+ `low_color` = Color for the minimum expression value in the heatmap or UMAP = `"'#0000FF'"`

**Outputs:**  
The plots illustrating the results of the unsupervised clustering are saved in `test_output/Plots/Cell_Cluster_Plots/` and they are divided in:
+ **UMAPs:** `test_output/Plots/Cell_Cluster_Plots/T_Cells/UMAPs/`  
    For each clustering resolution a .pdf file with UMAP plots colored by: 
    + Sample
    + Cluster: clusters at this level of resolution.
    + Marker: [markers used for the clustering](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file).

+ **Boxplots:** `test_output/Plots/Cell_Cluster_Plots/T_Cells/Cluster_Comparisons/`  
      For each level of resolution a .pdf file is produced, the file contains:  
          + Heatmap: showing for each cluster the expression of the [markers used for the clustering](https://github.com/ciccalab/SIMPLI/wiki/Input#cell-types-metadata-file).<br>
          + Boxplots: one for each cluster, with the percentage of cells belonging to that cluster on the total cells in the clustered cell type. The FDR is calculated using the Benjamini-Hochberg procedure for all clusters.


### C.4B.1) Expression thresholding <a name="#expression_thresholding"></a>
This process allows to phenotype cells from one or more set by expression thresholding. The input cell data for this process is derived from cell data annotated in the [cell masking](##cell_masking) process.

**Inputs and parameters:**
+ `annotated_cell_data_file` 
+ `cell_thresholding_metadata` = `test/metadata/cell_thresholding_metadata.csv` [file](https://raw.githubusercontent.com/ciccalab/SIMPLI/master/test/metadata/cell_thresholding_metadata.csv).

In this example analysis we are phenotyping the following cell types:
+ T Cells:
    1. CD8<sup>+</sup> T Cells `CD8a > 0.1`
    2. Ki67<sup>+</sup> CD8<sup>+</sup> T Cells  `CD8a > 0.15 & Ki67 > 0.15`
    3. CD4<sup>+</sup> T Cells `CD4 > 0.1`
    4. Ki67<sup>+</sup> CD4<sup>+</sup> T Cells `CD4 > 0.1 & Ki67 > 0.15`
    5. T Regs `CD4 > 0.1 & FoxP3`
+ Macrophages:
  1. CD16<sup>+</sup> Macrophages `CD16 > 0.1`
+ Dendritic Cells:
  1. CD16<sup>+</sup> Dendritic Cells `CD16 > 0.1`
+ Epithelial_Cells:
  1. Proliferating Epithelium `Ki67 > 0.1`

**Outputs:**  
The thresholded cell table is saved at: `test_output/thresholded_cells.csv`  

### C.4B.2) Expression thresholding visualisation <a name="#expression_thresholding_visualisation"></a>
This process allows to plot the results of the cell phenotyping by the [expression thresholding](##expression_thresholding) process.
The input cell masks for this process are derived from the [cell segmentation](##cell_segmentation) process.

**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis. If the value of the `comparison` column for the sample is `"NA"`, then the sample is excluded from the plotting.
+ `cell_thresholding_metadata` 
+ `single_cell_masks_metadata` 
+ `high_color` = Color for the max expression value in the heatmap or UMAP = `"'#FF0000'"`                                                                                         
+ `mid_color` = Color for the midpoint of the expression value in the heatmap or UMAP = `"'#FFFFFF'"`                                                                                          
+ `low_color` = Color for the minimum expression value in the heatmap or UMAP = `"'#0000FF'"`
 
**Outputs:**  
The output plots are saved at: `test_output/Plots/Cell_Threshold_Plots/` :
+ **Barplots:** `test_output/Plots/Cell_Type_Plots/Barplots`
    .pdf files (one for each `cell_type`) with barplots with the proportions of all `phenotype_name` + unassigned cells in:
    + Each sample: one bar per sample.
    + Category: one bar per category.
 + **Overlays:** `test_output/Plots/Cell_Type_Plots/Overlays/`  
    + One `cell_type-overlay-sample_name.tiff` image for each `cell_type` for each sample. Each cell is coloured by `phenotype_name` according to the color specified in the `color` of the `cell_thresholding_metadata` file.
    + overlay_legend.pdf: legend mapping each cell type to its color. 
+ **Boxplots:** `test_output/Plots/Cell_Threshold_Plots/Boxplots/`      
      For each `cell_type` in the `cell_thresholding_metadata` file a .pdf file is produced, the file contains one boxplot for each `phenotype_name`, with the percentage of cells belonging to that `phenotype_name` on the total cells in the cell phenotype. The FDR is calculated using the Benjamini-Hochberg procedure for all cell phenotypes.
+ **Density Plots**: `test_output/Plots/Cell_Threshold_Plots/Density_Plots/`  
   Density plots showing the distribution of cells of the `cell_type` according to the expression of all the markers in the `threshold_expression` of each `phenotype_name`. The number of cells and the expression values are represented in Log scale.
+ **Heatmaps**: `test_output/Plots/Cell_Threshold_Plots/Heatmaps`   
   For each `cell_type` a .pdf file is produced containing an heatmap showing for each `phenotype_name` the expression of the markers specified in the `plotting_markers` column of the `cell_thresholding_metadata` file.

## C.5) Spatial Analyses <a name="#spatial_analyses"></a>
In the example analysis we perform both types of spatial analyses provided by SIMPLI:
+ A) **Homotypic spatial analysis** = Analysis of high density clusters of cells of a given phenotypes.
+ B) **Heterotypic spatial analysis** = Analysis of the minimum distance distribution between different cell phenotypes.

## C.5A.1) Homotypic spatial analysis <a name="#homotypic_spatial_analysis"></a>
This process allows to identify high-density aggregations of cells of a given cell type or phenotype using the [DBSCAN: Density-Based Spatial Clustering and Application with Noise](https://www.aaai.org/Papers/KDD/1996/KDD96-037.pdf?source=post_page) algorithm as implemented in the [fpc R Package](https://cran.r-project.org/web/packages/fpc/).
The input annotated cell data for this process are derived from:  
+ Annotated cells from the [cell masking](##cell_masking) process or supplied through the `annotated_cell_data_file` file parameter.                                                                                                                                             
+ Cells phenotyped from the [expression thresholding](##expression_thresholding) process or supplied through`thresholded_cell_data_file` file parameter. 
The analyses can be performed on cell types and phenotypes also from the [unsupervised clustering](##unsupervised_clustering) process or supplied through the`clustered_cell_data_file` file parameter, but this is not showcased in the example analysis.                 .

**Inputs and parameters:**
+ `homotypic_interactions_metadata`  
+ File/s with the cell data

**Outputs:**  
The output of this process is stored at: `test_output/Homotypic_interactions`
+ Files for individual `cell_types` are stored at: `test_output/Homotypic_interactions/cell_type/cell_type-homotypic_clusters.csv`
+ A total file collecting the annotations for all `cell_types` are stored at: `test_output/Homotypic_interactions/homotypic_interactions.csv`

## C.5A.2) Homotypic spatial analysis visualisation <a name="#homotypic_spatial_analysis_visualisation"></a>
This process allows to plot the results of the [homotypic spatial analysis](##homotypic_spatial_analysis) process.
The input annotated cell data for this process is derived from the [homotypic spatial analysis](##homotypic_spatial_analysis) process, while the input cell masks for this process are derived from the [cell segmentation](##cell_segmentation) process.

**Inputs and parameters:**
+ `homotypic_interactions_metadata` 
+ `single_cell_masks_metadata` 

**Outputs:**  
The output of this process is stored at: `test_output/Plots/Homotypic_interactions_Plots`:
Position maps: Map of the image showing dots representing the position of the centroid of each cell in the image. Cells are colored in:
+ `black`: cells not belonging to a DBSCAN cluster.
+ `color` from the `thresholded_cell_data_file`: cells belonging to a DBSCAN cluster.
One file for each cell type / phenotype for each sample named: `test_output/Plots/Homotypic_Interaction_Plots/cell_type/cell_type-CRC_1-homotypic.pdf`.
  
## C.5B.1) Heterotypic spatial analysis <a name="#heterotypic_spatial_analysis"></a>
This process allows to measure the distribution of the minimum distances between cells of two user defined cell types or phenotypes. This process measueres the distances between all cells of the 1st cell type or phenotype and all cells of the 2nd cell or phenotype, and for each cell of the first cell type or phenotype it returns the minimum distance to a cell of the 2nd cell type or phenotype.
The input annotated cell data for this process can be derived from:  
+ Annotated cells from the [cell masking](##cell_masking) process or supplied through the `annotated_cell_data_file` file parameter.                                                                                  
+ Cells phenotyped from the [unsupervised clustering](##unsupervised_clustering) process or supplied through the`clustered_cell_data_file` file parameter.                                                                                  
+ Cells phenotyped from the [expression thresholding](##expression_thresholding) process or supplied through`thresholded_cell_data_file` file parameter. 
The analyses can be performed on cell types and phenotypes from any combination of these three sources.

**Inputs and parameters:**  
+ `heterotypic_interactions_metadata` metadata file with the following columns:
    + `cell_file1`: File to read the cell annotations for the first cell type or phenotype from; it must be one of:
        + `identification`: annotated cells from the [cell masking](##cell_masking) process or supplied through the `annotated_cell_data_file` file parameter.      
        + `thresholding`: cells phenotyped from the [unsupervised clustering](##unsupervised_clustering) process or supplied through the`clustered_cell_data_file` file parameter.
        + `clustering`: cells phenotyped from the [expression thresholding](##expression_thresholding) process or supplied through`thresholded_cell_data_file` file parameter. 
    + `cell_type_column1`: Name of the column in the `cell_file` containing the annotation of the first cell tyte or phenotype.
    + `cell_type1`:  Name of the cell type or phenotype to cluster, must match one of the values of the first `cell_type_column` in the `cell_file`.
    + `cell_file2`: File to read the cell annotations for the second cell type or phenotype from; it must be one of:
        + `identification`: annotated cells from the [cell masking](##cell_masking) process or supplied through the `annotated_cell_data_file` file parameter.      
        + `thresholding`: cells phenotyped from the [unsupervised clustering](##unsupervised_clustering) process or supplied through the`clustered_cell_data_file` file parameter.
        + `clustering`: cells phenotyped from the [expression thresholding](##expression_thresholding) process or supplied through`thresholded_cell_data_file` file parameter. 
    + `cell_type_column2`: Name of the column in the `cell_file` containing the annotation of the second cell tyte or phenotype.
    + `cell_type2`:  Name of the cell type or phenotype to cluster, must match one of the values of the second `cell_type_column` in the `cell_file`.
 + `cell_file`s:  
    One for each of the values of the `cell_file` column of the `heterotypic_interactions_metadata` file. It must have these columns: 
   + `cell_type_column`: Name of the column in the `cell_file` containing the annotation of the cell tyte or phenotype to cluster.
   + `Metadata_sample_name`: Sample name matching a value in the `sample_metadata_file` file. 
   + `CellName`: unique identifier for each cell.
   + `Location_Center_X`: X coordinate of the cell centroid in the image.
   + `Location_Center_Y`: Y coordinate of the cell centroid in the image.     

**Outputs:**  
The output of this process is saved at: `$output_folder/Heterotypic_interactions/`             
+ Files for individual combinations cell type or phenotype are stored at: `$output_folder/Heterotypic_interactions/cell_type1-cell_type2/cell_type1-cell_type2-distances.csv`
+ A total file collecting the annotations for all `cell_types` are stored at: `$output_folder/Heterotypic_interactions/heterotypic_interactions.csv`

These files contain the following columns:
+ `Metadata_sample_name`: Sample name matching a value in the `sample_metadata_file` file. 
+ `CellName1`: Unique identifier for each cell.
+ `Location_Center_X1`: X coordinate of the cell centroid in the image.
+ `Location_Center_Y1`: Y coordinate of the cell centroid in the image.
+ `spatial_analysis_cell_type1`: Cell type or phenotype of `CellName1`. 
+ `CellName2`: Unique identifier for each cell.
+ `Location_Center_X2`: X coordinate of the cell centroid in the image.
+ `Location_Center_Y2`: Y coordinate of the cell centroid in the image.
+ `spatial_analysis_cell_type2`: Cell type or phenotype of `CellName2`.
+ `distance` = Euclidean distance distance between: `CellName1`(`Location_Center_X1`, `Location_Center_Y1`) `CellName2`(`Location_Center_X2`, `Location_Center_Y2`). The distance is measured in pixel.  

This process can be skipped by setting the `skip_heterotypic_interactions` [parameter](https://github.com/ciccalab/SIMPLI/wiki/Run#selection-of-analysis-steps) to `true`.

## C.5B.2) Heterotypic spatial analysis visualisation <a name="#heterotypic_spatial_analysis_visualisation"></a>
This process allows to plot the results of the heterotypic distance analysis by the [heterotypic spatial analysis](##heterotypic_spatial_analysis) process.
The input annotated cell data for this process can be derived from:  
+ Distance data generated in the [heterotypic spatial analysis](##heterotypic_spatial_analysis) process.
+ Distance data supplied with the `heterotypic_interactions_file` parameter if the [heterotypic spatial analysis](##heterotypic_spatial_analysis) process is skipped.
    
**Inputs and parameters:**
+ `sample_metadata_file` with the [metadata](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of all samples used in the analysis. If the value of the `comparison` column for the sample is `"NA"`, then no plotting is performed for this sample. 
+ `heterotypic_interactions_file`

**Outputs:**  
The outputs of this process are stored at: `$output_older/Plots/Heterotypic_Interaction_Plots/`.  
For each `spatial_analysis_cell_type1`-`spatial_analysis_cell_type2` pair there is a folder `$test_output/Plots/Heterotypic_Interaction_Plots/spatial_analysis_cell_type1-spatial_analysis_cell_type2/` with the following plots:  
+ `spatial_analysis_cell_type1-spatial_analysis_cell_type2-all-heterotypic.pdf`: density plot with all the cells.  
+ `spatial_analysis_cell_type1-spatial_analysis_cell_type2-by_category-heterotypic.pdf` (optional): density plot with the cells divided by sample category. If the [comparison metadata column](https://github.com/ciccalab/SIMPLI/wiki/Input#sample-metadata-file) of the `sample_metadata_file` has at least 2 (non `"NA"`) categories. 
