Welcome to the Innovation-Pipeline wiki!

This project is focused on incorporating methods of "collapsing" a bam file across reads that come from the same initial cfDNA molecule, as determined by the Unique Molecular Indices included during library preparation. 

We use [Toil](https://toil.readthedocs.io/en/3.15.0/) and [CWL](https://www.commonwl.org/v1.0/) to combine various tools into a pipeline for collapsing UMI-tagged DNA molecules.

Our repository consists of the following directories:
- `/cwl_tools`: .cwl files that specify the parameters to be supplied to the underlying tools
- `/python_tools` .py files that can be called from the .cwl files
- `/workflows` .cwl files that chain together the .cwl files from `/cwl_tools` into full workflows
- `/test` test `inputs.yaml` files and data 