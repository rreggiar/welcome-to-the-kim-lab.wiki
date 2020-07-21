# Kras IPSC data overview

Follow up from separate meeting with Prof and Roman on 6/9/2020, and addition notes

Goal: find evidence that extracellular RNA influences IPSC differetiation

## data set :

## bulk intra cellular rna sequence sets

- fastq files (HiSeq read data)
    * /public/groups/kimlab/kras.ipsc/bulk.data/day.{5,7}/{ctrl,kras}.{1,2,3}/output_reverse_paired.fq.gz
    * /public/groups/kimlab/kras.ipsc/bulk.data/day.{5,7}/{ctrl,kras}.{1,2,3}/output_forward_paired.fq.gz
    * example first entry:
        + first line is read identifier
        + second line is sequence
        + third line is always '+'
        + forth line is read quality for each neculeotide
```
   (base) [aedavids@courtyard ctrl.1]$ zcat output_forward_paired.fq.gz | head -n 4
   
    @K00188:93:HVYFJBBXX:3:1101:1479:1490 1:N:0:GCCAAT
    GGCGTACAGCAGTGTCAACGTAGTAGTTAACAGGGTCTCCGCTGTGGATCATCAGGCCATCCACAAACTTCATGGATTTAGCCCTCTGTCCTCGGAGTTTC
    +
    AAFFFJAFJJJJJJJJJJ<-FFJJJJJJJJJJF7FJ-FFF7FJA-FFJFFJFFJJFJFJFFA7F7<A<JJJ<JJ<<FJFFFFJJJFFF7<<JJAAF<7A<J
```

- the alignement files
    * /public/groups/kimlab/kras.ipsc/bulk.data/day.{5,7}/bam.files/{ctrl,kras}.{1,2,3}star.out/pass.2/*.bam
    
- output files from star, salmon, can be found under
    * /public/groups/kimlab/kras.ipsc/bulk.data/day.{5,7}/{ctrl,kras}.{1,2,3}/
    
## bulk extra cellular data 'library created from media in petri dish'
we only have day 5 data

- fastq files (HiSeq read data)
    * /public/groups/kimlab/kras.ipsc/bulk.data/day.{5,7}/{ctrl,kras}.{1,2,3}/output_{forward,reverse}_{paried,unpaired}.fq.gz

- the output files form star, salmon, ... can be found under 
  * /public/groups/kimlab/kras.ipsc/exo.data/gen1c.day.5.exo.input.data/{ctrl,kras}.{1,2,3}
  
- the bam files
    * /public/groups/kimlab/kras.ipsc/exo.data/gen1c.day.5.exo.input.data/{ctrl,kras}.{1,2,3}/star.out/*.bam
    * bam example
      + first line
      
      ```
      samtools view ctrl.1.out.bam  | head -n 5 | tee ~/t
        $ cat ~/t | head -n 1 | tail -1
NB551675:38:HTMGLAFXY:1:11101:10183:1121    163 chr21   8254748 0   113M    =   8254748 113 GCCATGATTAAGAGGGACGGCCGGGGGCATTCGTATTGCGCCGCTAGAGGTGAAATTCTTGGACCGGCGCAAGACGGACCAGAGCGAAAGCATTTGCCAAGAATGTTTTCATT   AAAAAEEEEEAEEEEEEEEEEEEEEEEEEEEEEEE<EEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEAEEEE/EEEEEEEEEE6EEEEEEE<EAEEEEAEEAE   NH:i:8  HI:i:1  AS:i:224    nM:i:0
        ```
        
     + second line
        ```
        $ cat ~/t | head -n 2 | tail -1
        NB551675:38:HTMGLAFXY:1:11101:10183:1121    83  chr21   8254748 0   113M    =   8254748 -113    GCCATGATTAAGAGGGACGGCCGGGGGCATTCGTATTGCGCCGCTAGAGGTGAAATTCTTGGACCGGCGCAAGACGGACCAGAGCGAAAGCATTTGCCAAGAATGTTTTCATT   <///A//EAE///<A/EEEEEAE<<EEEEAEEEEEEEEEEEEAEEEEEEA/EE/EEEEEEEEEEAEEEEAEEEAEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEEAAAAA   NH:i:8  HI:i:1  AS:i:224    nM:i:0
        ```