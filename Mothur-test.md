

### Reducing sequencing and PCR errors

```
(base) [mhe8@login2 02_contig]$ module load mothur
(base) [mhe8@login2 02_contig]$ mothur
mothur > make.contigs(file=combo.file)




Group count: 
SRR19046248.sra	154912
SRR19046249.sra	171671

Total of all groups is 326583

It took 66 secs to process 326583 sequences.

Output File Names: 
combo.trim.contigs.fasta
combo.scrap.contigs.fasta
combo.contigs_report
combo.contigs.count_table
```

```
mothur > summary.seqs(fasta=combo.trim.contigs.fasta, count=combo.contigs.count_table)

Using 48 processors.

		Start	End	NBases	Ambigs	Polymer	NumSeqs
Minimum:	1	35	35	0	3	1
2.5%-tile:	1	289	289	0	4	8165
25%-tile:	1	292	292	0	4	81646
Median: 	1	292	292	0	5	163292
75%-tile:	1	292	292	0	5	244938
97.5%-tile:	1	295	295	11	8	318419
Maximum:	1	499	499	94	245	326583
Mean:	1	293	293	0	4
# of unique seqs:	326583
total # of seqs:	326583

It took 8 secs to summarize 326583 sequences.

Output File Names:
combo.trim.contigs.summary


mothur > get.current()

Current RAM usage: 1.72112 Gigabytes. Total Ram: 187.014 Gigabytes.

Current files saved by mothur:
fasta=combo.trim.contigs.fasta
count=combo.contigs.count_table
processors=48
summary=combo.trim.contigs.summary

Current working directory: /lustre/isaac/scratch/mhe8/mothur_test/analysis/02_contig/

Output File Names: 
current_files.summary

```



```
mothur > screen.seqs(fasta=combo.trim.contigs.fasta, count=combo.contigs.count_table, maxambig=0, minlength=50)

It took 1 secs to screen 326583 sequences, removed 41077.

/******************************************/
Running command: remove.seqs(accnos=combo.trim.contigs.bad.accnos.temp, count=combo.contigs.count_table)
Removed 41077 sequences from combo.contigs.count_table.

Output File Names:
combo.contigs.pick.count_table

/******************************************/

Output File Names:
combo.trim.contigs.good.fasta
combo.trim.contigs.bad.accnos
combo.contigs.good.count_table


It took 4 secs to screen 326583 sequences.

```


### Processing improved sequences

```
unique.seqs(fasta=combo.trim.contigs.good.fasta, count=combo.contigs.good.count_table)


Output File Names: 
combo.trim.contigs.good.unique.fasta
combo.trim.contigs.good.count_table
```


#### align our sequences to the reference alignment

```
#download reference
wget https://mothur.s3.us-east-2.amazonaws.com/wiki/silva.nr_v132.tgz

tar -xvzf silva.nr_v132.tgz

# trim reference (not sure about this)
mothur > pcr.seqs(fasta=silva.nr_v132.align, start=11895, end=25318, keepdots=F)
mothur > rename.file(input= silva.nr_v132.pcr.align, new=silva.v132.fasta)

```



### alignment

```
mothur > align.seqs(fasta=combo.trim.contigs.good.unique.fasta, reference=silva.v132.fasta)
mothur > summary.seqs(fasta=combo.trim.contigs.good.unique.align, count=combo.trim.contigs.good.count_table)

mothur > screen.seqs(fasta=combo.trim.contigs.good.unique.align, count=combo.trim.contigs.good.count_table, start=1, end=13424)
mothur > summary.seqs(fasta=current, count=current)


# remove the sparse : dot and dashes
mothur > filter.seqs(fasta=combo.trim.contigs.good.unique.good.align, vertical=T, trump=.)

mothur > unique.seqs(fasta=combo.trim.contigs.good.unique.good.filter.fasta, count=combo.trim.contigs.good.good.count_table)
```

### preclustering
```
mothur > pre.cluster(fasta=combo.trim.contigs.good.unique.good.filter.unique.fasta, count=combo.trim.contigs.good.unique.good.filter.count_table, diffs=2) 


mothur > chimera.vsearch(fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.fasta, count=combo.trim.contigs.good.unique.good.filter.unique.precluster.count_table, dereplicate=f)
```



### classify and remove lineage
```
mothur > classify.seqs(fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.fasta, count=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.count_table, reference=silva.v132.fasta, taxonomy=silva.nr_v132.tax)


mothur > remove.lineage(fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.fasta, count=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.count_table, taxonomy=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pds.wang.taxonomy, taxon=Chloroplast-Mitochondria-unknown-Archaea-Eukaryota)

mothur > summary.tax(taxonomy=current, count=current)
```


###Assessing error rates (do this when there is a mock community)

```
mothur > get.groups(count=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pick.count_table, fasta=combo.trim.contigs.good.unique.good.filter.unique.precluster.denovo.vsearch.pick.fasta, groups=Mock)

```


### remove groups (pass)






### generate OTU

```
mothur > rename.file(fasta=current, count=current, taxonomy=current, prefix=final)
mothur > dist.seqs(fasta=final.fasta, cutoff=0.03)
mothur > cluster(column=final.dist, count=final.count_table)

mothur > make.shared(list=final.opti_mcc.list, count=final.count_table, label=0.03)
mothur > classify.otu(list=final.opti_mcc.list, count=final.count_table, taxonomy=final.taxonomy, label=0.03)
```

