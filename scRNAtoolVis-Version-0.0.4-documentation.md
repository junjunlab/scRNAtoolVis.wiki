## Introduction

The **scRNAtoolVis 0.0.4** version supplies a **jjDotPlot** function to visualize gene expressions in a elegant way.

## Installation

Reinstall it to gain new features:

```R
install.packages('devtools')
devtools::install_github('junjunlab/scRNAtoolVis')

library(scRNAtoolVis)
```

## Load test data

```R
library(scRNAtoolVis)

httest <- system.file("extdata", "htdata.RDS", package = "scRNAtoolVis")
pbmc <- readRDS(httest)

# add groups
pbmc$groups <- rep(c('stim','control'),each = 1319)
# add celltype
pbmc$celltype <- Seurat::Idents(pbmc)

# load markergene
data("top3pbmc.markers")

# check
head(top3pbmc.markers,3)
# # A tibble: 3 x 7
# # Groups:   cluster [1]
#     vvp_val avg_log2FC pct.1 pct.2 p_val_adj cluster     gene
#       <dbl>      <dbl> <dbl> <dbl>     <dbl> <fct>       <chr>
# 1 1.74e-109       1.07 0.897 0.593 2.39e-105 Naive CD4 T LDHB
# 2 1.17e- 83       1.33 0.435 0.108 1.60e- 79 Naive CD4 T CCR7
# 3 3.28e- 49       1.05 0.333 0.103 4.50e- 45 Naive CD4 T LEF1
```

## Supply with genes

You can only supply gene names to visulaize gene expressions:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene)
```

![](https://files.mdnice.com/user/15573/48cfea45-80de-4029-9076-b4f968c3747b.png)

We can use **celltype** in the metadata to mark celltypes:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          id = 'celltype')
```

![](https://files.mdnice.com/user/15573/6ec15fe5-eaf8-454f-89fc-bffb8d8cf259.png)

Add **dendrogram** to genes using **xtree**:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          xtree = T)
```

![](https://files.mdnice.com/user/15573/35737712-508e-4d55-8cde-98d8ff93f7f0.png)

**Rescale** the gene expressions in a given range:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          xtree = T,
          rescale = T,
          rescale.min = 0,
          rescale.max = 1)
```

![](https://files.mdnice.com/user/15573/ed4623a3-c91c-4819-9bf2-5d8d164702bc.png)

You can change the **point shape**:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          xtree = T,
          rescale = T,
          rescale.min = 0,
          rescale.max = 1,
          point.shape = 22)
```

![](https://files.mdnice.com/user/15573/9de8fa52-c165-4fa8-a573-4a005d464fc6.png)

Add **geom_tile** instead of **geom_point**:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          xtree = T,
          rescale = T,
          rescale.min = 0,
          rescale.max = 1,
          point.geom = F,
          tile.geom = T)
```

![](https://files.mdnice.com/user/15573/477b1c1b-5677-4623-83df-4977ace0de4f.png)

Rescale to `-2-2`:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          xtree = T,
          rescale = T,
          dot.col = c('blue','white','red'),
          rescale.min = -2,
          rescale.max = 2,
          midpoint = 0)
```

![](https://files.mdnice.com/user/15573/b6f7f7db-2b87-4dd6-ab11-757df89f902d.png)

## Supply with marker gene

You can supply marker genes including **gene** and **celltype** column information from **FindAllMarkers** to visulaize gene expressions:

```R
jjDotPlot(object = pbmc,
          markerGene = top3pbmc.markers)
```

![](https://files.mdnice.com/user/15573/c2f3fc9d-f87e-4ca1-b636-4d6eb1b643d4.png)

You can also add dendrogram:

```R
jjDotPlot(object = pbmc,
          markerGene = top3pbmc.markers,
          xtree = T)
```

![](https://files.mdnice.com/user/15573/58e714ec-af6a-47bc-a7bf-4a9b2603c6ea.png)

Add celltype annotations for gene:

```R
jjDotPlot(object = pbmc,
          markerGene = top3pbmc.markers,
          anno = T,
          plot.margin = c(3,1,1,1))
```

![](https://files.mdnice.com/user/15573/abcc9c50-1fe4-415c-9d7a-60cd7f5cbd46.png)

Showing using heatmap:

```R
jjDotPlot(object = pbmc,
          markerGene = top3pbmc.markers,
          anno = T,
          plot.margin = c(3,1,1,1),
          point.geom = F,
          tile.geom = T)
```

![](https://files.mdnice.com/user/15573/eb5e17e5-4ee5-44ce-b292-c354ebdf2ecd.png)

Change tree position using **tree.pos** and combine tree labels using **same.pos.label**:

```R
jjDotPlot(object = pbmc,
          markerGene = top3pbmc.markers,
          anno = T,
          plot.margin = c(3,1,1,1),
          tree.pos = 'left',
          same.pos.label = T)
```

![](https://files.mdnice.com/user/15573/24f7976d-c11d-4e4d-ac90-83edae3842e1.png)

## inherite annoSegment args

You can pass other **annoSegment** parameters to ajust annotations of **jjAnno** pakcage:

```R
jjDotPlot(object = pbmc,
          markerGene = top3pbmc.markers,
          anno = T,
          plot.margin = c(3,1,1,1),
          tree.pos = 'left',
          same.pos.label = T,
          yPosition = 10.3)
```

![](https://files.mdnice.com/user/15573/5d7208ae-204b-422e-9417-1a0b4d1e02a6.png)

## Split by multiple groups

You can also visualize genes across multiple groups using **split.by**:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          id = 'celltype',
          split.by = 'groups',
          dot.col = c('#0099CC','#CC3333'))
```

![](https://files.mdnice.com/user/15573/4b71c4b8-2770-4305-8ccb-5d7c70ba30fc.png)

Set **split.by.aesGroup = T** to turn off the colors grouped by groups:

```
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          id = 'celltype',
          split.by = 'groups',
          split.by.aesGroup = T)
```

![](https://files.mdnice.com/user/15573/4feab24a-be3c-41c0-8382-9d4a9d0c4dfe.png)

Add heatmap:

```R
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          id = 'celltype',
          split.by = 'groups',
          split.by.aesGroup = T,
          point.geom = F,
          tile.geom = T)
```

![](https://files.mdnice.com/user/15573/1ea9e756-4416-41cc-8960-fcc2d2708242.png)

## Order

Supply with your own gene or cluster orders to plot:

```R
# change gene order
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          gene.order = rev(top3pbmc.markers$gene))
```

![](https://files.mdnice.com/user/15573/37431be0-825a-4522-bac4-146282e40c8f.png)

You should **turn off the ytree** when you change cluster orders:

```R
# change cluster order
jjDotPlot(object = pbmc,
          gene = top3pbmc.markers$gene,
          gene.order = rev(top3pbmc.markers$gene),
          cluster.order = 8:0,
          ytree = F)
```

![](https://files.mdnice.com/user/15573/677b7407-deeb-4f29-8e12-c93185652913.png)

## End

More args see:

```R
?jjDotPlot
```
