### NCBI website
get the accession list and metadata file and save it on sphinx

### Download data on sphinx

'''
cd /pickett_sphinx/teaching/EPP622_2024/final/mhe8/
spack load sratoolkit
prefetch --output-directory /pickett_sphinx/teaching/EPP622_2024/final/mhe8/raw_data --option-file SRR_Acc_List_16S.txt
'''

### use fasterq-dump to change .sra file to FASTQ files
'''
cd raw_data
mkdir fastqfiles
find . -name "*.sra" -exec fasterq-dump --split-3 --outdir ./fastqfiles/ {} \;
'''


'''
[mhe8@sphinx raw_data]$ echo ./fastqfiles/*_1.fastq | wc -w
129
[mhe8@sphinx raw_data]$ echo ./fastqfiles/*_2.fastq | wc -w
129
[mhe8@sphinx raw_data]$ echo ./fastqfiles/sra.fastq | wc -w
1
[mhe8@sphinx raw_data]$ echo ./fastqfiles/*sra.fastq
./fastqfiles/SRR19046362.sra.fastq
'''




'''
mv ./fastqfiles/SRR19046362.sra.fastq .
ls ./fastqfiles/*fastq > fastqfilelist.txt
'''




'''
spack load mothur
'''
