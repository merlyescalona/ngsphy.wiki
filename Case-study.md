## Introduction
We have designed a test case scenario, which demonstrates how to incorporate NGSphy in a study where one would like to optimize the design of a sequencing experiment (in terms of output, technology). The test scenario consist on the simulation of a single alignment and the generation of 100 NGSphy replicates for different coverage levels (1,5,10,50,100x). Afterwards data generated will be processed and variants will be called.

## Methods
### Simulations

We selected a balanced gene-tree, which was introduced to NGSphy. The DNA sequences were evolved along the gene tree using INDELible [(Fletcher and Yang 2009)]() under a JC model substitution model. The sequences have been generated without indels and of 10.000 bp length (details in Table 2). Finally, NGSphy 100 replicates (with the underlying calls of ART [(Huang et al. 2012)]() were generated in order to get Illumina paired-end reads of 150bp (from a HiSeq2000 sequencing machine) at 5 different coverage levels (1,5,10,50,100x).

![Balanced tree](img/balanced.tree.png)

## Data Processing

Prior to mapping, we randomly sampled from one of the sequences in the true alignment (sequence with description 1_0_2) to be used as the reference. Afterwards, we mapped the reads per individual per replicate to the reference sequence using the MEM algorithm of BWA Version  0.7.7-r441 [(Li and Durbin 2009)](). Following a standardized best-practices pipeline [(Van der Auwera and Carneiro 2013)](), we mapped reads from all replicates were independently processed, performing local realignment around indels and removing PCR duplicates.  The true variable sites for the true alignment were extracted with NGSphy (NGS mode = read counts, with no error). Then, the variant calling process was made with GATK [(Mckenna et al. 2010)](), specifically using the single sample variant calling - joint genotyping framework using HaplotypeCaller and GenotypeVCF modules. Finally, comparing the resulting VCFs to the TRUE VCF.
Results
