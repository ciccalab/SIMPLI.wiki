# Running SIMPLI

SIMPLI is run as a Nextflow pipeline:

`nextflow run main.nf [COMMAND_LINE_ARGUMENTS] [NEXTFLOW_OPTIONS]`

The most recent version of SIMPLI be downloaded and run from directly from this repository with:
`nextflow run https://github.com/ciccalab/SIMPLI [COMMAND_LINE_ARGUMENTS] [NEXTFLOW_OPTIONS]`

See the Nextflow documentation for more [details](https://www.nextflow.io/docs/latest/sharing.html). 

## Command Line Parameters
SIMPLI accepts the following command line parameters with default values:

### Input                           
* `channel_metadata` = `"$params.data_folder/channel_metadata.csv"`            
* `raw_metadata_file` = `"$baseDir/example_data/sample_metadata.csv"`                        
* `area_measurements_metadata` = `"$baseDir/example_data/marker_area_metadata.csv"`
* `cell_threshold_metadata` = `"$baseDir/example_data/cell_threshold_metadata.csv"`
* `cell_clustering_metadata` = `"$baseDir/example_data/cell_clustering_metadata.csv"`

### Processing
* `cp3_preprocessing_cppipe` = `"single_preprocessing_example.cppipe"`         
* `cp3_segmentation_cppipe` = `"example_segmentation_pipeline.cppipe"`

### Visualization                                                                               
* `high_color` = `"'#FF0000'"`                                                 
* `mid_color` = `"'#FFFFFF'"  `                                                
* `low_color` = `"'#0000FF'" `

### Output  
* `tiff_type` = `"single"`   
* `output_folder` = `"$baseDir/example_output"`                                 
