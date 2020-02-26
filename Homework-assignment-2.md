# What is the top term returned in each data source?

Immune response for GO:BP, immune system for Reactome, and TYROBP causal work for wiki pathway.

# How many genes are in each of the above genesets returned? 

2286 for GO:BP, 2146 for Reactome, 61 for TYROBY causal work

# How many genes from our query are found in the above genesets?

280 for GO:BP, 217 for Reactome, 27 for TYROBY causal work

# Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

GO:BP: response to interferon-gamma

Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell

Wiki Pathway:TYROBP Causal Network

# Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Immunoreactive, top terms returned by GO:BP and reactome are obviously related to this subtype. In addition, TYROBP encodes transmembrane signaling polypeptide which contains an immunoreceptor tyrosine-based activation motif.

# Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?

Yes, in GO:BP result.

response to stimulus, response to stress and cellular response to stimulus
