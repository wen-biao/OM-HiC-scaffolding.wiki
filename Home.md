assembly workflow

#PacBio de novo assembly
## filter the raw reads using SMRTAnalysis

## run Falcon or PBcR assembly
Falcon: fc_run.py ./fc_run.cfg
Configuration file "fc_run.cfg" for running Falcon (for _A. alpina_ genome assembly) :

[General]
job_type = local

# list of files of the initial bas.h5 files
input_fofn = input.fofn
#input_fofn = preads.fofn

input_type = raw
#input_type = preads

# The length cutoff used for seed reads used for initial mapping
length_cutoff = 5000

# The length cutoff used for seed reads usef for pre-assembly
length_cutoff_pr = 6500


jobqueue = your_queue
sge_option_da = -pe smp 8 -q %(jobqueue)s
sge_option_la = -pe smp 4 -q %(jobqueue)s
sge_option_pda = -pe smp 8 -q %(jobqueue)s
sge_option_pla = -pe smp 4 -q %(jobqueue)s
sge_option_fc = -pe smp 4 -q %(jobqueue)s
sge_option_cns = -pe smp 4 -q %(jobqueue)s

pa_concurrent_jobs = 12
ovlp_concurrent_jobs = 12

pa_HPCdaligner_option =  -v -dal24 -t16 -e.70 -l1000 -s1000
ovlp_HPCdaligner_option = -v -dal24 -t32 -h60 -e.96 -l500 -s1000

pa_DBsplit_option = -x500 -s200
ovlp_DBsplit_option = -x500 -s200

falcon_sense_option = --output_multi --min_idt 0.70 --min_cov 4 --local_match_count_threshold 2 --max_n_read 200 --n_core 4 --output_dformat

overlap_filtering_setting = --max_diff 100 --max_cov 180 --min_cov 5 --bestn 10 --n_core 16


PBcR assembly: PBcR -maxCoverage 40 -l alpina -s pacbio.spec -pbCNS -fastq Aalpina.filtered_subreads.fastq genomeSize=375000000 localStaging=/scratch

The configuration file for running PBcR:
merSize=16
mhap=-k 16 --num-hashes 512 --num-min-matches 3 --threshold 0.04 --weighted

useGrid=0
scriptOnGrid=0
gridEngine=LSF

assembleCoverage=25

ovlMemory=32
ovlStoreMemory=32000
threads=32
ovlConcurrency=1
cnsConcurrency=8
merylThreads=32
merylMemory=32000
ovlRefBlockSize=20000
frgCorrThreads = 16
frgCorrBatchSize = 100000
ovlCorrBatchSize = 100000


sgeScript = -pe threads 1
sgeConsensus = -pe threads 8
sgeOverlap = -pe threads 15 –l mem=2GB
sgeCorrection = -pe threads 15 –l mem=2GB
sgeFragmentCorrection = -pe threads 16 –l mem=2GB
sgeOverlapCorrection = -pe threads 1 –l mem=16GB








