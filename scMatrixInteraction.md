## Single Cell Matrix Interaction Tools Set

When analyzing data for single-cell projects, we often encounter the problem of manipulating and visualizing the matrix, and often need to manually adjust and find subsets of cells through visualization tools such as Loupe Browser

### Dependencies  
R-3.4.1 or later with ggplot2 | gridExtra | grid | Seurat | DropletUtils  
CellRanger 3.1.0 or later  

### Module1: single cell matrix format transform

**Case 1:** 10x genomics sparse matrix transform to text matrix
```
Rscript scMatrixTransform.R scMatrixPath OutPutPath SampleName sparse2text  
```

**Case 2:** text matrix transform to 10x genomics sparse matrix
```
Rscript scMatrixTransform.R scMatrixPath OutPutPath SampleName text2sparse  
```
```
cd OutPutPath && awk '{print $1"\t"$2"\tGene Expression"}' genes.tsv > features.tsv && rm genes.tsv && sed -i 's/\./\-/' barcodes.tsv && gzip *  
```

Below is the filed position of parameters interpretation:
```
**scMatrixPath:**  
**OutPutPath:**  
**SampleName:**  
**text2sparse:**  
**sparse2text:**  
```

### Module2: extract single cell submatrix
Here is an example for classifying CCS generate from PacBio original scIsoSeq library construction protocol with 10X genomics and BGI patented HIT-scISOseq library construction protocol with 10X genomics.

```
perl extractSubMatrix.pl -bclist bclist -inputematrix inputematrix -outputmatrix outputmatrix
```

`classify_by_primer` wraps a tool to detect full-length transcript from CCS base on PacBio original scIsoSeq library construction protocol with 10X genomics and BGI patented HIT-scISOseq library construction protocol with 10X genomics.

```
Despriprion: extract single cell submatrix of specified cell barcode list.  
Author: shizhuoxing@dingtalk.com  
Data: 20210126  
Usage: perl extractSubMatrix.pl -bclist bclist -inputematrix inputematrix -outputmatrix outputmatrix  

Options:  
        -bclist*:              specified cell barcode list  
        -inputematrix*:        raw matrix in text format  
        -outputmatrix*:        output submatrix in text format  
        -help:                 print this help  
```

### Module3: Seurat and Loupe Browser interaction
```
/youpath/cellranger-3.1.0/miniconda-cr-cs/4.3.21-miniconda-cr-cs-c10/bin/python scMatrix2CellRangerH5.py –m ./TEST -c  example.filtered_feature_bc_matrix.h5 -o ./test.h5  
cellranger reanalyze --id=TEST --matrix=./test.h5 --localcores=5  
```

exportSeuratProjection.R  
importCustomClusterInfo2Seurat.R