BSseq
```
 k821209@cropgenomics03:~/mungbean_methylation$ ll *
 -rw-rw-r-- 1 k821209 k821209        148  1?? 21 11:21 run.bismark.sh
 -rw-r--r-- 1 k821209 k821209 8396394060  1?? 21 11:10 S_1_4_5_1.fastq.gz
 -rw-r--r-- 1 k821209 k821209 8014309256  1?? 21 11:13 S_1_4_5_2.fastq.gz
 gw:
 total 453976
 drwxrwxr-x 3 k821209 k821209      4096  1?? 21 11:21 ./
 drwxrwxr-x 3 k821209 k821209      4096  1?? 21 11:21 ../
 drwxrwxr-x 4 k821209 k821209      4096  1?? 21 11:21 Bisulfite_Genome/
 -rwxr-xr-x 1 k821209 k821209 464854829  1?? 21 11:14 Vradi_ver6.fa*
 #Reference preparation in gw folder
 $/home/k821209/programs/bismark_v0.13.1/bismark_genome_preparation --bowtie2 --path_to_bowtie /usr/local/bin/ /home/k821209/mungbean_methylation/gw/
```