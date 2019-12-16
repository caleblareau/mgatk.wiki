# Downstream analyses from CellRanger-ATAC with mgatk

## Basic processing with CellRanger-ATAC

Here's a basic call for preprocessing scATAC samples using CellRanger-ATAC--

```
cellranger-atac count \
  --fastqs fastq --id sample --sample sample \
  --reference $cellranger_atac_reference \
  --localcores 12
```

## Downstream processing with mgatk

From inside the `outs` in CellRanger output, we can launch a genotyping call.

```
mgatk bcall -i sample/outs/possorted_bam.bam \
  -n CR_test1 -o CR_test1_mgatk -c 12 \
  -bt CB -b sample/outs/filtered_peak_bc_matrix/barcodes.tsv
```

<br>
