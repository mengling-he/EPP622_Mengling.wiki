### NCBI website
get the accession list RR_Acc_List_16S.txt and metadata file SraRunTable_16S.csv, and save it them on sphinx "/pickett_sphinx/teaching/EPP622_2024/final/mhe8/raw_data"

### Download sequence data on sphinx

```
cd /pickett_sphinx/teaching/EPP622_2024/final/mhe8/
spack load sratoolkit
prefetch --output-directory /pickett_sphinx/teaching/EPP622_2024/final/mhe8/raw_data/SRRfiles --option-file SRR_Acc_List_16S.txt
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



### 1. contig

#### generate combo.file for mothur

```
mkdir 01_combofile
cd 01_combofile/
ln -s /pickett_sphinx/teaching/EPP622_2024/final/mhe8/raw_data/fastqfiles/*.fastq .
nano run_combo.sh
bash run_combo.sh 
```

where run_combo.sh  is 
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
#### make contig using mothur
```
cd ..
mkdir 02_contig
cd 02_contig
ln -s ../01_combofile/combo.file 
```

```
spack load mothur
mothur
```

in mothur:
```
mothur > make.contigs(file=combo.file)
```

```
Total of all groups is 16375645

It took 927 secs to process 16375645 sequences.

Output File Names: 
combo.trim.contigs.fasta
combo.scrap.contigs.fasta
combo.contigs.report
combo.contigs.groups
```



```
mothur > summary.seqs(fasta=combo.trim.contigs.fasta)

Using 64 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	35	35	0	2	1
2.5%-tile:	1	291	291	0	3	409392
25%-tile:	1	292	292	0	4	4093912
Median: 	1	292	292	0	5	8187823
75%-tile:	1	292	292	0	5	12281734
97.5%-tile:	1	293	293	11	8	15966254
Maximum:	1	500	500	94	249	16375645
Mean:	1	292	292	0	4
# of Seqs:	16375645

It took 74 secs to summarize 16375645 sequences.

Output File Names:
combo.trim.contigs.summary

```
removing lowquality sequences (16S: Q > 20, bp � 50; ITS Q > 20, bp < 200), sequences with ambigious bases (� 1), and primers/adpaters.
How about Q and primers/adpaters?
```
mothur > screen.seqs(fasta=combo.trim.contigs.fasta, group=combo.contigs.groups, maxambig=0, minlength=50)
```


```
Output File Names:
combo.trim.contigs.good.fasta
combo.trim.contigs.bad.accnos
combo.contigs.good.groups


It took 80 secs to screen 16375645 sequences.


```


### 3. Trim sequences

```
mkdir ../03_trim
cd ../03_trim
ln -s ../02_contig/combo.trim.contigs.good.fasta
mothur

#mothur > trim.seqs(fasta= combo.trim.contigs.good.fasta, qfile=combo.trim.contigs.qual, maxambig=0, minlength=50, maxlength=500)
```

### 4. Remove Chimeras
```
mkdir ../04_trim
cd ../04_trim
ln -s ../03_trim/******
mothur
mothur > chimera.vsearch(fasta=******, method=consensus)"

```














This is a not ready code:
```
# 1. Combine paired-end reads into contigs
mothur "#make.contigs(ffastq=forward_reads.fastq, rfastq=reverse_reads.fastq)"

# 2. Trim sequences
mothur "#trim.seqs(fasta=yourfile.contigs.fasta, qfile=yourfile.qual, maxambig=0, minlength=50, maxlength=500)"

# 3. Remove chimeras
mothur "#chimera.vsearch(fasta=yourfile.trimmed.fasta, method=consensus, vsearch=/path/to/vsearch)"

# 4. Align sequences to the SILVA database
mothur "#align.seqs(fasta=yourfile.trimmed.fasta, reference=silva.v132.fasta)"

# 5. Cluster sequences into OTUs (97% similarity)
mothur "#cluster(fasta=yourfile.trimmed.align.fasta, count=yourfile.count, cutoff=0.03)"

# 6. Create OTU count table
mothur "#make.shared(list=yourfile.list, count=yourfile.count)"

# 7. Assign taxonomy using SILVA
mothur "#classify.seqs(fasta=yourfile.trimmed.fasta, template=silva.v132.fasta, taxonomy=silva.tax)"

# 8. Summarize taxonomy
mothur "#summary.tax(taxonomy=yourfile.taxonomy)"

```
