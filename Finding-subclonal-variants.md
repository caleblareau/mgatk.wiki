# Finding informative variants using mgatk

The base CLI execution of mgatk does not identify subclonal variation in one shot. Rather, the
CLI enumerates the alternate allele of all possible variants. So, when conducting analyses, 
one uses the output of the mgatk CLI to then 1) import variants into an interactive environment 
(we make it easy with R) and then 2) identify variants based on user-defined thresholds that can
be rapidly tweaked. 

An example of this workflow is provided at the vignette here: [CRC tumor vignette](https://caleblareau.github.io/bits/ATAC/CRC-tumor.html). The vignette contains several sections specifically related to the dataset at hand, but skipping to the `Find mtDNA variants` section will get you going from base mgatk execution -> high quality variants most quickly. 

The core function for performing variant calling is available as a `source`-able [Rscript](https://gist.githubusercontent.com/caleblareau/baee9629b9bf4c8ada1a833174ddef3e/raw/7e280c170128404789e0e62a1e1ef0dce1bdb09b/variant_calling.R). You can quickly stream this file like so: 

```
wget https://gist.githubusercontent.com/caleblareau/baee9629b9bf4c8ada1a833174ddef3e/raw/7e280c170128404789e0e62a1e1ef0dce1bdb09b/variant_calling.R
```

Note: this variant calling script was last updated on **25 January 2020**. 

**Important:** this approach doesn't really work with droplet scRNA-seq since only one strand is being sequenced. Thus, the whole philosophy of strand concordance dissolves!! I don't know of the best way to _de novo_ find subclonal variants in droplet-based single-cell RNA-seq, and generally would advise against even trying... it's cost me more hours of pain than I care to admit! 

<br><br>