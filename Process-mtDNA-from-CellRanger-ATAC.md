# Downstream analyses from CellRanger-ATAC with mgatk

_Caleb Lareau_

## Basic processing with CellRanger-ATAC

Here's a basic call for preprocessing scATAC samples using CellRanger-ATAC--

```
cellranger-atac count \
  --fastqs fastq --id example --sample example \
  --reference $path_to_cellranger_atac_custom_reference \
  --localcores 12
```

NOTE: the above code chunk is not custom to **mgatk** except for the use of the CellRanger-ATAC custom reference, which is discussed [more here](https://github.com/caleblareau/mgatk/wiki/Increasing-coverage-from-10x-processing).

## Downstream processing with mgatk

Utilizing the `.bam` file contained in the `outs` in CellRanger-ATAC output, we can launch a genotyping call.

```
mgatk bcall -i example/outs/possorted_bam.bam \
  -n CR_test1 -o CR_test1_mgatk -c 12 \
  -bt CB -b sample/outs/filtered_peak_bc_matrix/barcodes.tsv
```

Here, every cell passing filter from the CellRanger-ATAC process will be listed in the `barcodes.tsv` file. Check out the documentation for other options as to which cells are nominated from the `.bam` file (there are also coverage-based options) as well as other hyper-parameters for the call. As shown above, `-c 12` indicates that 12 cores will be used for genotyping (set according to your compute capabilities), `-bt CB` indicates that the `CB` SAM tag denotes the barcodes per single-cell (default for 10X `.bam` files), and `-i` is the filepath to the input `.bam` file, which should be consistent with how the execution of `CellRanger-ATAC` was executed above. Finally, the `-n` and `-o` options specify the output file name prefixes and output directory, respectively. Choose any informative name for the samples. 

<br>
