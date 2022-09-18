```
porechop -i Klebsiella_raw_reads.fastq -o Klebsiella_trimmed.fasta --format fasta -t 10
```
<pre>Trimming adapters from read ends
  PCR_2_start: TTTCTGTTGGTGCTGATATTGC
    PCR_2_end: GCAATATCAGCACCAACAGAAA

4,319 / 4,319 (100.0%)

  189 / 4,319 reads had adapters trimmed from their start (1,995 bp removed)
  297 / 4,319 reads had adapters trimmed from their end (3,553 bp removed)


Splitting reads containing middle adapters
4,319 / 4,319 (100.0%)

0 / 4,319 reads were split based on middle adapters</pre>