**required**
- http://broadinstitute.github.io/picard/
- GATK # https://www.amazon.com/clouddrive/folder/TMkWwhkPSi6fsuk2wI8l4Q
- samtools 
- sambamba (for fast sort)
```sh
apt-get install littler # for Rscript
```

**add read group**
```sh
java -jar /program/picard-tools-2.1.1/picard.jar AddOrReplaceReadGroups INPUT=Pepper_1.55_R_reference_genome_R.taeahn.sorted.bam OUTPUT=Pepper_1.55_R_reference_genome_R.taeahn.sorted.bam.rg.bam LB=taeahn PL=Illumina PU=NA SM=taeahn VALIDATION_STRINGENCY=LENIENT
```