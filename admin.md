# handy hacks
use nohub and dataIsUp.sh to run batch job and receive a txt msg when data is up

modify the following shell script, change the phone number
```
(base) [aedavids@courtyard ~]$ cat bin/dataIsUpSMS.sh 
#!/bin/bash

set -x

# dateStamp example: 2019-12-09-23.01.43-UTC
dateStamp=`date "+%Y-%m-%d-%H.%M.%S-%Z%n"`
host=`hostname`
echo "$host data is up $dateStamp ${@:1} " | mail 6508622639@txt.att.net
(base) [aedavids@courtyard ~]$ 
```

use nohup. "do not hang up". Notice job runs in back ground output by default will be in nohup.out. You can get fancy with redirection stderr and stdout

```
(base) [aedavids@courtyard ~]$  rm nohup.out; nohup sh -c 'echo foo; sleep 10; dataIsUpSMS.sh "big job" ' &
rm: remove regular file ‘nohup.out’? y
[1] 23325
(base) [aedavids@courtyard ~]$ nohup: ignoring input and appending output to ‘nohup.out’
```

This is what the txt msg will look like
```
FRM:Andrew Davidson 
MSG:courtyard data is up 2020-08-10-11.40.10-PDT big job
```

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