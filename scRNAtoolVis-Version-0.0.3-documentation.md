# scRNAtoolVis Version 0.0.3

## Introduction

This version has been **added more pameters** to contol plot details with some advices and questions from users and my fans. If you want to use newly version, re-install it:

```R
install.packages('devtools')
devtools::install_github('junjunlab/scRNAtoolVis')

library(scRNAtoolVis)
```

New features for **clusterCornerAxes**:

> - change legend key size
> - add cellType label in plot
> - remove legend

New features for **FeatureCornerAxes**:

> - remove legend
> - no facet by samples
> - specify the corner position
> - set colorbar ranges

New features for **AverageHeatmap**:

> - remove rownames
> - remove cluster annotation name
> - mark some genes important

## load data

Let's load test data:

```R
library(Seurat)

test <- system.file("extdata", "seuratTest.RDS", package = "scRNAtoolVis")
tmp <- readRDS(test)

# add celltype
tmp$cellType <- Idents(tmp)
```

## clusterCornerAxes

You can set the **keySize** to change legend size:

```R
# legend key size
clusterCornerAxes(object = tmp,
                  reduction = 'umap',
                  clusterCol = 'cellType',
                  noSplit = T,
                  keySize = 8)
```

![](https://files.mdnice.com/user/15573/908a5b79-0baf-4e21-bac7-c2e38f52de45.png)

Add cellType names in plot:

```R
# add cell type
clusterCornerAxes(object = tmp,
                  reduction = 'umap',
                  clusterCol = "cellType",
                  noSplit = T,
                  cellLabel = T,
                  cellLabelSize = 5)
```

![](https://files.mdnice.com/user/15573/e0c842e0-865b-486d-9a32-8bc2a10169fe.png)

Remove legend:

```R
# remove legend
clusterCornerAxes(object = tmp,
                  reduction = 'umap',
                  clusterCol = "cellType",
                  noSplit = T,
                  cellLabel = T,
                  cellLabelSize = 5,
                  show.legend = F)
```

![](https://files.mdnice.com/user/15573/589c7ecc-4b79-45b7-8a02-dea0bf65d9c9.png)

Split by group:

```R
# split
clusterCornerAxes(object = tmp,
                  reduction = 'umap',
                  clusterCol = "cellType",
                  groupFacet = 'orig.ident',
                  noSplit = F,
                  cellLabel = T,
                  cellLabelSize = 3,
                  show.legend = F,
                  aspect.ratio = 1,
                  themebg = 'bwCorner')
```

![](https://files.mdnice.com/user/15573/20a63c4c-c213-4e0e-b7a8-fd674cd0969d.png)

## FeatureCornerAxes

See the default plot:

```R
# default
FeatureCornerAxes(object = tmp,reduction = 'umap',
                  groupFacet = 'orig.ident',
                  relLength = 0.5,
                  relDist = 0.2,
                  features = c("Actb","Ythdc1", "Ythdf2"))
```

![](https://files.mdnice.com/user/15573/4269d59c-f0de-4a73-9e3b-c0608658083a.png)

Remove legend:

```R
# remove legend
FeatureCornerAxes(object = tmp,reduction = 'umap',
                  groupFacet = 'orig.ident',
                  relLength = 0.5,
                  relDist = 0.2,
                  features = c("Actb","Ythdc1", "Ythdf2"),
                  show.legend = F)
```

![](https://files.mdnice.com/user/15573/4f4aa0a3-27a4-45d1-8111-0913aad48a95.png)

If we do not split the plot by group, we can set **groupFacet = NULL**:

```R
# no facet group
FeatureCornerAxes(object = tmp,reduction = 'umap',
                  groupFacet = NULL,
                  relLength = 0.5,
                  relDist = 0.2,
                  features = c("Actb","Ythdc1", "Ythdf2"),
                  aspect.ratio = 1)
```

![](https://files.mdnice.com/user/15573/92ffe6db-56e0-45f7-a9a3-ff2c4f02f915.png)

We can **specify a group** to change the corner axis position:

```R
# specify corner position
p1 <- FeatureCornerAxes(object = tmp,reduction = 'umap',
                        groupFacet = 'orig.ident',
                        relLength = 0.5,
                        relDist = 0.2,
                        aspect.ratio = 1,
                        features = c("Actb","Ythdc1", "Ythdf2"),
                        axes = 'one')

p2 <- FeatureCornerAxes(object = tmp,reduction = 'umap',
                        groupFacet = 'orig.ident',
                        relLength = 0.5,
                        relDist = 0.2,
                        aspect.ratio = 1,
                        features = c("Actb","Ythdc1", "Ythdf2"),
                        axes = 'one',
                        cornerVariable = 'ST4')

# combine
cowplot::plot_grid(p1,p2,ncol = 2,align = 'hv')
```

![](https://files.mdnice.com/user/15573/fe850292-00db-4ee8-82a5-4f39a7fd30e6.png)

Besides, we can set the **color bar value range**:

```R
# given a range to plot
p1 <- FeatureCornerAxes(object = tmp,reduction = 'umap',
                        groupFacet = NULL,
                        relLength = 0.5,
                        relDist = 0.2,
                        features = c("Actb","Ythdc1", "Ythdf2"),
                        aspect.ratio = 1,
                        themebg = 'bwCorner')

p2 <- FeatureCornerAxes(object = tmp,reduction = 'umap',
                        groupFacet = NULL,
                        relLength = 0.5,
                        relDist = 0.2,
                        features = c("Actb","Ythdc1", "Ythdf2"),
                        aspect.ratio = 1,
                        themebg = 'bwCorner',
                        minExp = 0,maxExp = 2)

# combine
cowplot::plot_grid(p1,p2,ncol = 1,align = 'hv')
```

![](https://files.mdnice.com/user/15573/c4e5a05a-aea6-440b-9792-3346d1c53c9a.png)

## AverageHeatmap

**load test data:**

```R
httest <- system.file("extdata", "htdata.RDS", package = "scRNAtoolVis")
pbmc <- readRDS(httest)

# load markergene
markergene <- system.file("extdata", "top5pbmc.markers.csv", package = "scRNAtoolVis")
markers <- read.table(markergene, sep = ',', header = TRUE)
```

Remove rownames:

```R
# remove rownames
AverageHeatmap(object = pbmc,
               markerGene = markers$gene,
               showRowNames = F)
```

![](https://files.mdnice.com/user/15573/caae582b-766c-4f0c-af2e-514e01aca19d.png)

Remove annotation name:

```R
# remove cluster anno name
AverageHeatmap(object = pbmc,
               markerGene = markers$gene,
               clusterAnnoName = F)
```

![](https://files.mdnice.com/user/15573/f95c121d-5e7c-486d-bbda-330f00806320.png)

Mark some important genes:

```R
# mark some genes
# tartget gene
annoGene <- c("LDHB","CCR7","LEF1","NKG7","CST7",
              "GZMK","HLA-DQA1","HLA-DRB1","HLA-DPA1")

AverageHeatmap(object = pbmc,
               markerGene = markers$gene,
               clusterAnnoName = F,
               showRowNames = F,
               markGenes = annoGene)
```

![](https://files.mdnice.com/user/15573/133356e7-e018-496b-a484-556a5af93316.png)

You can change heatmap width and height:

```R
# change heatmap width and height
AverageHeatmap(object = pbmc,
               markerGene = markers$gene,
               clusterAnnoName = F,
               width = 8,height = 16)
```

![image](https://user-images.githubusercontent.com/64965509/179779987-bdef794d-ab31-45a5-8ccf-e75903c7dffe.png)
