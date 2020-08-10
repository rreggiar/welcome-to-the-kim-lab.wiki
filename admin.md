
# Managing compute resources

# storage
to view current disk utilization use 'viewquota'
```
(base) [aedavids@courtyard ~]$ viewquota kimlab
Project quota on /export (/dev/mapper/vg_1-lv_1)
Project ID   Used   Soft   Hard Warn/Grace   
---------- --------------------------------- 
kimlab      12.6T    15T    16T  00 [------
```

finding unique files and files with differences between two directories. --brief will only report files that differ. --recursive will compare any subdirectories
```
(base) [aedavids@courtyard ~]$ diff --brief --recursive $kl/aedavids $kl/kras.ipsc 
Only in /public/groups/kimlab/aedavids: agilent_sureselect_human_all_exon_v5_b37_targets.bed
Only in /public/groups/kimlab/aedavids: agilent_sureselect_human_all_exon_v5_b37_targets.bed.gz.original
Only in /public/groups/kimlab/aedavids: bin
Only in /public/groups/kimlab/kras.ipsc/bulk.data/day.5/ctrl.1: rna.edit.star.out
Only in /public/groups/kimlab/kras.ipsc/bulk.data/day.5/ctrl.1/star.out: Aligned.out.sam
```