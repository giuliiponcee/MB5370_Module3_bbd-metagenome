BBD Metagenome: Assembly
================
Giuliana Ponce
2026-12-04

### **Objective**

The aim of this step was to assemble the Nanopore reads obtained from
black band disease (BBD) lesions in the coral *Acropora hyacinthus* at
Orpheus Island. The reads were combined into longer sequences called
contigs. Since BBD lesions contain a mixture of different
microorganisms, I used Flye in metagenome mode (`--meta`), which is
suitable for working with mixed microbial samples. I also used
`--nano-hq` because the data consisted of high-quality Nanopore reads.
All commands for this step were run inside the flye/ folder.

### **Methods**

#### 1. Link the read data

First, I created a symbolic link to the original read file. This allowed
me to access the data from my project folder without having to copy the
large FASTQ file.

``` bash

cd ~/bbd-metagenome/flye
ln -s /pvol/data/metagenome_assembly/bbd_0.1.fastq.gz .
```

#### 2. Create the Slurm script

The assembly process requires a considerable amount of time and memory,
so I created a Slurm script called `run_flye_bbd.sh` to run it on the
server. The script requested 720 minutes, 12 CPUs and 20 GB of memory.

``` bash
#!/bin/bash
#SBATCH --time=720
#SBATCH --cpus-per-task=12 --mem=20gb

echo "Starting flye bbd in $(pwd) at $(date)"

flye --nano-hq bbd_0.1.fastq.gz --threads 12 --out-dir bbd --meta

echo "Finished flye bbd in $(pwd) at $(date)"
```
