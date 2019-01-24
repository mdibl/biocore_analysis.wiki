## Documents the purpose, inputs/outputs, and testing parameters for my json_generator application.

### Inputs and Outputs

The inputs of my application are expected to be as follows: A standardized design file containing information such as sample_ID and various protocol components, a path to the fastq read files, and a standardized json template.  The output of my application will be: A modified json file based upon the template, with sample specific reads as inputs (either SE or PE).  For each sample in the design file, there will be an accompanying json file.  

### Psuedocode & General Structure

The general structure of my program is: Load design file into memory.  Load samples with corresponding read files into dictionary.  From each sample in design file, pull sample_id.  Get list of read files for specific sample id (map the two(?), use ML for robust pattern recognition(?)).  Load JSON template, update read1 and read2 fields.  Using sample_id, generate unique sample specific json file.  Repeat for all samples in the given directory.

### Testing and Error Checking

Will need to test for PE and SE reads, and check for correct read matching/mapping with sample_ids provided.

