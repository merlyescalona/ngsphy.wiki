In order to prove the proper functioning of the software and to demonstrate the correct output, we have made a test case scenario. The scenario consist on the simulation of 100 alignments starting from a tree, an anchor sequence and its corresponding relation to the tree (tip label). The goal is to reconstruct trees from the simulated alignments and compare them to the original tree. Simulation of alignments is done with NGSphy, whilst the reconstruction of the trees is done with raxml-ng [(Kozlov, 2017)]()

## Methods

The simulation process started from tree with 5 tips (haploid individuals) in Figure 1, using tip `1_0_0` as anchor and its corresponding sequence. We launched 100 replicates of NGSphy in inputmode=3, with the specified data at 100x coverage, though the NGS data was not generated (settings below). The sequences (simulated with the modified version of INDElible [(Fletcher and Yang 2009)]() --indelible-ngsphy [(Escalona, 2017)]()) were configured to evolved under a JC model, equal base frequencies and 1.000 bp. Afterwards, with the simulated alignments we reconstructed the trees with raxml-ng, with the known JC model, starting with 10 parsimony trees and generating 100 bootstraps. Finally, we calculated  a) the Robinson Foulds distance, to compare the topologies of the reconstructed tree vs. the original trees; b) the Branch scores distances  to compare the resulting trees with both topology and branch lengths and c) the pairwise polymorphisms distance (p-distance) among all the sequences and the anchor sequence, given that the re-rooting process in NGSphy is developed as a dichotomy, with outgroup being the anchor tip and which branch length is equal to 0, to prove that such process does not include any modifications on the generated sequence for the outgroup.

![Original tree](img/original.t3.tree.png)

```
[general]
path=./output/
output_folder_name=BenchmarkGT
ploidy=1
[data]
inputmode=3
gene_tree_file=files/original.tree
anchor_sequence_file=files/anchor.benchmarking.fasta
anchor_tip_label=1_0_0
indelible_control_file=files/control.benchmarking.txt
[coverage]
experiment=F:100
[ngs-reads-art]
l=150
m=250
p=true
q=true
s=50
ss=HS25
[execution]
environment = bash
runART=off
threads=2
```

## Results

After running the 100 NGSphy replicates and reconstructing the trees from the generated alignments the Robinson-Foulds distance is 0 for all the replicates, which proves that the generated trees are reconstructed correctly.  The resulting branch score distances for all the replicates has a mean of 0.0555 with a standard deviation of  0.0175. Finally, the p-distance computed between the anchor sequence (given) and the anchor tip sequence (simulated) is 0 across all replicates.

![P-distance computed between the anchor sequence (given) and the anchor tip sequence (simulated)](img/pdist_anchor_to_tip)
