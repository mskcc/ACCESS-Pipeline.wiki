### 1. `inputBinding` with array inputs:
```
inputs:
  bams:
    type:
      type: array
      items: File
      inputBinding:
        prefix: --input_file
```
Results in:
```
--input_file file_path/DU874145_N.Group0.rg.md.bam \
--input_file file_path/DU874145_T.Group0.rg.md.bam
```
(as is used for Gatk FindCoveredIntervals)

While:
```
inputs:
  bams:
    type:
      type: array
      items: File
    inputBinding:
      prefix: --input_file
      itemSeparator: ','
```
Results in:
```
--input_file file_path/MSK-L-007-bc_IGO_05500_DY_5_S2_aln_RG_MD_IR_FX_BR.bam,file_path/MSK-L-007-bc_IGO_05500_DY_5_S2_aln_RG_MD_IR_FX_BR.bam
```
(as is used for Abra)

### 2. Values in `arguments:` section may take options just like in `inputs:` section
```
argument:
  - valueFrom: "./example/example-files"
    position: 2
    separate: false
    prefix: "-Djava.io.tmpdir="

  - valueFrom: "/usr/local/bin/GenomeAnalysisTK.jar"
    position: 3
    prefix: "-jar"

  - valueFrom: "HaplotypeCaller"
    position: 4
    prefix: "-T"
```