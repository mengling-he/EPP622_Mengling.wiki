## Download raw sequence files
### NCBI website
get the accession list RR_Acc_List_16S.txt and metadata file SraRunTable_16S.csv, and save it them on sphinx "/pickett_sphinx/teaching/EPP622_2024/final/mhe8/raw_data"

### Download sequence data on sphinx

```
cd /pickett_sphinx/teaching/EPP622_2024/final/mhe8/
spack load sratoolkit
prefetch --output-directory /pickett_sphinx/teaching/EPP622_2024/final/mhe8/raw_data/SRRfiles --option-file SRR_Acc_List_16S.txt
```

Another code (& here is used for parallel):
```
awk '{print "prefetch "$1" &"}' SRR_Acc_List_16S.txt > run_prefetch.sh
sh run_prefetch.sh
```

### use fasterq-dump to change .sra file to FASTQ files
```
cd raw_data
mkdir fastqfiles
find ./SRRfiles -name "*.sra" -exec fasterq-dump --split-3 --outdir ./fastqfiles/ {} \;
```

delete the unpaired reads
```
[mhe8@sphinx raw_data]$ echo ./fastqfiles/*_1.fastq | wc -w
129
[mhe8@sphinx raw_data]$ echo ./fastqfiles/*_2.fastq | wc -w
129
[mhe8@sphinx raw_data]$ echo ./fastqfiles/sra.fastq | wc -w
1
[mhe8@sphinx raw_data]$ echo ./fastqfiles/*sra.fastq
./fastqfiles/SRR19046362.sra.fastq
```




```
mv ./fastqfiles/SRR19046362.sra.fastq .
cd ../analysis

```


transfer fastq file to Isaac.



## Folder organization and raw data
Login Isaac,

```
cd /lustre/isaac/scratch/mhe8/mothur_finaltest
mkdir analysis  
mkdir rawdata
```



create folders for analysis:
```
cd analysis
mkdir 01_contig  
mkdir 02_improvesequence  
mkdir 03_alignmemnt  
mkdir 04_precluster  
mkdir 05_classify  
mkdir 06_cluster
```



for reference file:

```
cd ..
mkdir rawdata/reference
cd rawdata/reference
#download reference
wget https://mothur.s3.us-east-2.amazonaws.com/wiki/silva.nr_v132.tgz

tar -xvzf silva.nr_v132.tgz
```
Download all fastq data from Sphinx into folder ```rawdata/fastqfiles```.






## Reducing sequencing and PCR errors

### 1. Generate the combo.file for mothur
```
cd 01_contig
ln -s ../../rawdata/fastqfiles/*.fastq .
nano run_combo.sh
bash run_combo.sh 
```
where run_combo.sh is
```
ls *_1.fastq | while read forward; do 
    reverse="${forward/_1.fastq/_2.fastq}" 
    if [ -f "$reverse" ]; then 
        sample=$(basename "$forward" _1.fastq)
        echo -e "${sample}\t$(pwd)/${forward}\t$(pwd)/${reverse}" >> combo.file
    else 
	echo "Warning: Reverse file missing for $forward" >&2
    fi 
done
```

### 2. Contig
```
nano mothur.contig 
```


```
make.contigs(file=combo.file)
quit()
```

```
sbatch run_contig.qsh 

```
where run_contig.qsh:
```
#!/bin/bash
#SBATCH -J contig
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.contig

```
The result is :
```
It took 463 secs to process 16375645 sequences.

Output File Names: 
combo.trim.contigs.fasta
combo.scrap.contigs.fasta
combo.contigs_report
combo.contigs.count_table
```


### 3.  Summary
```
sbatch run_1.2summary.qsh
```
where run_1.2summary.qsh:
```
#!/bin/bash
#SBATCH -J summaryseq
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.summaryseq
```


and mothur.summaryseq:
```
summary.seqs(fasta=combo.trim.contigs.fasta, count=combo.contigs.count_table)
quit()
```

The output is:

```
Using 56 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	35	35	0	2	1
2.5%-tile:	1	291	291	0	3	409392
25%-tile:	1	292	292	0	4	4093912
Median: 	1	292	292	0	5	8187823
75%-tile:	1	292	292	0	5	12281734
97.5%-tile:	1	293	293	11	8	15966254
Maximum:	1	500	500	94	249	16375645
Mean:	1	292	292	0	4
# of unique seqs:	16375645
total # of seqs:	16375645

It took 347 secs to summarize 16375645 sequences.

Output File Names:
combo.trim.contigs.summary
```









## Improving sequences
```
cd ../02_improvesequence
ln -s ../01_contig/combo.trim.contigs.fasta
ln -s ../01_contig/combo.contigs.count_table
```

### 1. screen
```
sbatch run_2.1screen.qsh
```

where run_2.1screen.qsh:
```
#!/bin/bash
#SBATCH -J screen
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.screen
```
and mothur.screen:
```
screen.seqs(fasta=combo.trim.contigs.fasta, count=combo.contigs.count_table, maxambig=0, minlength=50)
get.current()
summary.seqs(count=current)
quit()
```


the result 
```

It took 27 secs to screen 16375645 sequences, removed 2100960.

/******************************************/
Running command: remove.seqs(accnos=combo.trim.contigs.bad.accnos.temp, count=combo.contigs.count_table)
Removed 2100960 sequences from combo.contigs.count_table.

Output File Names:
combo.contigs.pick.count_table

/******************************************/

Output File Names:
combo.trim.contigs.good.fasta
combo.trim.contigs.bad.accnos
combo.contigs.good.count_table


It took 141 secs to screen 16375645 sequences.




Using 56 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	50	50	0	2	1
2.5%-tile:	1	291	291	0	3	356868
25%-tile:	1	292	292	0	4	3568672
Median: 	1	292	292	0	5	7137343
75%-tile:	1	292	292	0	5	10706014
97.5%-tile:	1	293	293	0	8	13917818
Maximum:	1	500	500	0	249	14274685
Mean:	1	292	292	0	4
# of unique seqs:	14274685
total # of seqs:	14274685

It took 301 secs to summarize 14274685 sequences.

Output File Names:
combo.trim.contigs.good.summary

```


### 2. Unique sequence
```
sbatch run_2.2unique.qsh
```

where run_2.2unique.qsh:
```
#!/bin/bash
#SBATCH -J unique_mothur
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.unique
```
and mothur.unique:
```
unique.seqs(fasta=combo.trim.contigs.good.fasta, count=combo.contigs.good.count_table)
summary.seqs(count=combo.trim.contigs.good.count_table)
quit()
```




the output:
```
Output File Names: 
combo.trim.contigs.good.unique.fasta
combo.trim.contigs.good.count_table


Using 56 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	50	50	0	2	1
2.5%-tile:	1	291	291	0	3	356868
25%-tile:	1	292	292	0	4	3568672
Median: 	1	292	292	0	5	7137343
75%-tile:	1	292	292	0	5	10706014
97.5%-tile:	1	293	293	0	8	13917818
Maximum:	1	500	500	0	249	14274685
Mean:	1	292	292	0	4
# of unique seqs:	4363669
total # of seqs:	14274685

It took 92 secs to summarize 14274685 sequences.

Output File Names:
combo.trim.contigs.good.unique.summary

```




## Alignment


### 1. for the reference

```
cd ../03_alignmemnt/
ln -s ../../rawdata/reference/silva.nr_v132.align
ln -s ../../rawdata/reference/silva.nr_v132.tax
sbatch run_3.1pcrreference.qsh 
```

where nano mothur.pcr.reference:
```
#!/bin/bash
#SBATCH -J pcr_reference
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.pcr.reference
```

where mothur.pcr.reference:
```
pcr.seqs(fasta=silva.nr_v132.align, start=11895, end=25318, keepdots=F)
quit()
```




### 2. alignment

```
ln -s ../02_improvesequence/combo.trim.contigs.good.unique.fasta
ln -s ../02_improvesequence/combo.trim.contigs.good.count_table
sbatch run_3.2alignmnet.qsh 
```

where run_3.2alignmnet.qsh:
```
#!/bin/bash
#SBATCH -J alignment
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur_alignment
```

where mothur_alignment:
```
rename.file(input=silva.nr_v132.pcr.align, new=silva.fasta)

summary.seqs(fasta=silva.fasta)

align.seqs(fasta=combo.trim.contigs.good.unique.fasta, reference=silva.fasta)

summary.seqs(fasta=combo.trim.contigs.good.unique.align, count=combo.trim.contigs.good.count_table)

quit()
```



the result 
```

mothur > summary.seqs(fasta=silva.fasta)

Using 56 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	9876	218	0	3	1
2.5%-tile:	1	13424	291	0	4	5328
25%-tile:	1	13424	292	0	4	53280
Median: 	1	13424	292	0	5	106560
75%-tile:	1	13424	292	0	5	159840
97.5%-tile:	1	13424	458	1	6	207792
Maximum:	4225	13424	1520	5	16	213119
Mean:	1	13423	307	0	4
# of Seqs:	213119

It took 2 secs to summarize 213119 sequences.

Output File Names:
silva.summary



It took 1018 secs to align 4363669 sequences.

[WARNING]: 170132 of your sequences generated alignments that eliminated too many bases, a list is provided in combo.trim.contigs.good.unique.flip.accnos.
[NOTE]: 120009 of your sequences were reversed to produce a better alignment.

It took 1019 seconds to align 4363669 sequences.

Output File Names: 
combo.trim.contigs.good.unique.align
combo.trim.contigs.good.unique.align_report
combo.trim.contigs.good.unique.flip.accnos


mothur > summary.seqs(fasta=combo.trim.contigs.good.unique.align, count=combo.trim.contigs.good.count_table)

Using 56 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	0	0	0	0	1	1
2.5%-tile:	1	13424	289	0	3	356868
25%-tile:	1	13424	292	0	4	3568672
Median: 	1	13424	292	0	5	7137343
75%-tile:	1	13424	292	0	5	10706014
97.5%-tile:	1	13424	293	0	8	13917818
Maximum:	13424	13424	496	0	49	14274685
Mean:	105	13318	287	0	4
# of unique seqs:	4363669
total # of seqs:	14274685

It took 131 secs to summarize 14274685 sequences.

Output File Names:
combo.trim.contigs.good.unique.summary


```





### 3. post alignment screen

```
sbatch run_alinmentfilter.qsh
```

where run_alinmentfilter.qsh:

```
#!/bin/bash
#SBATCH -J filtersceeen
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.alignment.filter
```

and mothur.alignment.filter:
```
screen.seqs(fasta=combo.trim.contigs.good.unique.align, count=combo.trim.contigs.good.count_table, start=1, end= 13424)

summary.seqs(fasta=current, count=current)

filter.seqs(fasta=combo.trim.contigs.good.unique.good.align, vertical=T, trump=.)

unique.seqs(fasta=good.trim.contigs.good.unique.good.filter.fasta, count=combo.trim.contigs.good.good.count_table)

quit()
```



The result:
```
It took 94 secs to screen 4363669 sequences, removed 281499.

/******************************************/
Running command: remove.seqs(accnos=combo.trim.contigs.good.unique.bad.accnos.temp, count=combo.trim.contigs.good.count_table)
Removed 422343 sequences from combo.trim.contigs.good.count_table.

Output File Names:
combo.trim.contigs.good.pick.count_table

/******************************************/

Output File Names:
combo.trim.contigs.good.unique.good.align
combo.trim.contigs.good.unique.bad.accnos
combo.trim.contigs.good.good.count_table


It took 158 secs to screen 4363669 sequences.

mothur > summary.seqs(fasta=current, count=current)
Using combo.trim.contigs.good.good.count_table as input file for the count parameter.
Using combo.trim.contigs.good.unique.good.align as input file for the fasta parameter.

Using 56 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	13424	240	0	3	1
2.5%-tile:	1	13424	291	0	3	346309
25%-tile:	1	13424	292	0	4	3463086
Median: 	1	13424	292	0	5	6926172
75%-tile:	1	13424	292	0	5	10389257
97.5%-tile:	1	13424	293	0	8	13506034
Maximum:	1	13424	494	0	49	13852342
Mean:	1	13424	292	0	4
# of unique seqs:	4082170
total # of seqs:	13852342

It took 123 secs to summarize 13852342 sequences.

Output File Names:
combo.trim.contigs.good.unique.good.summary



It took 28 secs to filter 4082170 sequences.



Length of filtered alignment: 1567
Number of columns removed: 11857
Length of the original alignment: 13424
Number of sequences used to construct filter: 4082170

Output File Names: 
combo.filter
combo.trim.contigs.good.unique.good.filter.fasta




Output File Names: 
combo.trim.contigs.good.unique.good.filter.unique.fasta
combo.trim.contigs.good.unique.good.filter.count_table

```



## Pre-cluster

### 1. pre cluster

```
cd ../04_precluster/
ln -s ../03_alignmemnt/combo.trim.contigs.good.unique.good.filter.unique.fasta
ln -s ../03_alignmemnt/combo.trim.contigs.good.unique.good.filter.count_table
sbatch run_4.1precluster.qsh 

```

where sbatch run_4.1precluster.qsh 
```
#!/bin/bash
#SBATCH -J precluster
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.precluster
```


where mothur.precluster:
```
pre.cluster(fasta=combo.trim.contigs.good.unique.good.filter.unique.fasta, count=combo.trim.contigs.good.unique.good.filter.count_table, diffs=2)

quit()
```

### 2. remove chimera

```
sbatch run_4.2chimera.qsh
```
where run_4.2chimera.qsh:
```
#!/bin/bash
#SBATCH -J chimera
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.chimera 
```

where mothur.chimera:
```
chimera.vsearch(fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.fasta, count=combo.trim.contigs.good.unique.good.filter.unique.precluster.count_table, dereplicate=t)

summary.seqs(fasta=current, count=current)

quit()
```







result:
```
Using combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.count_table as input file for the count parameter.
Using combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.fasta as input file for the fasta parameter.

Using 128 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	1567	240	0	3	1
2.5%-tile:	1	1567	291	0	4	259223
25%-tile:	1	1567	292	0	4	2592228
Median: 	1	1567	292	0	5	5184455
75%-tile:	1	1567	292	0	5	7776682
97.5%-tile:	1	1567	293	0	8	10109687
Maximum:	1	1567	494	0	49	10368909
Mean:	1	1567	292	0	4
# of unique seqs:	2524141
total # of seqs:	10368909

It took 134 secs to summarize 10368909 sequences.

Output File Names:
combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.summary
```



## Classify


### 1. classify
```
cd ../05_classify/
ln -s ../04_precluster/combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.count_table
ln -s ../04_precluster/combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.fasta
ln -s ../03_alignmemnt/silva.fasta
ln -s ../03_alignmemnt/silva.nr_v132.tax
sbatch run_5.1classify.qsh
```
where run_5.1classify.qsh is :
```
#!/bin/bash
#SBATCH -J classify
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.classify 
```


where mothur.classify:
```
classify.seqs(fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.fasta, count=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.count_table, reference=silva.fasta, taxonomy=silva.nr_v132.tax)
quit()
```


### 2. remove lineage
```
sbatch run_5.2remobelineage.qsh
```
where run_5.2remobelineage.qsh:
```
#!/bin/bash
#SBATCH -J removelineage
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.removelin
```


where mothur.removelin:
```
remove.lineage(fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.fasta, count=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.count_table, taxonomy=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.nr_v132.wang.taxonomy, taxon=Chloroplast-Mitochondria-unknown-Archaea-Eukaryota)
quit()
```




## Cluster
Link the needed files:
```
cd ../06_cluster
ln -s ../05_classify/combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pick.count_table
ln -s ../05_classify/combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pick.fasta
ln -s ../05_classify/combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.nr_v132.wang.pick.taxonomy
```

### 1. rename the files:
```
module load mothur
mothur 
mothur > rename.file(input=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pick.count_table, new=final.count_table)
mothur > rename.file(input=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pick.fasta, new=final.fasta)
mothur > rename.file(input=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.nr_v132.wang.pick.taxonomy, new=final.taxonomy)
quit()
``` 

### 2.Clustering
clustering sequences into OTUs (please kindly noted that the code haven't successfully run on Isaac because it's runout, but the code is working since I test it on 2 samples which can be accessed in ```/lustre/isaac/scratch/mhe8/mothur_test```.I will use the abundance matrix downloaded directly from the paper's GitHub since two samples are too small to modeling  ):
```
sbatch run_6.1cluster.qsh
```

where run_6.1cluster.qsh is:

```#!/bin/bash
#SBATCH -J cluster)TU
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 01:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.clusterOTU
```
where mothur.clusterOTU is :
```
dist.seqs(fasta=final.fasta, cutoff=0.03)
cluster(column=final.dist, count=final.count_table)
quit()
```

### 3. save the file 

Next we want to know how many sequences are in each OTU from each group and we can do this using the [make.shared]command. Here we tell Mothur that we’re really only interested in the 0.03 cutoff level:
```
sbatch run_6.2shared.qsh
```
where run_6.2shared.qsh is:
```
#!/bin/bash
#SBATCH -J shared&OTU
#SBATCH --nodes=1
#SBATCH --cpus-per-task=48
#SBATCH -A ISAAC-UTK0318
#SBATCH -p short
#SBATCH -q short
#SBATCH -t 03:00:00
#SBATCH --mail-type=END
#SBATCH --mail-user=mhe8@vols.utk.edu

module load mothur
mothur mothur.shared
```
where mothur.shared is :
```
make.shared(list=final.opti_mcc.list, count=final.count_table, label=0.03)
classify.otu(list=final.opti_mcc.list, count=final.count_table, taxonomy=final.taxonomy, label=0.03)
quit()
```

Now we can read the .shard file and .cons.taxonomy file in R to do data manipulation.