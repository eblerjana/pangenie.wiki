# Using PanGenie-ready VCFs produced by HPRC

We have generated PanGenie-ready VCFs from the HPRC year 1 Minigraph-Cactus graph (https://doi.org/10.1038/s41586-023-05896-x) as well as the HPRC year 2 graph.

They are available at:

| Dataset | PanGenie input VCF        |  Callset VCF         | 
|-------------| :-------------: |:-------------:|
| HPRC1-GRCh38 (88 haplotypes) | [graph-VCF](https://zenodo.org/record/6797328/files/cactus_filtered_ids.vcf.gz?download=1)     |  [callset-VCF](https://zenodo.org/record/6797328/files/cactus_filtered_ids_biallelic.vcf.gz?download=1)    
| HPRC1-CHM13 (88 haplotypes) | [graph-VCF](https://zenodo.org/record/7839719/files/chm13_cactus_filtered_ids.vcf.gz?download=1) | [callset-VCF](https://zenodo.org/record/7839719/files/chm13_cactus_filtered_ids_biallelic.vcf.gz?download=1)
| HPRC2-CHM13 (462 haplotypes) | [graph-VCF](https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/scratch/2026_03_30_pangenie/mc_filtered_ids.vcf.gz) | [callset-VCF](https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/scratch/2026_03_30_pangenie/mc_filtered_ids_biallelic.vcf.gz)   |
| HPRC2-GRCh38 (462 haplotypes) | [graph-VCF](https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/scratch/2025_02_28_minigraph_cactus/hprc-v2.0-mc-grch38/hprc-v2.0-mc-grch38.pgin.vcf.gz) | [callset-VCF](https://s3-us-west-2.amazonaws.com/human-pangenomics/pangenomes/scratch/2025_02_28_minigraph_cactus/hprc-v2.0-mc-grch38/hprc-v2.0-mc-grch38.pgbi.vcf.gz)   |

For each VCF, there is two versions. A multi-allelic graph-VCF (second column) representing the pangenome graph that is to be used as input to PanGenie, and a bi-allelic callset-VCF (third column) describing all variant alleles contained in the bubbles of the pangenome graph. These VCFs follow the same format as described in Section [Genotyping variation nested inside of bubbles](https://github.com/eblerjana/pangenie/wiki/A:--Genotyping-variation-nested-inside-of-bubbles) and the same commands can be used to run PanGenie and the postprocessing step:


``` bat

# run PanGenie (>=v3.0.0) preprocessing
PanGenie-index -v <graph-vcf> -r <reference-genome> -t 24 -o index

# run PanGenie (>=v3.0.0) on a specific sample (using 24 cores), produces genotyped VCF "pangenie_genotyping.vcf".
# to genotype multiple samples, run this command on each sample separately. PanGenie-index needs to be run only once.
PanGenie -f index -i <input-reads> -o pangenie -j 24 -t 24


# decompose bubbles and produce a bi-allelic VCF with genotypes for each (nested) allele
cat pangenie_genotyping.vcf | python3 convert-to-biallelic.py <callset-VCF> > pangenie_genotyping_biallelic.vcf


```

The script `` convert-to-biallelic.py `` is provided [here](https://github.com/eblerjana/pangenie/blob/master/pipelines/run-from-callset/scripts/convert-to-biallelic.py).



# Preparing PanGenie-ready VCFs from Minigraph-Cactus graphs

You can also generate your own PanGenie-ready VCFs from a Minigraph-Cactus graph containing **human** samples. What you need in order to do so, is the VCFs produced by the [Minigraph-Cactus pipeline](https://github.com/ComparativeGenomicsToolkit/cactus), as well as the GFA file of the graph itself. 

The pipeline provided here: [pipelines/prepare-vcf-from-MC](https://github.com/eblerjana/pangenie/blob/master/pipelines/prepare-vcf-from-MC) can then be used in order to produce a graph-VCF as well as the corresponding callset-VCF in the same format as explained in Section [Genotyping variation nested inside of bubbles](https://github.com/eblerjana/pangenie/wiki/A:--Genotyping-variation-nested-inside-of-bubbles). Again, the same commands as listed above can be used to run PanGenie and the postprocessing step.
