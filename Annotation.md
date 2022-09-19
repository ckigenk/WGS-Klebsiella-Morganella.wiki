```
prokka --cpus 4 --prefix Kleb --kingdom Bacteria --locustag Kleb assembly.fasta
```
<pre>
.
├── Kleb.err
├── Kleb.faa
├── Kleb.ffn
├── Kleb.fna
├── Kleb.fsa
├── Kleb.gbk
├── Kleb.gff
├── Kleb.log
├── Kleb.sqn
├── Kleb.tbl
├── Kleb.tsv
└── Kleb.txt
</pre>
Number of predicted proteins
```
grep  '>' Kleb.faa | wc -l
```
output
total ;12171
hypothetical: 7635

Number of gene transcripts
Total: 12263


