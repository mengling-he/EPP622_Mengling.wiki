For this test, I will choose the first two options: Structural variants and Assembly.

First, login on Isaac and go to the directory as below and create my own directory.

```
cd /lustre/isaac/proj/UTK0318/test3/analysis/
mkdir mhe8
cd mhe8
```


# Task 1: Structural variants and/or vcf files

First, I will list my answers:
#### Answer:

The results are:
Deletion (DEL):17554
Duplication (DUP):470
Insertion (INS):24575
Inversion (INV):1768
Translocation (TRA):0
Unknown (UNK):0

```
Processing: 44367
Parsing done: 
Tot	DEL	DUP	INS	INV	TRA
44367	17554	470	24575	1768	0
```

Compared with the results from CuteSV which is:
```
Tot	DEL	DUP	INS	INV	TRA
38139	19912	389	17676	162	0
```

We can see that sniffles find more SV while finding more Insertions and Inversions, and there are more deletions in CuteSv. Duplication are almost similar in the two results.



#### Procedures:
And the procedures are summarized as below:

Under my directory, I will create a directory named "structural_variants" for this task, and change dir into this folder.
```
mkdir structural_variants
cd structural_variants
```

## 1. fastqc
First, do the fastqc on the fastq  files:
```
mkdir 1_fastqc
cd 1_fastqc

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

## 2. read mapping

Then,  use minimap2 to map the read, then use ```samtools``` to Convert sam file to sorted bam file. 
```
mkdir 2_minimap2
cd 2_minimap2

ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/CherBrave_Run1_m64310e_211208_183918.fastq.gz
ln -s /lustre/isaac/proj/UTK0318/dogwood_genome/raw_data/AppSpring_1.0.0_Hap1.Chr11* .

conda activate minimap2

nano run_minimap2.qsh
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
#SBATCH --mail-user=mhe8@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate minimap2
minimap2 -ax map-hifi -t 47 AppSpring_1.0.0_Hap1.Chr11.mmi CherBrave_Run1_m64310e_211208_183918.fastq.gz > CherBrave_Run1.sam
```



```
sbatch run_minimap2.qsh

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
#SBATCH --mail-user=mhe8@vols.utk.edu

module load samtools
samtools sort -m 4G -@ 6 -o CherBrave_Run1.bam CherBrave_Run1.sam
samtools flagstat CherBrave_Run1.bam > CherBrave_Run1.stats
samtools index -@ 6 CherBrave_Run1.bam
```

```
sbatch run_samtools.qsh
```

Now, we got the bam files.


## 3. variant calling using Sniffles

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

The file 'run_sniffles.qsh' is as follows:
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

After the job is done, get the stats using ```survivor```:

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






# Task 2: nanopore and/or practice assembly


#### result

+ number of input reads:253650

This is done by:
```
(fastqc) [mhe8@login1 1_flye]$ num_reads=$(wc -l </lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq)
(fastqc) [mhe8@login1 1_flye]$ num_reads=$((num_reads / 4))
(fastqc) [mhe8@login1 1_flye]$ echo "Number of reads: $num_reads"
```

+ scaffold/contig statistics for each assembly 
```
A	C	G	T	N	IUPAC	Other	GC	GC_stdev
0.3242	0.1762	0.1752	0.3243	0.0000	0.0000	0.0000	0.3514	0.0550

Main genome scaffold total:         	621
Main genome contig total:           	621
Main genome scaffold sequence total:	37.327 MB
Main genome contig sequence total:  	37.327 MB  	0.000% gap
Main genome scaffold N/L50:         	44/178.216 KB
Main genome contig N/L50:           	44/178.216 KB
Main genome scaffold N/L90:         	268/25.954 KB
Main genome contig N/L90:           	268/25.954 KB
Max scaffold length:                	1.928 MB
Max contig length:                  	1.928 MB
Number of scaffolds > 50 KB:        	159
% main genome in scaffolds > 50 KB: 	79.48%


Minimum 	Number        	Number        	Total         	Total         	Scaffold
Scaffold	of            	of            	Scaffold      	Contig        	Contig  
Length  	Scaffolds     	Contigs       	Length        	Length        	Coverage
--------	--------------	--------------	--------------	--------------	--------
    All 	           621	           621	    37,326,785	    37,326,785	 100.00%
    500 	           621	           621	    37,326,785	    37,326,785	 100.00%
   1 KB 	           615	           615	    37,321,420	    37,321,420	 100.00%
 2.5 KB 	           580	           580	    37,261,992	    37,261,992	 100.00%
   5 KB 	           526	           526	    37,057,121	    37,057,121	 100.00%
  10 KB 	           430	           430	    36,337,483	    36,337,483	 100.00%
  25 KB 	           278	           278	    33,874,905	    33,874,905	 100.00%
  50 KB 	           159	           159	    29,666,960	    29,666,960	 100.00%
 100 KB 	            83	            83	    23,924,221	    23,924,221	 100.00%
 250 KB 	            34	            34	    16,514,379	    16,514,379	 100.00%
 500 KB 	             8	             8	     7,984,049	     7,984,049	 100.00%
   1 MB 	             3	             3	     4,996,304	     4,996,304	 100.00%
```
+ BUSCO/compleasm for assembly:
```
## lineage: eukaryota_odb10
S:15.29%, 39
D:0.00%, 0
F:1.18%, 3
I:0.00%, 0
M:83.53%, 213
N:255
## lineage: eudicots_odb10
S:11.91%, 277
D:0.43%, 10
F:0.43%, 10
I:0.00%, 0
M:87.23%, 2029
N:2326

```




#### procedures

## 1. use flye to assemble

First, I will make a new directory under my own folder named "assembly". Under directory assembly, I will create a new folder named '1_flye'. In this folder I will activate flye environment and run flye using the script 'run_flye.qsh':
```
cd /lustre/isaac/proj/UTK0318/test3/analysis/mhe8/
mkdir assembly
cd assembly
mkdir 1_flye
cd 1_flye
conda activate flye
nano run_flye.qsh
```

The file 'run_flye.qsh' is as follows:

```
#!/bin/bash
#SBATCH -J flye
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mem=192G
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mhe8@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate flye

flye \
        --nano-raw /lustre/isaac/proj/UTK0318/test3/raw_data/citrus/microcitrus_australasica_nanopore.4.fastq \
        --genome-size 315m \
        --threads 48 \
        --out-dir /lustre/isaac/proj/UTK0318/test3/analysis/mhe8/assembly/1_flye 
```


```
sbatch run_flye.qsh
```


## 2. BBMap

run ```BBMap``` and check the stats:
```
conda activate bbmap
stats.sh in=assembly.fasta > assembly.fasta.stats
```
The result is:
```
A	C	G	T	N	IUPAC	Other	GC	GC_stdev
0.3242	0.1762	0.1752	0.3243	0.0000	0.0000	0.0000	0.3514	0.0550

Main genome scaffold total:         	621
Main genome contig total:           	621
Main genome scaffold sequence total:	37.327 MB
Main genome contig sequence total:  	37.327 MB  	0.000% gap
Main genome scaffold N/L50:         	44/178.216 KB
Main genome contig N/L50:           	44/178.216 KB
Main genome scaffold N/L90:         	268/25.954 KB
Main genome contig N/L90:           	268/25.954 KB
Max scaffold length:                	1.928 MB
Max contig length:                  	1.928 MB
Number of scaffolds > 50 KB:        	159
% main genome in scaffolds > 50 KB: 	79.48%


Minimum 	Number        	Number        	Total         	Total         	Scaffold
Scaffold	of            	of            	Scaffold      	Contig        	Contig  
Length  	Scaffolds     	Contigs       	Length        	Length        	Coverage
--------	--------------	--------------	--------------	--------------	--------
    All 	           621	           621	    37,326,785	    37,326,785	 100.00%
    500 	           621	           621	    37,326,785	    37,326,785	 100.00%
   1 KB 	           615	           615	    37,321,420	    37,321,420	 100.00%
 2.5 KB 	           580	           580	    37,261,992	    37,261,992	 100.00%
   5 KB 	           526	           526	    37,057,121	    37,057,121	 100.00%
  10 KB 	           430	           430	    36,337,483	    36,337,483	 100.00%
  25 KB 	           278	           278	    33,874,905	    33,874,905	 100.00%
  50 KB 	           159	           159	    29,666,960	    29,666,960	 100.00%
 100 KB 	            83	            83	    23,924,221	    23,924,221	 100.00%
 250 KB 	            34	            34	    16,514,379	    16,514,379	 100.00%
 500 KB 	             8	             8	     7,984,049	     7,984,049	 100.00%
   1 MB 	             3	             3	     4,996,304	     4,996,304	 100.00%
```

## 3.  Compleasm

Make a new directory '2_compleasm' under my own folder, and then create a symbolic link to the fasta file in previous step. Activate the compleasm environment and run the 'run_compleasm.qsh' script:

```
cd ..
mkdir 2_compleasm
cd 2_compleasm
ln -s ../1_flye/assembly.fasta
conda activate compleasm
nano run_compleasm.qsh
```

The file 'run_compleasm.qsh' is:

```
#!/bin/bash
#SBATCH -J compleasm
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=mhe8@vols.utk.edu

eval "$(conda shell.bash hook)"
conda activate compleasm
compleasm \
                run \
                -a assembly.fasta \
                -o flye_assembly.compleasm \
                -t 10 \
                --autolineage
```
the output is:

```
cat assembly.compleasm/summary.txt
```
We can see the summary as below,  it gives the BUSCO analysis for two different lineages: Eukaryota and Eudicots. Based on the results we know that 15.29%/11.91% of the complete single-copy BUSCOs, which is quite low, suggest that the assembly could benefit from further polishing or refinement.

```
## lineage: eukaryota_odb10
S:15.29%, 39
D:0.00%, 0
F:1.18%, 3
I:0.00%, 0
M:83.53%, 213
N:255
## lineage: eudicots_odb10
S:11.91%, 277
D:0.43%, 10
F:0.43%, 10
I:0.00%, 0
M:87.23%, 2029
N:2326
```