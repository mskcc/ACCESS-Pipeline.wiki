Welcome to the Innovation-Pipeline wiki!

This project is focused on incorporating methods of "collapsing" a bam file across reads that come from the same initial cfDNA molecule, as determined by the Unique Molecular Indices included during library preparation. 

Our repository consists of the following directories:
- `/cwl_tools`: .cwl files that specify the parameters to be supplied to the underlying tools
- `/vendor_tools` .jar files or prebuilt binaries that can be called from the .cwl files
- `/python_tools` .py files that can be called from the .cwl files
- `/workflows` .cwl files that chain together the .cwl files from `/cwl_tools` into full workflows
- `/runs` saved versions of past runs on various pools
- `/tests` Here we include a test for each cwl_tool, which consists of an `inputs.yaml` file, and short script to run it. There is also a directory of test data with output from each cwl tool, and can be supplied to tests for subsequent steps 
