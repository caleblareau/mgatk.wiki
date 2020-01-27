# User-defined mitochondrial genome
_Caleb Lareau_

Several common mtDNA reference genomes are built into **mgatk**. If the one that you use is not present, this page shows how to supply one. 

To see the supported genomes, execute the following command:

```
mgatk support
```

Given the `.fa` or `.fasta` file that was part of your reference genome for whichever
tool, one can extract only the mitochondrial genome  using the following command for
`chrM` (update your mitochondrial
genome name accordingly-- other examples may be `MT`). Here's what we did for the `mm10`
genome--

```
samtools faidx mm10.fa chrM  >> mm10.fasta
```

With the abridged `.fasta` file generated, one can supply it as the value to the 
`--mito-genome`

<br>