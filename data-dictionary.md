# Kim Lab Data Dictionary
## last update: 06/26/2020

### [Gencode](https://www.gencodegenes.org)
* most comprehensive transcriptomic annotations available for *Hg38*, has
detailed information on the biotypes and numerous file formats to ensure
you can parse out almost all the information you could want. Frequently
updated so important to keep track of the version you are using. Many
published analyses end up using older versions.

### *TE locus*
* This is a phrase I (rreggiar) made up to represent a key reference we use
to align to transposable element features in the txome. This reference
contains all of the TE insertion sequences and locations pulled from the
[UCSC Genome Browser](https://genome.ucsc.edu/cgi-bin/hgTables)'s
repeat-masked track.

### *exo*, *intra*, *plasma*
* *exo*: prepared from extracelluar media *in vitro*
* *intra*: prepared from whole cell lysate *in vitro*
* *plasma*: prepared from clinical human plasma samples


## data repository road map:

overview top level directory

/public/groups/kimlab/ TODO


kras.ipsc: induced pluripotent stem cells, kras knock down vs control
    
```
(base) [aedavids@courtyard kimlab]$ find /public/groups/kimlab/kras.ipsc -maxdepth 1 -type d
/public/groups/kimlab/kras.ipsc
/public/groups/kimlab/kras.ipsc/bulk.data
/public/groups/kimlab/kras.ipsc/exo.data
/public/groups/kimlab/kras.ipsc/nanopore.data
/public/groups/kimlab/kras.ipsc/te.consensus.nanopore.data
/public/groups/kimlab/kras.ipsc/single.cell.data
/public/groups/kimlab/kras.ipsc/kallisto.sc
/public/groups/kimlab/kras.ipsc/RNAEditingIndexer
/public/groups/kimlab/kras.ipsc/cross.compare.de.seq
/public/groups/kimlab/kras.ipsc/ipsc.analysis
/public/groups/kimlab/kras.ipsc/gen1c.exo
```

- bulk.data
    * libraries created from cell culture not single cells
 
 - exo.data
    * extra cellular data. 
    * library created from media in petri dish
    
- nanopore.data
    * long read data
    * everything else is probably next gen. sequence datathat is say illumina reads

- te.consensus.nanopore.data
    * TODO
    * ??? reads are mapped to a reference that includes transposable, jump genes, transposons
    * base calling done by consensus. reads are stacked at each position choose the most likely base
    * long read sequencing
    
- single.cell.data
    * ??? 10X + illumina
    
- kallisto.sc
    * TODO
   
- RNAEditingIndexer
    * TODO
    
- cross.compare.de.seq
    * TODO
    * DESeq2 analysis
        + typically this is "a" vs. "b"
        + how do we find more information?
            - ?? maybe a little readme.md ???
        + how can we reverse engineer this or recreated it
            - what pipline, script, ... git commit id
            - what where the input files?
            
- ipsc.analysis
    * TODO
    
- gen1c.exo
    * TODO
    
 
    
