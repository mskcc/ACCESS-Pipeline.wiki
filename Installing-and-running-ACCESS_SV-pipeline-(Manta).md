Outstanding issues:

- Need better solution for having to source ~/.Renviron before every run to get manta to work 
- Need to upgrade SV pandas usage to 0.19 (or downgrade collapsing / SNV pipeline to 0.16)
- Need to upgrade collapsing pipeline to R 3.5.0 (or downgrade SV module to R 3.4.2)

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


# To run Manta workflow:

### 1. Include path for libquadmath.so
```
PATH=/opt/common/CentOS_6/gcc/gcc-4.9.3/lib64:$PATH
```

### 2. Make a `~/.Renviron` file
```
export R_LIBS=/home/johnsoni/R
export R_LIBS_USER=/home/johnsoni/R
```

### 3. Source it before running Manta 

(Manta, or something else, uses it to find the user-installed packages)

This could be avoided by getting Cyriac to install them in the system R packages folder though
and probably that’s fine for DMP

### 4. 
```
LD_LIBRARY_PATH=/opt/common/CentOS_6/gcc/gcc-4.9.3/lib64:/common/lsf/9.1/linux2.6-glibc2.3-x86_64/lib:/opt/common/CentOS_6-dev/R/packages4R/lib:$LD_LIBRARY_PATH
```
^which of these is actually necessary for libquadmath.so?

### 5. need gcc 4.9.3 in path (instead of 4.4.7?)

```
PATH=/opt/common/CentOS_6/gcc/gcc-4.9.3/bin:$PATH
```

### 6. Include these 3^ env vars in —preserve-environment for Toil
