```python
import pysam
samfile = pysam.Samfile( file_bam, "rb" )
for line in it:
    # Check qual
    if line.is_proper_pair == False:
        continue
    if line.is_duplicate   == True:
        continue
    if line.is_qcfail      == True:
        continue
    if line.is_secondary   == True:
        continue
    if line.is_read1 == True and line.is_reverse == True:
        strandness = '+'
    elif line.is_read1 == True and line.is_reverse == False:
        strandness = '-'
    elif line.is_read2 == True and line.is_reverse == True:
        strandness = '-'
    elif line.is_read2 == True and line.is_reverse == False:
        strandness = '+'
    else:
        strandness = '0'
    chromosome   = line.reference_name
    dicFlag      = kang.flagparser(line.flag)
    cigar        = line.cigarstring
    startP       = line.pos
    fragsize     = line.tlen
    qname        = line.qname
    properpaired = line.is_proper_pair
'''