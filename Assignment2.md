# Objective

Complete assignment 2

# Result

## plot with desired points highlighted by edgeR or limma

use plotMD as example,...represent all input argument for plotMD, other arguments goes to plotwithhight()
```
plotMD(..., status = logical)
```
the logical vector has to be the same length as the object for plotMD, then for each TRUE entry of the logical vector, corresponding point will be highlighted.

## FDR adjustment method:BH vs BY

default is BH, and BH is good enough in most cases. It can work with dependency and high correlation.(Benjamini 2001) BY is more conservative, or in another word, more strict. 

## Choice of method for differential expressio analysis

limma package guide direct user to edgeR. For edgeR, one factor analysis use exactTest, multiple factor analysis use RQualislikelihood.

## MA plot vs Volcano plot

[General ideas about MA plot](https://reneshbedre.github.io/blog/ma.html)

Use Volcano plot if you want indicates genes with statistically significant differences

## ORA visualiazation

Severl webpage give sample visualization using ORA result.

[1](https://www.jianshu.com/p/a50310f9418f)

[2](https://bioconductor.statistik.tu-dortmund.de/packages/3.8/bioc/vignettes/enrichplot/inst/doc/enrichplot.html)

## 

# Next Step

Stil confused about dispersion, heatmap clustering. In addition, my understanding regard over-representation analysis is not good.

# Reference

Benjamini, Y., & Yekutieli, D. (2001). The control of the false discovery rate in multiple testing under dependency. Annals of statistics, 1165-1188.