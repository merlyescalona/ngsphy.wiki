# Phylogenetic reconstruction from simulated alignments

To test whether NGSPhy is working as expected we performed several sanity checks and test runs.
Here we describe a particular experiment to check that the simulated alignments have in fact
evolved under the user-defined gene tree. The simulation process started from the gene tree in
Figure 1, using the tip `1_0_0` as anchor (i.e., providing a known sequence corresponding to that tip).

![Validation test: Tree](img/validation.test.tree.png)

*Figure 1: Gene-tree with five tips used for the validation. Numbers above the branches represent branch lengths in expected number of substitutions.*


We ran 100 replicates of NGSphy in inputmode 3 (single gene tree with user-defined anchor sequence).
The sequence alignments were simulated under a JC69 model [(Jukes and Cantor, 1969)](https://www.sciencedirect.com/science/article/pii/B9781483232119500097), equal base frequencies
and a length of 1000 bp. The simulated alignments were used to reconstruct maximum likelihood (ML)
trees with [raxml-ng](https://github.com/amkozlov/raxml-ng), using the (known) JC69 model. Ten heuristic searches were
performed per alignment, starting on maximum parsimony trees. The Robinson-Foulds (RF) [(Robinson and Foulds, 1981)](http://linkinghub.elsevier.com/retrieve/pii/0025556481900432)
and Branch Score distances (BSD) [(Kuhner and Felsenstein, 1994)](https://academic.oup.com/mbe/article/11/3/459/1104326) were used to compare the input gene tree and
the estimated ML trees respect to topology and branch lengths, respectively. All RF scores were always zero,
while the BSD were always minimal (mean = 0.0555, standard deviation = 0.0175), suggesting that the alignment
simulation is correct.

In the input mode used for this test, the anchor tip is used to re-root the tree, and then used by indelible-ngsphy
to generate the locus alignment. This process involves the generation of a zero-branch-length between the anchor tip
and what is considered the root node by indelible. To show that this re-rooting process was not leading to any error
and that the generated anchor sequence is identical to the one defined by the user as anchor, we measured the p-distance
between them. In all cases this distance was zero.


# Execution
Script to run this test is under under [`ngsphy/manuscript/supp.material/scripts/supp.test1.sh`](https://github.com/merlyescalona/ngsphy/blob/master/manuscript/supp.material/scripts/supp.test1.sh)

To run this test you need the following files:
- NGSphy settings file: [`ngsphy/data/settings/ngsphy.settings.supp.test1.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test1.txt)
- INDELible control file: [`ngsphy/data/indelible/control.supp.test1.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/indelible/control.supp.test1.txt)
- Tree file: [`ngsphy/data/trees/supp.test1.tree`](https://github.com/merlyescalona/ngsphy/blob/master/data/trees/supp.test1.tree)
- Anchor sequence file: [`ngsphy/data/sequences/anchor.supp.test1.fasta.tar.gz`](https://github.com/merlyescalona/ngsphy/blob/master/data/sequences/anchor.supp.test1.fasta.tar.gz)

Following the script file, first we have to state:

1. Where the NGSphy repository is located
2. Where will the output be written
3. The name of the output folder
4. A random seed number

```bash
################################################################################
# PATHS
################################################################################
ngsphyPATH="$HOME/git/ngsphy/"
CURRENT_DIR="$(pwd)"
CASE_NAME="test1"
MYRANDOMNUM=50426717
```

Then, data is organized, output folders are created and data is copied from the repository
to the corresponding output folders.

```bash
################################################################################
# Data organization
################################################################################
echo "Creating test folder"
mkdir -p    ${CURRENT_DIR}/${CASE_NAME}/files/ \
            ${CURRENT_DIR}/${CASE_NAME}/output/ \
            $CURRENT_DIR/${CASE_NAME}/img

echo "Gathering all the data in a single folder"
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test1.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/indelible/control.supp.test1.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/trees/supp.test1.tree ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/sequences/anchor.supp.test1.fasta.tar.gz ${CURRENT_DIR}/${CASE_NAME}/files/
echo "Unzipping sequence file"
cd ${CURRENT_DIR}/${CASE_NAME}/files/
tar -xzf ${CURRENT_DIR}/${CASE_NAME}/files/anchor.supp.test1.fasta.tar.gz
echo "Moving to the working directory"
cd ${CURRENT_DIR}/${CASE_NAME}
```

Later, assuming NGSphy and its dependencies are properly installed, we calle for 100 NGSphy replicates:

```bash
################################################################################
# 1. NGSphy - input mode 3
################################################################################
for item in $(seq 1 100); do
    echo "Running NGSphy replicate $item"
    { time ngsphy -s files/ngsphy.settings.supp.test1.txt \
         &> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.all.output \
    ;} 2>> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.timings
done
```

Afterwards, we call [raxml-ng](https://github.com/amkozlov/raxml-ng), for each of the generated replicate alignments:

```bash
################################################################################
# 2. raxml-ng
################################################################################
for item in $(find ${CURRENT_DIR}/${CASE_NAME}/output/ -mindepth 3 -maxdepth 3 -type d | grep alignments); do
    echo "Running raxml-ng for replicate $item"
    { time raxml-ng --all \
        --msa $item/ngsphydata_1_TRUE.fasta \
        --model JC \
        --seed $MYRANDOMNUM \
        &> ${CURRENT_DIR}/${CASE_NAME}/files/raxml-ng.all.output \
    ;} 2>> ${CURRENT_DIR}/${CASE_NAME}/files/raxml-ng.timing
done
```

We generate 2 files with the paths for the ML trees from raxml-ng, and for the rerooted trees generated in NGSphy. This is to be able to plot all the results.
```bash
################################################################################
# Files for R scripts
################################################################################
find ${CURRENT_DIR}/${CASE_NAME}/output/ -mindepth 3 -type f | grep bestTree | sort > ${CURRENT_DIR}/${CASE_NAME}/files/best.tree.files
find ${CURRENT_DIR}/${CASE_NAME}/output/ -mindepth 3 -type f | grep ngsphy.tree  | sort > ${CURRENT_DIR}/${CASE_NAME}/files/rerooted.trees.files
cd ${CURRENT_DIR}/${CASE_NAME}/
```

Finally, we may plot the results using this R script:

```R
library(ape)
library(ggplot2)
library(phangorn)
library(reshape2)
###############################################################################
bestTreeFilelistName="files/best.tree.files"
rerootedTreeFilelistName="files/rerooted.trees.files"
originalTreeFilename="files/supp.test1.tree"
treefilelist=read.table(bestTreeFilelistName, colClasses="character")
rerootedtreelist=read.table(rerootedTreeFilelistName, colClasses="character")
colnames(treefilelist)="filename"
colnames(rerootedtreelist)="filename"

original=read.tree(originalTreeFilename)
treefilelist$filename=sort(treefilelist$filename)
treefilelist$RF=rep(0,nrow(treefilelist))
treefilelist$KF=rep(0,nrow(treefilelist))
treefilelist$AnchorDistToRef=rep(0,nrow(treefilelist))
treelist=c()
for(index in 1:length(treefilelist$filename)){
    tree=read.tree(treefilelist[index,]$filename)
    treefilelist[index, ]$RF=RF.dist(original,tree)
    treefilelist[index, ]$KF=KF.dist(original,tree)
}
png("img/rf.kf.AnchorDistToRef.png", height=400, width=800)
ggplot(treefilelist, aes(x=RF)) + geom_histogram(bins=2, fill="steelblue") + theme_classic() +
    theme(
        text = element_text(size=20),
        panel.grid.major.x=element_line(color="grey20",linetype="dotted", size=.3),
        panel.grid.major.y=element_line(color="grey20",linetype="dotted", size=.3)) +
    xlab("Robinson Foulds distance") +
    ylab("Count")

m=melt(treefilelist[,c(1,3,2,4)])
ggplot(m,aes(x=variable, y=value,fill=variable)) +
  theme_classic() +
  geom_violin() +
  geom_boxplot(width=0.1) +
  theme(legend.position="none",
        panel.grid.major.x=element_line(color="grey60",linetype="dotted", size=.3),
        panel.grid.major.y=element_line(color="grey60",linetype="dotted", size=.3),
        panel.grid.minor.y=element_line(color="grey60",linetype="dotted", size=.3),
        axis.line.x = element_line(color="grey60"),
        axis.line.y = element_line(color="grey60")
        ) +
  scale_x_discrete(labels=c("Branch Score","Robinson Foulds","P-distance (Anchor given vs. simulated)")) +
  xlab("Distances") + ylab("Values")
dev.off()
```

Which will give us the following plot:

![](img/rf.kf.AnchorDistToRef.png)

# References
- Jukes, T.H. and Cantor, C.R. (1969) Evolution of Protein Molecules. In, Mammalian Protein Metabolism., pp. 21–132.
- Kuhner, M.K. and Felsenstein, J. (1994) A simulation comparison of phylogeny algorithms under equal and unequal evolutionary rates. Mol. Biol. Evol., 11, 459–468.
- Li, H. and Durbin, R. (2009) Fast and accurate short read alignment with Burrows-Wheeler transform. Bioinformatics, 25, 1754–1760.
- Mckenna, A. et al. (2010) The Genome Analysis Toolkit: A MapReduce framework for analyzing next-generation DNA sequencing data. Genome Research, 20, 1297–1303.
- Robinson, D.F. and Foulds,L.R. (1981) Comparison of phylogenetic trees. Math. Biosci., 53, 131–147.
- Van der Auwera, G.A. and Carneiro,M.O. (2013) From FastQ data to high‐confidence variant calls: the genome analysis toolkit best practices pipeline. Current protocols in Bioinformatics.
