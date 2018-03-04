This page will become more organized over time, but for now here are some notes that should be helpful for new developers getting started with genomics analysis:

- File formats to familiarize yourself with:
  - [Fastq](https://en.wikipedia.org/wiki/FASTQ_format#Format) (1 ~120 base-pair sequence from this file corresponds to a "read")
  - [Sam](https://en.wikipedia.org/wiki/SAM_(file_format)#Format)
  - Bam == Binary (compressed) Sam
  - [Pileup](https://en.wikipedia.org/wiki/Pileup_format#Format)

- The [GATK best practices](https://software.broadinstitute.org/gatk/best-practices/) are a set of comprehensive standards that describe the basic steps that should be performed to generate variant calls from initial fastq data. We have been using most tools from version 3 of the [GATK](https://github.com/broadgsa/gatk), but may like to upgrade to version 4.

- This repository builds on the steps implemented in the standard GATK pipeline, using two new libraries [Fulcrum](https://github.com/fulcrumgenomics/fgbio) and [Marianas](https://github.com/juberpatel/Marianas). These tools leverage the [UMIs](https://www.illumina.com/science/sequencing-method-explorer/kits-and-arrays/umi.html) on the ends of our reads in order to deduplicate reads that came from the same original DNA molecule in the sample, and thus give us more accurate results for our final "consensus reads".