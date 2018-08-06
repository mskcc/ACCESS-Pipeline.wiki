**Hi all!**

This is meant to be an introduction to the frameworks that we use here at MSK to write our bioinformatics pipelines.

**Common Workflow Language:**

[Tutorial on inputs / outputs / CWL tools and CWL workflows](https://www.commonwl.org/user_guide/)

[Join the Gitter community (great place to ask questions about CWL)](https://gitter.im/common-workflow-language/common-workflow-language)

[Ask questions on Biostars (look out for questions by me @ionox0)](https://www.biostars.org/t/cwl/)

**Toil:**

[Documentation (for version 3.15.0)](https://toil.readthedocs.io/en/3.15.0/)

[Join the Gitter community](https://gitter.im/bd2k-genomics-toil/Lobby)

Toil is the "engine" that uses `bsub` under the hood to submit workflow jobs to either IBM's Load Sharing Facility (lsf), or Sun Grid Engine (SGE) job scheduler. You can see the actual place in the code where this bsub happens [here](https://github.com/DataBiosphere/toil/blob/b56318b6f4c0e53d5288e1724e42a61336838674/src/toil/batchSystems/lsf.py#L176).

It is basically doing the same thing that you could do with a python or bash script, but in addition it gives you the ability to specify your workflow in CWL. It automatically parses the `.cwl` files and turns them into a directed, acyclic graph of jobs that get run in the order by which they are dependent on one another. 

(Note that Ian has been using Toil 3.15.0, as recommended by [@mr-c](https://github.com/mr-c), which has support for inputs and outputs of type `Directory` because Waltz and certain other steps of the pipeline create many files at once and this makes it easier to manage those.)

