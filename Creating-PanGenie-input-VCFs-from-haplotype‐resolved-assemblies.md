We have written a pipeline that calls variants from haplotype-resolved assemblies of human samples and generates a graph-VCF to be used as input to PanGenie. This pipeline is available here: https://bitbucket.org/jana_ebler/vcf-merging/src/master/pangenome-graph-from-assemblies/.
The pipeline produces two ouput VCFs. A mulit-allelic graph-VCF and a bi-allelic callset-VCF formatted as described in detail in Section [Genotyping variation nested inside of bubbles](https://github.com/eblerjana/pangenie/wiki/Genotyping-variation-nested-inside-of-bubbles).

The graph-VCF can be used as input to PanGenie to genotype graph bubbles:



The callset-VCF can then be used to convert the bubble genotypes into genotypes for all variant alleles nested inside of bubbles:
