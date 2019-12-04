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

