Outstanding issues:

- Need to upgrade SV pandas usage to 0.19 (or downgrade collapsing / SNV pipeline to 0.16)
- Need to upgrade collapsing pipeline to R 3.5.0 (or downgrade SV module to R 3.4.2)
- Need to have samtools present in PATH (correct version compiled for correct OS)
- Need to have java 8 in PATH

# To install Manta workflow tools:

### 1. Make R 3.5.0 the default for Rscript command:
```
PATH=/opt/common/CentOS_6-dev/R/R-3.5.0/bin/:$PATH
```

### 2. Install `argparse, stringi, vcfR, memuse` 
with that^ same verison / path to R

May need to be installed with gcc 4.9.3
```
/opt/common/CentOS_6-dev/R/R-3.5.0/bin/Rscript -e 'install.packages(c("argparse, stringi, vcfR, memuse"), repos="http://cran.rstudio.com", lib="~/R”)'
```

Also needed ~/.R/Makevars file:
```
CC=gcc-4.9.3
CXX=g++-4.9.3
CC=gcc
CXX=g++
CFLAGS="-std=c99”
```

### 3. Include lib to fix /home/johnsoni/R/stringi/libs/stringi.so

### 4. Install ACCESS_SV 

https://github.com/mskcc/ACCESS_SV/tree/master/

### 5. Install manta tool

# To run Manta workflow:

### 1. Update LD_LIBRARY_PATH for R libraries to work
```
LD_LIBRARY_PATH=/opt/common/CentOS_6/gcc/gcc-4.9.3/lib64:$LD_LIBRARY_PATH
```
(Or you can source the `workspace_init.sh` script, which does this for you)

### 2. Update R version in PATH
The SV pipeline uses R 3.5.0, not 3.4.2 like the collapsing pipeline
```
PATH=/opt/common/CentOS_6-dev/R/R-3.5.0/bin/:$PATH
```

### 3. Source the Virtual Environment and Submit the run
```
source /home/johnsoni/virtualenvs/pipeline_StructuralVariants/bin/activate

pipeline_submit \
  --output_location `pwd` \
  --inputs_file /home/johnsoni/pipeline_StructuralVariants/ACCESS-Pipeline/test/workflows/manta_all_bams_part_1.yaml \
  --workflow /home/johnsoni/pipeline_StructuralVariants/ACCESS-Pipeline/workflows/subworkflows/manta.cwl \
  --batch_system lsf \
  --log_level DEBUG
```
