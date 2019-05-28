### 1.

Syntax:
```
arguments: $(inputs.genotyping_bams_ids.map(function(b, i) { return '--bam ' + b + ':' + inputs.genotyping_bams[i].path }))
```
Result:
```
[job fillout] /scratch/tmppMZj4M$ /ifs/work/bergerm1/Innovation/software/maysun/GetBaseCountsMultiSample/GetBaseCountsMultiSample \
    '--bam MSK-L-115_T_S1_001:/scratch/tmpOBx1XD/stg89abe445-6055-4a0e-bfc3-94886e8663ad/MSK-L-115_T_S1_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-115_N_S7_001:/scratch/tmpOBx1XD/stg79d4f7b3-cb52-42c3-8f9c-2514914034bd/MSK-L-115_N_S7_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-119_T_S2_001:/scratch/tmpOBx1XD/stg41326a29-36bd-47e8-b45d-fc4f6464f202/MSK-L-119_T_S2_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-119_N_S8_001:/scratch/tmpOBx1XD/stg72912bbc-3c80-45aa-afb5-c73151498975/MSK-L-119_N_S8_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-129_T_S3_001:/scratch/tmpOBx1XD/stg9f0e4fed-8e7b-426d-9412-cc570ca08ff5/MSK-L-129_T_S3_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-129_N_S9_001:/scratch/tmpOBx1XD/stg0ce6b6c6-d5ac-4e2a-88c9-895e97eaf5aa/MSK-L-129_N_S9_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M15_S4_001-SIMPLEX:/scratch/tmpOBx1XD/stg5811bf78-3d8b-40d2-a0ba-32367674b2af/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam F7_S5_001-SIMPLEX:/scratch/tmpOBx1XD/stgf42a51ac-09a2-4339-88a7-81bca4cfcd1c/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M13_S6_001-SIMPLEX:/scratch/tmpOBx1XD/stg0c2dbb51-be2e-4ac0-91ff-a9511815c1f6/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M12_S4_001-SIMPLEX:/scratch/tmpOBx1XD/stged5d053e-1a8b-4a62-a758-9857ffa3e339/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M15_S4_001-CURATED:/scratch/tmpOBx1XD/stg5811bf78-3d8b-40d2-a0ba-32367674b2af/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam F7_S5_001-CURATED:/scratch/tmpOBx1XD/stgf42a51ac-09a2-4339-88a7-81bca4cfcd1c/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M13_S6_001-CURATED:/scratch/tmpOBx1XD/stg0c2dbb51-be2e-4ac0-91ff-a9511815c1f6/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M12_S4_001-CURATED:/scratch/tmpOBx1XD/stged5d053e-1a8b-4a62-a758-9857ffa3e339/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    --filter_duplicate \
    0 \
    --fragment_count \
    1 \
    --maf \
    /scratch/tmpOBx1XD/stg90712f42-4397-41a1-805c-0cb70c756df8/MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv.maf \
    --maq \
    20 \
    --omaf \
    --output \
    MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv_fillout.maf \
    --fasta \
    /scratch/tmpOBx1XD/stg0b998726-136e-4cd6-bef6-4e144360c26d/Homo_sapiens_assembly19.fasta \
    --thread \
    10
```

### 2

Syntax:
```
function() {
	return inputs.genotyping_bams_ids.map(function(b, i) {
		return '--bam ' + b + ':' + inputs.genotyping_bams[i].path
	})
}
```
Result:




### 3.

Syntax:
```
arguments: $(inputs.genotyping_bams_ids.map(function(b, i) { return '--bam ' + b + ':' + inputs.genotyping_bams[i].path }).join(' '))
```
Result:
```
[job fillout] /scratch/tmpwOJopN$ /ifs/work/bergerm1/Innovation/software/maysun/GetBaseCountsMultiSample/GetBaseCountsMultiSample \
    '--bam MSK-L-115_T_S1_001:/scratch/tmpc0sHGp/stg7d364faa-b7bd-4fbc-b03f-42951db70762/MSK-L-115_T_S1_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-115_N_S7_001:/scratch/tmpc0sHGp/stg5e089128-2054-435e-b3de-564543bd84d1/MSK-L-115_N_S7_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-119_T_S2_001:/scratch/tmpc0sHGp/stg86663af3-7093-4b8f-8985-8b0b56760be1/MSK-L-119_T_S2_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-119_N_S8_001:/scratch/tmpc0sHGp/stg4cd8c4b2-1569-482e-a653-34d3bb179144/MSK-L-119_N_S8_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-129_T_S3_001:/scratch/tmpc0sHGp/stgeb5d2969-c0a0-4e87-99fb-c656dbc9744e/MSK-L-129_T_S3_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-129_N_S9_001:/scratch/tmpc0sHGp/stg8a6c08c6-137b-449a-b8f0-f730cf4c529a/MSK-L-129_N_S9_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M15_S4_001-SIMPLEX:/scratch/tmpc0sHGp/stg648f24d1-eb61-4fa6-94aa-210b0e686d9d/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam F7_S5_001-SIMPLEX:/scratch/tmpc0sHGp/stgcafa8a3b-70c3-407b-b81f-6a01fc105587/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M13_S6_001-SIMPLEX:/scratch/tmpc0sHGp/stg547f3254-e629-43c1-8205-59bb4c06d541/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M12_S4_001-SIMPLEX:/scratch/tmpc0sHGp/stg7662045c-6fb2-47d8-8511-88a889b70298/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M15_S4_001-CURATED:/scratch/tmpc0sHGp/stg648f24d1-eb61-4fa6-94aa-210b0e686d9d/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam F7_S5_001-CURATED:/scratch/tmpc0sHGp/stgcafa8a3b-70c3-407b-b81f-6a01fc105587/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M13_S6_001-CURATED:/scratch/tmpc0sHGp/stg547f3254-e629-43c1-8205-59bb4c06d541/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M12_S4_001-CURATED:/scratch/tmpc0sHGp/stg7662045c-6fb2-47d8-8511-88a889b70298/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    --filter_duplicate \
    0 \
    --fragment_count \
    1 \
    --maf \
    /scratch/tmpc0sHGp/stg761a7615-eb88-48f8-adc1-c716af737d8d/MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv.maf \
    --maq \
    20 \
    --omaf \
    --output \
    MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv_fillout.maf \
    --fasta \
    /scratch/tmpc0sHGp/stg925a5fe2-809f-4f39-b56c-f8d2bac9579e/Homo_sapiens_assembly19.fasta \
    --thread \
    10
```

### 4.

Syntax:
```
valueFrom: $(inputs.genotyping_bams_ids.map(function(b, i) { return '--bam ' + b + ':' + inputs.genotyping_bams[i].path }))
```
Result:
```
[job fillout] /scratch/tmpSklGsb$ /ifs/work/bergerm1/Innovation/software/maysun/GetBaseCountsMultiSample/GetBaseCountsMultiSample \
    '--bam MSK-L-115_T_S1_001:/scratch/tmphVOtdf/stg9a29a46d-8c34-486a-94ad-0d72b9d17d78/MSK-L-115_T_S1_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-115_N_S7_001:/scratch/tmphVOtdf/stg278cbc34-7de2-49f2-8b2b-8e56d4884639/MSK-L-115_N_S7_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-119_T_S2_001:/scratch/tmphVOtdf/stg36b868e3-91ca-494c-986e-a2222ac1c9c2/MSK-L-119_T_S2_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-119_N_S8_001:/scratch/tmphVOtdf/stg7376f384-51d9-446f-b205-ed8bf88e8c00/MSK-L-119_N_S8_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-129_T_S3_001:/scratch/tmphVOtdf/stgbde0b313-eedf-45ec-9732-6481f6a7e7f5/MSK-L-129_T_S3_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam MSK-L-129_N_S9_001:/scratch/tmphVOtdf/stg596c8376-0a5c-4b5d-a2a7-e6222d407c1e/MSK-L-129_N_S9_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M15_S4_001-SIMPLEX:/scratch/tmphVOtdf/stg8a1bd053-2e82-4c16-a713-cccfd1342f8e/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam F7_S5_001-SIMPLEX:/scratch/tmphVOtdf/stg998fc47b-d098-4d7e-8114-260c14e66c67/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M13_S6_001-SIMPLEX:/scratch/tmphVOtdf/stgc3c8f809-3eac-415c-9106-960b51ce7cc7/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M12_S4_001-SIMPLEX:/scratch/tmphVOtdf/stge7911c6d-6548-4ce1-9111-d8d9f13f8010/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M15_S4_001-CURATED:/scratch/tmphVOtdf/stg8a1bd053-2e82-4c16-a713-cccfd1342f8e/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam F7_S5_001-CURATED:/scratch/tmphVOtdf/stg998fc47b-d098-4d7e-8114-260c14e66c67/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M13_S6_001-CURATED:/scratch/tmphVOtdf/stgc3c8f809-3eac-415c-9106-960b51ce7cc7/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    '--bam M12_S4_001-CURATED:/scratch/tmphVOtdf/stge7911c6d-6548-4ce1-9111-d8d9f13f8010/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    --filter_duplicate \
    0 \
    --fragment_count \
    1 \
    --maf \
    /scratch/tmphVOtdf/stg1519f833-226a-48ed-bf53-a628bb52dde8/MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv.maf \
    --maq \
    20 \
    --omaf \
    --output \
    MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv_fillout.maf \
    --fasta \
    /scratch/tmphVOtdf/stgabe438e8-3395-4e58-899a-c09ba1703aa2/Homo_sapiens_assembly19.fasta \
    --thread \
    10
```

### 5.

Syntax: With .join(' ')
```
valueFrom: ${
  return inputs.genotyping_bams_ids.map(function(b, i) { return '--bam ' + b + ':' + inputs.genotyping_bams[i].path }).join(' ')
}
```
Result:
```
[job fillout] /scratch/tmpwOJopN$ /ifs/work/bergerm1/Innovation/software/maysun/GetBaseCountsMultiSample/GetBaseCountsMultiSample \
    '--bam MSK-L-115_T_S1_001:/scratch/tmpc0sHGp/stg7d364faa-b7bd-4fbc-b03f-42951db70762/MSK-L-115_T_S1_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-115_N_S7_001:/scratch/tmpc0sHGp/stg5e089128-2054-435e-b3de-564543bd84d1/MSK-L-115_N_S7_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-119_T_S2_001:/scratch/tmpc0sHGp/stg86663af3-7093-4b8f-8985-8b0b56760be1/MSK-L-119_T_S2_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-119_N_S8_001:/scratch/tmpc0sHGp/stg4cd8c4b2-1569-482e-a653-34d3bb179144/MSK-L-119_N_S8_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-129_T_S3_001:/scratch/tmpc0sHGp/stgeb5d2969-c0a0-4e87-99fb-c656dbc9744e/MSK-L-129_T_S3_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam MSK-L-129_N_S9_001:/scratch/tmpc0sHGp/stg8a6c08c6-137b-449a-b8f0-f730cf4c529a/MSK-L-129_N_S9_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M15_S4_001-SIMPLEX:/scratch/tmpc0sHGp/stg648f24d1-eb61-4fa6-94aa-210b0e686d9d/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam F7_S5_001-SIMPLEX:/scratch/tmpc0sHGp/stgcafa8a3b-70c3-407b-b81f-6a01fc105587/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M13_S6_001-SIMPLEX:/scratch/tmpc0sHGp/stg547f3254-e629-43c1-8205-59bb4c06d541/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M12_S4_001-SIMPLEX:/scratch/tmpc0sHGp/stg7662045c-6fb2-47d8-8511-88a889b70298/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M15_S4_001-CURATED:/scratch/tmpc0sHGp/stg648f24d1-eb61-4fa6-94aa-210b0e686d9d/M15_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam F7_S5_001-CURATED:/scratch/tmpc0sHGp/stgcafa8a3b-70c3-407b-b81f-6a01fc105587/F7_S5_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M13_S6_001-CURATED:/scratch/tmpc0sHGp/stg547f3254-e629-43c1-8205-59bb4c06d541/M13_S6_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam --bam M12_S4_001-CURATED:/scratch/tmpc0sHGp/stg7662045c-6fb2-47d8-8511-88a889b70298/M12_S4_001_cl_aln_srt_MD_IR_FX_BR__aln_srt_IR_FX-duplex.bam' \
    --filter_duplicate \
    0 \
    --fragment_count \
    1 \
    --maf \
    /scratch/tmpc0sHGp/stg761a7615-eb88-48f8-adc1-c716af737d8d/MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv.maf \
    --maq \
    20 \
    --omaf \
    --output \
    MSK-L-115_T.MSK-L-115_N.combined-variants.vep_taggedHotspots_rmv_fillout.maf \
    --fasta \
    /scratch/tmpc0sHGp/stg925a5fe2-809f-4f39-b56c-f8d2bac9579e/Homo_sapiens_assembly19.fasta \
    --thread \
    10
```

### 6. `inputBinding` with array inputs:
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
--input_file file_path/AFHS_N.Group0.rg.md.bam \
--input_file file_path/ASIF_T.Group0.rg.md.bam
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
--input_file file_path/SAID_aln_RG_MD_IR_FX_BR.bam,file_path/ADHF_aln_RG_MD_IR_FX_BR.bam
```
(as is used for Abra)

### 7. Values in `arguments:` section may take options just like in `inputs:` section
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