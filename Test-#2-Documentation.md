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
for file in *_sorted.bam
    do
    samtools flagstat $file > $file.stats
done
```

then view the stats file using ```cat``` or ```less```.



## Calling variants

1.  Adding read groups

Before Calling Variants, add read groups by write a shell script:
```
nano addRGs.sh 
```
and the shell script is:
```
spack load openjdk@11.0.8_10
spack load samtools@1.15.1

for BAM in *_sorted.bam; do
        SAMPLENAME=$(basename "$BAM" | sed 's/_sorted.bam $//')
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
3. Call variant using ```HaplotypeCaller``` using all the RG.bam files by nano and bash the script "vcf_call.sh "

```
nano vcf_call.sh 
```
the 'vcf_call.sh ' is :
```
for BAM in *_sorted.RG.bam; do
        SAMPLENAME=$(basename "$BAM" | sed 's/-trimmed_sorted.RG.bam$//')
        echo $SAMPLENAME
        /pickett_shared/software/gatk-4.2.6.1/gatk \
                        --java-options "-Xmx4G" \
                        HaplotypeCaller \
                        -R solenopsis_invicta_genome.fa.gz \
                        -I $BAM\
                        -O ${SAMPLENAME}_NC_052664.1.vcf \
                        -bamout ${SAMPLENAME}_sorted_NC_052664.1.RG.realigned.bam  \
                        -L NC_052664.1  
done

```
Then run it using bash:
```
bash vcf_call.sh 
```

4. Check the files by 

```
for file in *.1.vcf
 do 
 bcftools stats $file > $file.stats
 done
```

5.  Using IGV to visulize

Firstly, on my local laptop, use ```scp``` to transfer the files
```
scp mhe8@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa .
scp mhe8@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.fai .
scp mhe8@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/test2/analysis/mhe8/4_gatk_2/SRR6922141_1_sorted_NC_052664.1.RG.\* .
scp mhe8@sphinx.ag.utk.edu://pickett_sphinx/teaching/EPP622_2024/test2/analysis/mhe8/4_gatk_2/SRR6922141_1-trimmed_sorted.RG.\* .
```
navigate to the [Online IGV app](https://igv.org/app/). Click Genome and choose the .fa file,and .fa.fai file on local;
Next, click Track and select .RG.bam and RG.bam.bai file. And then see the tracks on the website.








## Combine GVCFs file.
1. Generate  GVCFs file with HaplotypeCaller for all the RG.bam files using shell script:
```
nano gvcf_call.sh
```
The shell script is:
```

for BAM in *_sorted.RG.bam; do
        SAMPLENAME=$(basename "$BAM" | sed 's/-trimmed_sorted.RG.bam$//')
        /pickett_shared/software/gatk-4.2.6.1/gatk \
                --java-options "-Xmx4G" \
                HaplotypeCaller \
                -R solenopsis_invicta_genome.fa.gz \
                -I $BAM \
                -O ${SAMPLENAME}_NC_052664.1.g.vcf \
                -bamout ${SAMPLENAME}_sorted_NC_052664.1.RG.realigned.bam \
                -L NC_052664.1\
                -ERC GVCF
done
```
Then run the shell script:
```
bash gvcf_call.sh
```
Then gvcf files for all the samples are generated.

2. CombineGVCFs

Create a new directory in the working directory and enter into that directory,  link the reference and GVCF files from the last step.
```
cd ..
mkdir 5_gatk_combine
cd 5_gatk_combine

# symlink our reference genome and required other supporting files
ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) .

# create symlinks to the GVCFs
ln -s $(readlink -e ../4_gatk/*.g.vcf) .
```

Creating a file that lists all of the GVCF files, then giving that file to ```CombineGVCFs```.
```
# create the sample list
ls *.g.vcf > sample.list

# run CombineGVCFs
/pickett_shared/software/gatk-4.2.6.1/gatk \
	CombineGVCFs \
	-R solenopsis_invicta_genome.fa.gz \
	--variant sample.list \
	-O solenopsis_combined.g.vcf
```

3. Calculate the genotypes from the combined GVCF file using GATK ```GenotypeGVCFs```
```
/pickett_shared/software/gatk-4.2.6.1/gatk \
	GenotypeGVCFs \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf \
	-O solenopsis_combined.vcf
```

After we got the results,use bcftools to see how many SNPs we got. Use bcftools stats to create a summary of the VCF, then view it .

```
spack load bcftools

bcftools stats solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt

less solenopsis_combined.vcf.stats.txt
```

4. Filtering

After we get the combined vcf file, we use need to filter our data with the recommended SNP parameters. 

First we create a new directory in the working directory and enter into that directory,  link the reference and combined VCF files from the last step.

```
cd ..
mkdir 6_filter
cd 6_filter

ln -s $(readlink -e ../5_gatk_combine/solenopsis_invicta_genome*) .
ln -s $(readlink -e ../5_gatk_combine/solenopsis_combined.vcf*) .
```
Then, we run VariantFiltration on the combined vcf file.

```
/pickett_shared/software/gatk-4.2.6.1/gatk \
        VariantFiltration \
        -R solenopsis_invicta_genome.fa.gz  \
        -V solenopsis_combined.vcf \
        -O solenopsis_combined.GATKfilters.vcf \
        --filter-name "QD_filter" --filter-expression "QD < 2.0" \
        --filter-name "FS_filter" --filter-expression "FS > 60.0" \
        --filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
        --filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
        --filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
        --filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```

After we got the solenopsis_combined.GATKfilters.vcf file, we can use bcftools to  see how many SNPs and indels pass the filtering criteria . Use bcftools stats to create a summary of the VCF, then view it .
```
spack load bcftools
bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf > solenopsis_combined.GATKfilters.vcf.stats.txt
less solenopsis_combined.GATKfilters.vcf.stats.txt
```
which will give us the output

```
# SN    [2]id   [3]key  [4]value
SN      0       number of samples:      4
SN      0       number of records:      3635
SN      0       number of no-ALTs:      0
SN      0       number of SNPs: 3173
SN      0       number of MNPs: 0
SN      0       number of indels:       468
SN      0       number of others:       0
SN      0       number of multiallelic sites:   60
SN      0       number of multiallelic SNP sites:       2

```

