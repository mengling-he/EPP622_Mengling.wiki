Firstly, I log in Sphinx and navigate to the analysis folder and create my directory in the ‘analysis’ directory for this test

```
cd /pickett_sphinx/teaching/EPP622_2024/test2/analysis/
mkdir mhe8
cd mhe8
```

## Fastqc
create a new folder named "1_fastqc" and change into the new folder:
```
mkdir 1_fastqc
cd 1_fastqc
```
 create a soft link (symbolic link) to the raw data
```
ln -s ../../../raw_data/*.fastq .
```

load fastqc and run the program:
```
spack load fastqc
fastqc *.fastq
```


On my own laptop, use scp to copy html files to own devices.

```
scp mhe8@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mhe8/1_fastqc/\*html .

```

## Trimming 
Back on to sphinx server and navigate to my own directory and create a new folder named "2_skewer" and change into the new folder:
```
cd ..
mkdir 2_skewer
cd 2_skewer
```

Soft link the raw data files here, too
```
ln -s ../../../raw_data/*.fastq .
```

edit a trim.sh file:
```
nano trim.sh
```

the trim.sh file is:
```
for f in *fastq
do
	BASE=$( basename $f | sed 's/.fastq//g')
	echo $BASE

	/sphinx_local/software/skewer/skewer \
	-t 2 -l 95 -Q 30 \
	-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
	$f -o $BASE 
done

```

The, run the sh file:
```
bash trim.sh 
```

run fastqc on the trimmed files:
```
fastqc *-trimmed.fastq
```
On my local computer, scp the html files from sphinx on local lattop:
```
scp mhe8@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/test2/analysis/mhe8/2_skewer/\*.html . 

```







## Read mapping 
1. Change into your personal directory and make a new directory titled '3_bwa'
```
cd ..
mkdir 3_bwa
cd 3_bwa
```
2. Create a index folder in our working directories, and symbolically link the S. invicta genome and index files to  the index folder:
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index/
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

3. Back to our working directory and symbolically link the trimmed fastq files in the folder:
```
cd ../
ln -s ../2_skewer/*-trimmed.fastq .
```

4. Start mapping using  bwa and samtools by creating a .sh file and run the .sh file
```
nano mapping.sh
```
the mapping.sh file is:
```
spack load bwa
spack load samtools@1.15.1

for file in *.fastq
do
    basename=$(echo "$file" | sed 's/.fastq//')
    echo $file
    echo $basename

    bwa mem -t 6 \
    solenopsis_genome_index//solenopsis_invicta_genome.fa.gz \
    ${basename}.fastq \
    | samtools sort \
    -@ 3 -m 4G \
    -o ${basename}_sorted.bam
done
```
Run mapping.sh:
```
bash mapping.sh
```

5. Extract stats from sorted.bam files using samtools flagstat and output to a separate file.
```
spack load samtools@1.15.1
for file in *_sorted.bam; do
    samtools flagstat "$file" > "${file}.stats"
done
```

then view the stats file using ```cat```



## Calling variants

1.  Before Calling Variants, add read groups by write a shell script:
```
nano addRGs.sh 
```
and the shell script is:
```
spack load openjdk@11.0.8_10
spack load samtools@1.15.1

for BAM in *_sorted.bam; do
        SAMPLENAME=$(basename "$BAM" | sed 's/trimmed_sorted.bam $//')
        /pickett_shared/software/gatk-4.2.6.1/gatk AddOrReplaceReadGroups \
                        --INPUT $BAM \
                        --OUTPUT ${SAMPLENAME}_sorted.RG.bam \
                        --RGSM $SAMPLENAME \
                        --RGLB $SAMPLENAME \
                        --RGPL ILLUMINA \
                        --RGPU $SAMPLENAME

        samtools index ${SAMPLENAME}_sorted.RG.bam
done



```
Then, run the script:
```
bash addRGs.sh 
```


2. Navigate to my directory and make a new folder '4_gatk'. And create symlinks to the files we're going to use:

```
cd ..
mkdir 4_gatk
cd 4_gatk
# link the sorted RG BAM and its index
ln -s $(readlink -e ../3_bwa/*_sorted.RG.*) ./

# link some relevant reference genome files
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz . # The compressed reference file
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.gzi . # The bgzip index for the reference (you only need this file if the reference is bgzipped)
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz.fai . # The genome index from samtools faidx
ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.dict . # The sequence dictionary from CreateSequenceDictionary
```



