# Overview

This page describes the additional modules dedicated to detecting and quantifying mtDNA deletions from sequencing data. We've most thoroughly evaluated our computational approach using the mscATAC-seq approach, but the general approach can be applied in other settings, such as exome sequencing data. Overall, three main execution steps are required: 1) deletion detection; 2) single-cell preparation (optional but suggested); 3) quantification of deletion heteroplasmy.

## Step 1. Detect deletions in bulk .bam file

The first step is to identify deletions. The `mgatk-del-find` executable takes in a `.bam` file (presumably containing many single-cells for a single-cell assay) and returns the most likely positions that are participating in a deletion. An example of this functionality is available in `tests` from this repository. Execute the command like so:

```
mgatk-del-find -i barcode/pearson_bci.bam
```

This will produce three output files in the same file path as the original `.bam` file, including two plots and one raw data table. First, let's look at the output data table:

`head barcode/pearson_bci.clip.tsv`

```
position	coverage	clip_count
16569	289	286
1	235	201
13095	526	192
6073	450	178
3571	391	74
10934	276	72
301	383	67
13753	644	53
296	504	48
```

This file shows the number of reads that cover each position as well as the number of reads that are clipped at the particular position, sorted by the number of clipped reads. Unsurprisingly, positions 1 and 16569 come near the top, which is to be expected as the mtDNA is circular and is linked at these two positions. While this table is good for parsing and downstream analyses, we include a summary visualization in the `pearson_bci.clipped_viz.pdf` file to rapidly determine potential mtDNA deletion points:

![clips](https://user-images.githubusercontent.com/16229089/70869377-52812580-1f58-11ea-8e23-9bc88df72b81.png)

Here, the plot shows the positions of the mtDNA genome along the x-axis and the number of clipped reads where a clip occurs at the particular position. The top ten most clipped loci are shown with the position annotated (excluding the circular genome junction in the d-loop). After evaluating several different datasets for putative mtDNA deletions, were observed recurrent positions that are nominated, which are shown in grey. In other words, we've identified several positions that correspond to a "filter list" that we de-emphasize with this color scheme. From this visualization, we can see that `6073-13095` is the most likely deletion for this sample. 

We can verify that the purported clips correspond to a loss of coverage in the putative deleted area by looking at the `pearson_bci.coverage_viz.pdf` file:

![coverage](https://user-images.githubusercontent.com/16229089/70869376-52812580-1f58-11ea-95ed-71e17819f7fa.png)

Overall, these images strongly implicate the `m.6073-13095` region as an mtDNA deletion in this sample. 

## Step 2. Process mtDNA sequencing data using mgatk (optional)

```
mgatk bcall -i barcode/pearson_bci.bam -o pearson_bci -n pearson_bci -c 4 \
     -g rCRS -qc -bt CB -b barcode/pearson_barcodes.tsv 
```

## Step 3. Genotype single cells with mgatk-del

<br><br>