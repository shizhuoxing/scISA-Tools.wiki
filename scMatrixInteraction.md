### single cell matrix interaction

Dependencies
R-3.4.1 or later with ggplot2 | gridExtra | grid | Seurat | DropletUtils
CellRanger 3.1.0 or later

scMatrixTransform.R
cd ./TEST && awk '{print $1"\t"$2"\tGene Expression"}' genes.tsv > features.tsv && rm genes.tsv && sed -i 's/\./\-/' barcodes.tsv && gzip *

extractSubMatrix.pl

scMatrix2CellRangerH5.py
/youpath/cellranger-3.1.0/miniconda-cr-cs/4.3.21-miniconda-cr-cs-c10/bin/python scMatrix2CellRangerH5.py –m ./TEST -c  example.filtered_feature_bc_matrix.h5 -o ./test.h5
cellranger reanalyze --id=TEST --matrix=./test.h5 --localcores=5

exportSeuratProjection.R
importCustomClusterInfo2Seurat.R