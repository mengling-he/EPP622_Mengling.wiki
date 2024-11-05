```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
mkdir mhe8
cd mhe8
```


# Task 1: Structural variants and/or vcf files

The results are:
Deletion (DEL):17554
Duplication (DUP):470
Insertion (INS):24575
Inversion (INV):1768
Translocation (TRA):0
Unknown (UNK):0

And the procedures are summarized as below:

Under my directory, I will create a directory named "structural_variants" for this task, and change dir into this folder.
```
mkdir structural_variants
cd structural_variants
```

## fastqc
```
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run* .

ls *fastq.gz > files.txt

conda activate fastqc
nano run_fastqc.qsh
```


```
#!/bin/bash
#SBATCH -J fastqc
#SBATCH --nodes=1
#SBATCH --cpus-per-task=3
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --array=1-3

eval "$(conda shell.bash hook)"
conda activate fastqc
infile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" files.txt)
fastqc -t 3 $infile

```


```
sbatch run_fastqc.qsh
```

## read mapping


```
mkdir 2_minimap2
cd 2_minimap2
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11* .

conda activate minimap2

nano run_ minimap2.qsh
```




```
#!/bin/bash
#SBATCH -J minimap2
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=YOURUSERNAME@utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 47 AppSpring_1.0.0_Hap1.Chr11.mmi CherBrave_Run1_m64310e_211208_183918.fastq.gz > CherBrave_Run1.sam
```



```
sbatch minimap2.qsh

nano run_samtools.qsh
```


```
#!/bin/bash
#SBATCH -J samtools
#SBATCH --nodes=1
#SBATCH --cpus-per-task=7
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 00:30:00
#SBATCH --mem=28G
#SBATCH --mail-type=END
#SBATCH --mail-user=mstaton1@utk.edu

module load samtools
samtools sort -m 4G -@ 6 -o CherBrave_Run1.bam CherBrave_Run1.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats
samtools index -@ 6 CherBrave_Run1.bam
```

```
sbatch run_samtools.qsh
```




## variant calling using Sniffles

First, make new directory named "3_sniffles", and enter the folder; create a new environment named sniffles and activate this environment; then, create symbolic link to the bam files and reference genome. Write a .qsh script (run_sniffles.qsh) for the sniffles to run.

```
mkdir 3_sniffles
cd 3_sniffles
conda create -n sniffles bioconda::sniffles
conda activate sniffles


ln -s ../2_minimap2/CherBrave_Run1.bam
ln -s ../2_minimap2/CherBrave_Run1.bam.bai
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11.fasta

nano run_sniffles.qsh
```

run_sniffles.qsh is as follows:
```
#!/bin/bash
#SBATCH -J sniffles 
#SBATCH --nodes=1
#SBATCH --cpus-per-task=11
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate sniffles 


sniffles \
--input CherBrave_Run1.bam \
--reference AppSpring_1.0.0_Hap1.Chr11.fasta \
--vcf CherBrave_Run1.vcf \
--thread 10 \
```

Then run the .qsh file:
```
sbatch run_sniffles.qsh
```

After the job is done, get the stats using survivor:

```
conda activate survivor
SURVIVOR stats CherBrave_Run1.vcf -1 -1 -1 CherBrave_Run1.vcf.stats
```

```
Processing: 44367
Parsing done: 
Tot	DEL	DUP	INS	INV	TRA
44367	17554	470	24575	1768	0
```






# nanopore and/or practice assembly