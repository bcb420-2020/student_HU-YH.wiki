# Objective

Complete Assignment 3

# Process 

## GSEA

Geneset permutation is default for preranked analysis.

Chose **No Collapse** when we have no chip platform informaiton.

## Cytoscape and GSEA in R

For GSEA automation in R, it might be helpful to copy command from GSEA GUI.

When run GSEA, path of document will be saved in result folder and used when run Cytoscape automatically from R. So use result from different machine/container with different file path may cause problem.

## Cytoscape

We can search for specific pathway name or gene name on the top right search box.

For legend, legend creator can be helpful.

Reduce q-value threshold when the enrichment map is too complicated.i.e. contain too many nodes/edges.

## Number of nodes and edges in cytoscape

In cytoscape, find **Network** on the left control panel. There are 2 numbers, first one is number of nodes, second one is number of edges.

Remeber to change preference setting for autoannotate **collapse all**

