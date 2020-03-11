# Objective

Practice GSEA

# Problem

Error returned when tried to load the given .rnk data into GSEA.

Solved but don't understand the reason. Initially I download the .rnk file by 'find file', this return error. Then I went to 'code' page of student wiki and download .zip, now it works.

# Result

## Explain the reasons for using each of the above parameters.

.rnk file is required for preranked analysis.

Gene set permutation is default for preranked analysis. In addition, we do not have phenotype labels, which is required for phenotype permutation. More about choice of permutation can be found [here](http://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/FAQ#Why_does_GSEA_give_me_significant_results_with_gene_set_.28tag.29_permutation.2C_but_not_with_phenotype_permutation.3F)

As for choice of gene set size ,the lower limit is the same as the GSEA default, which is intended for avoiding extreme normalized result. The upper limit is 200, which is smaller than default 500 upper limit. We also need a upper bonund to avoid extreme normalized result, in addition, the program will run faster with a smaller upper bond since the size of sample is smaller.

Default number of permutations, stability of estimation increase as the number increase, but runtime also increase as the number increase.

## What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? What is its pvalue, ES, NES and FDR associated with it? How many genes in its leading edge? What is the top gene associated with this geneset

### Mesenchymal subtype

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION

pvalue = 0.000, ES = 0.86, NES = 2.63, FDR = 0.000

number of genes in its leading edge:110

top gene: FBN1

### Immunoreactive subtype

HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE

pvalue = 0.000, ES=-0.86, NES= -3.04, FDR = 0.000

number of genes in its leading edge:69

top gene: PROCR

# Reference
[GSEA wiki and user guide](https://en.wikipedia.org/wiki/Gene_set_enrichment_analysis)