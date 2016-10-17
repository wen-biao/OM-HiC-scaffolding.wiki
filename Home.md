#  The assembly workflow

## PacBio de novo assembly

step1: filter the raw reads using SMRTAnalysis

step2: run Falcon or PBcR assembly
Falcon: fc_run.py ./fc_run.cfg
Configuration file "fc_run.cfg" for running Falcon (for _A. alpina_ genome assembly) :



PBcR assembly: PBcR -maxCoverage 40 -l alpina -s pacbio.spec -pbCNS -fastq Aalpina.filtered_subreads.fastq genomeSize=375000000 localStaging=/scratch









