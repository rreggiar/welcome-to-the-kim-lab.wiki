
### /public/groups/kimlab
```
$ find . -type d -name "*scrip*" -print | grep -v anaconda3
./aale.kras/data/atac.seq/output/atac-seq-pipeline/scripts
./aale.kras/scripts
./panc.plasma.2020/scripts
./exoRNA-biomarkers-panc/scripts
./SalmonTools/scripts
./exoTIC-biomarkers/scripts
```

## 1) estimating abundance
1. create a salmon index from the reference transcripts
> the annotations (ie the reference transcripts) can be found at
```
(base) [aedavids@courtyard genomes.annotations]$ pwd
/public/groups/kimlab/genomes.annotations

(base) [aedavids@courtyard genomes.annotations]$ ls
adapters/                                            gencode.32/             repeat.browser.hg38reps.fa
alu.j.bed                                            gencode.34/             rmsk.tx.2.gene
alu.s.bed                                            gencode.te.cons.gtf     rmsk.tx.genes
alu.total.bed                                        GRCh38_rmsk_TE.gtf      rmsk.tx.names
alu.y.bed                                            HG.38/                  te.element.consensus.fa
atac./                                               hg38.chrom.sizes        tmp.rmsk.fa
atac.hg38/                                           HG.38.w.te.cons/        UCSC.gb.rep.fa
atac.te.consensus/                                   hg_rep.fa               ucsc.rmsk.gene.names.txt
atac.te.locus/                                       ltr7.gtf                ucsc.rmsk.tx.2.gene.csv
GCA_000001405.15_GRCh38_no_alt_analysis_set.dict     ltr7.mafft.fasta        ucsc.rmsk.tx.names.txt
GCA_000001405.15_GRCh38_no_alt_analysis_set.fna      ltr7.seq.fasta          ucsc.rmsk.tx.name.txt
GCA_000001405.15_GRCh38_no_alt_analysis_set.fna.fai  preparsed/
gencode.31/                                          quant.data.summary.csv
```

> The generated index files can be found at
```
(base) [aedavids@courtyard indexes]$ pwd
/public/groups/kimlab/indexes

base) [aedavids@courtyard indexes]$ ls
decoy/                            gen.34.ucsc.locus.index/         repguide.bowtie.indexes/
gen.31.rmsk.q.6.k.31.index/       gencode.32.v.1.index/            sel.aln.gen.34.index.salmon.1.2.1/
gen.31.ucsc.rmsk.k.31.q.6.index/  gencode.te.locus.v.1.index/      sel.aln.gen.34.ucsc.rmsk.index.salmon.1.2.1/
gen.32.te.cons.index/             gen.v31.k.31.v.0.14.index/       te.consensus.v.1.index/
gen.32.ucsc.rmsk.index/           new.gen.31.rmsk.q.6.k.31.index/  te.locus.v.1.index/
```
> the info.json contains the name of the generated index in a given directory. Our naming convention is it should match the directory name
```
(base) [aedavids@courtyard gencode.32.v.1.index]$ pwd
/public/groups/kimlab/indexes/gencode.32.v.1.index
(base) [aedavids@courtyard gencode.32.v.1.index]$ cat info.json |jq
{
  "index_version": 4,
  "reference_gfa": [
    "gencode.32.v.1.index"
  ],
  "sampling_type": "dense",
  "k": 31,
  "num_kmers": 140115237,
  "num_contigs": 1423672,
  "seq_length": 182825397,
  "have_ref_seq": true,
  "have_edge_vec": false,
  "SeqHash": "4260e6940afd09855e30858f10b1382e01f2dc08d0c8148e279649e8f97cf722",
  "NameHash": "b3eb3ec3cd90dd39a891ce776b0967e12eb805015fe1ec6b349371928afaff5f",
  "SeqHash512": "2bc9ae123f8d65c9f4b90fed5c1ebd2346920a7c48719b2b60b97274c348ecdf9b53758a497c290504a0327f231d29b4be33e838df788b3a0fbf1a73c25b5f4f",
  "NameHash512": "e7d55425e73a21f751e6a083075edb98aac2bb9985e067ae37c2afa585a3a7e7b9cc72e088fcd07bee9cd90389dc5800465a3382a80cdf2f4179b681e862919f",
  "DecoySeqHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "DecoyNameHash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "num_decoys": 0,
  "first_decoy_index": 18446744073709552000
}
(base) [aedavids@courtyard gencode.32.v.1.index]$ 
```

2. use 'salmon quant' to calculate the estimated abundance of our samples 

## 2. create a SummarizedExperiment data object
ref: [https://bioconductor.org/packages/release/bioc/vignettes/SummarizedExperiment/inst/doc/SummarizedExperiment.html](https://bioconductor.org/packages/release/bioc/vignettes/SummarizedExperiment/inst/doc/SummarizedExperiment.html)

SummarizedExperiment objects are used in many downstream processing. E.G. DESeq2

1. creating a tx2Gene file
this file has two columns and maps the transcript ids in the salmon quant.sf file to gene ids. Given a quant.sf you can figure out which index file was used during the 'salmon quant' processing by looking in the cmd_info.json file

```
(base) [aedavids@courtyard gencode.salmon.out]$ pwd
/public/groups/kimlab/kras.ipsc/bulk.data/day.5/ctrl.1/gencode.salmon.out
(base) [aedavids@courtyard gencode.salmon.out]$ cat cmd_info.json |jq
{
  "salmon_version": "1.0.0",
  "index": "/public/groups/kimlab/indexes/gencode.32.v.1.index/",
  "libType": "A",
  "mates1": "output_forward_paired.fq.gz",
  "mates2": "output_reverse_paired.fq.gz",
  "threads": "16",
  "validateMappings": [],
  "gcBias": [],
  "seqBias": [],
  "output": "/public/groups/kimlab/kras.ipsc/bulk.data/day.5/ctrl.1/gencode.salmon.out/",
  "auxDir": "aux_info"
}
``` 
salmon idex output
```
/public/groups/kimlab/indexes/gen.v31.k.31.v.0.14.index
(base) [aedavids@courtyard gen.v31.k.31.v.0.14.index]$ cat refInfo.json |jq
{
  "ReferenceFiles": [
    "gencode.v31.transcripts.fa"
  ]
}
```

create tx2gen file from the reference annotation
```
/public/groups/kimlab/genomes.annotations/gencode.31
```
has a bunch of csv files. not clear what the source of all these transcript and gene id maps was or how they where constructed

Roman said "use cut -d '|' " to create the tx2Gene file. "you do not need to touch the quant.sf files" the names are compound however also long at the tx2gene values are in the quant.sf files you will be okay