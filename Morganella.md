```
porechop -i FAQ01173_pass_barcode01_eb5022c4_0.fastq -o Morganella_trimmed.fa --format fasta -t 10
```
No adapters found - output reads are unchanged from input reads

```
flye --nano-raw Morganella_trimmed.fa -o assembly -g 3.9m -t 10 -i 2
```
<pre>  Total length:   1860238
        Fragments:      25
        Fragments N50:  105265
        Largest frg:    228564
        Scaffolds:      0
        Mean coverage:  3</pre>
