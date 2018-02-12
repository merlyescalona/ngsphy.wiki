# Effect of the variation of depth of coverage on SNP recovery

One of the possible uses of NGSphy might be the optimization of depth of coverage
for a given purpose. In this case we designed a small experiment to visualize the
potential trade-off between NGS coverage and SNP discovery. In this case we used
NGSphy to simulate a single sequence alignment from a given gene-tree (Figure 1)
and from it we generated 100 NGS datasets at different depths of coverage.

![Use case test tree](img/usecase.test.tree.png)

*Figure 1: Gene-tree used for the use case simulation. It represents four species with two individuals per species. Numbers above the branches represent branch lengths, in expected number of substitutions.*

The sequence alignments were simulated under a JC69 substitution model [(Jukes and Cantor, 1969)](https://www.sciencedirect.com/science/article/pii/B9781483232119500097), with equal base
frequencies and a length of 10.000 bp. The Illumina runs generated 150 bp paired-end
reads for all individuals at a coverage of 2X, 10X, 50X, 100X and 200X (100 replicates
for each level). The detailed settings are shown in Table 1.

*Table 1: NGSphy settings parameters. <coverage> varies for 2, 10, 20, 100 and 200x.*


| **Block**     | **Option**                | **Value**                     |
|-----------------|-------------------------|-------------------------------|
| general       | path                      | `./output/<coverage>`         |
|               | output_folder_path        | `NGSphy_test2_<coverage>`     |
|               | ploidy                    | 1                             |
| data          | inputmode                 | 1                             |
|               | gene_tree_file            | `files/supp.test2.tree`       |
|               | indelible_control_file    | `files/control.supp.test2.txt`|
| coverage      | experiment                | `<coverage>`                  |
| ngs-reads-art | fcov                      | true                          |
|               | l                         | 150                           |
|               | m                         | 250                           |
|               | p                         | true                          |
|               | q                         | true                          |
|               | s                         | 50                            |
|               | ss                        | HS25                          |
| execution     | environment               | bash                          |
|               | runART                    | on                            |
|               | threads                   | 2                             |


Mapping was carried out using the MEM algorithm of [BWA](http://bio-bwa.sourceforge.net/) Version 0.7.7-r441 [(Li and Durbin, 2009)](http://dx.doi.org/10.1093/bioinformatics/btp324),
against a randomly chosen reference (sequence `1_0_2` in all cases). Following a
standardized best-practices pipeline [(Van der Auwera and Carneiro, 2013)](http://onlinelibrary.wiley.com/doi/10.1002/0471250953.bi1110s43/full) mapped reads
from all replicates were independently processed, performing local realignment around
indels and removing PCR duplicates. Variant calling was made with GATK [(Mckenna et al., 2010)](http://genome.cshlp.org/content/20/9/1297.short),
using the single-sample variant-calling joint-genotyping framework using the HaplotypeCaller
and GenotypeVCF modules. SNP calls from each replicate were compared to the true variant
sites, showing that SNP recovery increased very rapidly until 10X, when almost all true
variants were called (Figure 2).

![](img/usecase.test.snps.png)

*Figure 2: Called variants and true positives (mean and Q1/Q3) at different depths of coverage. The true number of SNPs is 386. At 100x and 200x only 1 site (average) is not recovered.*

# Execution


The script use to carry out this test can be found under [`ngsphy/manuscript/supp.material/scripts/supp.test2.sh`](https://www.github.com/merlyescalona/ngsphy/manuscript/supp.material/scripts.).

To run this test you need the following files:
- NGSphy settings file (2x): [`ngsphy/data/settings/ngsphy.settings.supp.test2.2x.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test2.2x.txt)
- NGSphy settings file (10x): [`ngsphy/data/settings/ngsphy.settings.supp.test2.10x.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test2.10x.txt)
- NGSphy settings file (20x): [`ngsphy/data/settings/ngsphy.settings.supp.test2.20x.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test2.20x.txt)
- NGSphy settings file (100x): [`ngsphy/data/settings/ngsphy.settings.supp.test2.100x.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test2.100x.txt)
- NGSphy settings file (200x): [`ngsphy/data/settings/ngsphy.settings.supp.test2.200x.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test2.200x.txt)
- NGSphy settings file (200x - read counts): [`ngsphy/data/settings/ngsphy.settings.supp.test2.200x.rc.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/settings/ngsphy.settings.supp.test2.200x.rc.txt)
- INDELible control file: [`ngsphy/data/indelible/control.supp.test2.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/indelible/control.supp.test2.txt)
- Tree file: [`ngsphy/data/trees/supp.test2.tree`](https://github.com/merlyescalona/ngsphy/blob/master/data/trees/supp.test2.tree)
- Referene allele file for read counts: [`ngsphy/data/reference_alleles/my_reference_allele_file.test2.txt`](https://github.com/merlyescalona/ngsphy/blob/master/data/reference_alleles/my_reference_allele_file.test2.txt)

To execute this script it is required to have installed:
 - [bwa](http://bio-bwa.sourceforge.net/)
 - [GATK](https://software.broadinstitute.org/gatk/download/)
 - [SAMtools](http://samtools.sourceforge.net/)
 - [Picard](https://broadinstitute.github.io/picard/)

Following the script file, first we have to state:

1. Where the NGSphy repository is located
2. Where will the output be written
3. The name of the output folder
4. A random seed number
5. Paths for GATK and PICAR jar packages
6. Coverage levels

```bash
################################################################################kjkj
# PATHS
################################################################################
ngsphyPATH="$HOME/git/ngsphy/"
CURRENT_DIR="$(pwd)"
CASE_NAME="test2"
MYRANDOMNUM=50426717
GATK="$HOME/apps/gatk/3.8-0-ge9d806836/GenomeAnalysisTK.jar"
PICARD="$HOME/apps/picard/picard.jar"
referenceFile="$CURRENT_DIR/${CASE_NAME}/reference/reference.fasta"
coverages=( "2x" "10x" "20x" "100x" "200x")
```

Afterwards, we organize the data to run the simulation and the analysis, copying
the setting files, reference sequence and the reference allele file into the
analysis folder.


```bash
################################################################################
# Data organization
################################################################################
echo "Creating test folder"
mkdir -p    ${CURRENT_DIR}/${CASE_NAME}/files/ \
            ${CURRENT_DIR}/${CASE_NAME}/output/ ${CURRENT_DIR}/${CASE_NAME}/src/ \
            $CURRENT_DIR/${CASE_NAME}/reference $CURRENT_DIR/${CASE_NAME}/img

echo "Gathering all the data in a single folder"
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test2.2x.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test2.10x.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test2.20x.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test2.100x.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test2.200x.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/settings/ngsphy.settings.supp.test2.200x.rc.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/indelible/control.supp.test2.txt ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/trees/supp.test2.tree ${CURRENT_DIR}/${CASE_NAME}/files/
cp ${ngsphyPATH}/data/reference_alleles/my_reference_allele_file.test2.txt ${CURRENT_DIR}/${CASE_NAME}/files/
echo "Moving to the working directory"
cd ${CURRENT_DIR}/${CASE_NAME}
```

In order to be able to make the variant calling analysis, we will need to extract
the true variants from the dataset, and we do that using NGSphy with the NGS read counts:


```bash
################################################################################
# 1. NGSphy read counts - For true Variants
################################################################################
ngsphy -s files/ngsphy.settings.supp.test2.200x.rc.txt
```

We then select the sequence with the label `1_0_0`, and put it into a separate file,
this will be the reference sequence.


```bash
################################################################################
# 2. Reference selection
################################################################################
cat ${CURRENT_DIR}/${CASE_NAME}/NGSphy_test2_200x_RC/alignments/1/ngsphydata_1_TRUE.fasta | grep -a1 "1_0_0" | tail -2 | tr -d " "  > ${CURRENT_DIR}/${CASE_NAME}/reference/reference.fasta
cp ${CURRENT_DIR}/${CASE_NAME}/NGSphy_test2_200x_RC/reads/no_error/REPLICATE_1/ngsphydata_1_1_NOERROR.vcf ${CURRENT_DIR}/${CASE_NAME}/files/true.vcf
```

Then we run 100 replicates of NGSphy with the different coverage levels, each:


```bash
################################################################################
# 3. Running NGSphy
################################################################################
echo "Running NGSphy - 100 replicates - Coverage 2x"
for replicate in $(seq 1 100); do { time ngsphy -s ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.settings.supp.test2.2x.txt &> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.2x.output; } 2>> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.2x.timings; done
echo "Running NGSphy - 100 replicates - Coverage 10x"
for replicate in $(seq 1 100); do { time ngsphy -s ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.settings.supp.test2.10x.txt &> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.10x.output; } 2>> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.10x.timings; done
echo "Running NGSphy - 100 replicates - Coverage 20x"
for replicate in $(seq 1 100); do { time ngsphy -s ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.settings.supp.test2.20x.txt &> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.20x.output; } 2>> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.20x.timings; done
echo "Running NGSphy - 100 replicates - Coverage 100x"
for replicate in $(seq 1 100); do { time ngsphy -s ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.settings.supp.test2.100x.txt &> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.100x.output; } 2>> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.100x.timings; done
echo "Running NGSphy - 100 replicates - Coverage 200x"
for replicate in $(seq 1 100); do { time ngsphy -s ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.settings.supp.test2.200x.txt &> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.200x.output; } 2>> ${CURRENT_DIR}/${CASE_NAME}/files/ngsphy.200x.timings; done
```

We index the reference with `bwa`,`samtools` and `Picard`:

```bash
################################################################################
# 4. Indexing reference
################################################################################
bwa index $referenceFile
samtools faidx $referenceFile
java -jar -Xmx4G $PICARD CreateSequenceDictionary REFERENCE=$referenceFile OUTPUT="$CURRENT_DIR/${CASE_NAME}/reference/reference.dict"
```

Then, map all the datasets to the selected reference:

```bash
################################################################################
# 5. Mapping
################################################################################
# Organizational purposes
for coverageLevel in ${coverages[*]}; do
    mkdir -p $CURRENT_DIR/${CASE_NAME}/mappings/$coverageLevel
done
for ngsphyoutput in $(find ${CURRENT_DIR}/${CASE_NAME}/output -mindepth 1 -maxdepth 1 -type d); do
    coverageFolder=$(basename ${ngsphyoutput})
    for ngsphyreplicate in $(ls ${ngsphyoutput}| sort); do
        numInds=$(cat ${ngsphyoutput}/${ngsphyreplicate}/ind_labels/${SIMPHY_PROJECT_NAME}.1.individuals.csv | wc -l)
        let numInds=numInds-2 # This file has a header
        mkdir -p "$CURRENT_DIR/${CASE_NAME}/mappings/${coverageFolder}/${ngsphyreplicate}/"
        for ind in $(seq 0 $numInds); do
            echo "$ngsphyreplicate/$ind"
            infile="${ngsphyoutput}/$ngsphyreplicate/reads/REPLICATE_1/LOCUS_1/${SIMPHY_PROJECT_NAME}_1_1_data_${ind}_"
            outfile="$CURRENT_DIR/${CASE_NAME}/mappings/${coverageFolder}/${ngsphyreplicate}/${ngsphyreplicate}_${ind}.sam"
            RGID="${ngsphyreplicate}-I${ind}"
            machine="HiSeq2500"
            echo "bwa mem -M -t 4 -R \"@RG\tID:${RGID}\tSM:${RGID}\tPL:Illumina\tLB:${RGID}\tPU:${machine}\" ${referenceFile} ${infile}R1.fq ${infile}R2.fq > $outfile"  >> ${CURRENT_DIR}/${CASE_NAME}/src/mappings.sh
        done
    done
done
bash $CURRENT_DIR/${CASE_NAME}/src/mappings.sh
```

Later, sort and covert into BAM files:


```bash
################################################################################
# 6. Sorting + bamming
################################################################################
for samFile in $(find ${CURRENT_DIR}/${CASE_NAME}/mappings -type f | grep sam$); do
    echo $samFile
    outputDIR=$(dirname $samFile)
    outputFILE="$(basename $samFile .sam).sorted.bam"
    echo "samtools view -bSh $samFile | samtools sort - -f $outputDIR/${outputFILE} -@ 4" >> $CURRENT_DIR/${CASE_NAME}/src/bamming.sh
    echo "samtools index $outputDIR/$outputFILE" >> $CURRENT_DIR/${CASE_NAME}/src/bamming.sh
    echo "rm $samFile"  >> $CURRENT_DIR/${CASE_NAME}/src/bamming.sh
done
bash $CURRENT_DIR/${CASE_NAME}/src/bamming.sh
```

```bash
################################################################################
# 7. Mark Duplicates
################################################################################
summaryFile="$CURRENT_DIR/${CASE_NAME}/files/duplicates.summary.txt"
for bamFile in $(find ${CURRENT_DIR}/${CASE_NAME}/mappings -type f | grep sorted.bam$); do
    coverageFolder=$(basename $(dirname $(dirname $bamFile)))
    outputDIR=$(dirname $bamFile)
    values=($(basename $bamFile | tr "_" " " | tr "." " " ))
    indID=${values[-4]}
    repID=1
    if [[ ${#values} -eq 6 ]]; then
        repID=${values[-3]}
    fi
    dedupOutput="$outputDIR/$(basename $bamFile .sorted.bam).dedup.bam"
    metricsOutput="$outputDIR/$(basename $bamFile .sorted.bam).metrics.txt"
    histogramOutput="$outputDIR/$(basename $bamFile .sorted.bam).histogram.txt"
    echo "picard MarkDuplicates I=$bamFile O=$dedupOutput M=$metricsOutput"
    java -jar -Xmx4G $HOME/apps/picard/picard.jar MarkDuplicates INPUT=$bamFile OUTPUT=$dedupOutput METRICS_FILE=$metricsOutput

    header=$(head -7 $metricsOutput | tail -n+7)
    summaryInfo=$(head -8 $metricsOutput | tail -n+8)
    if [[ ! -f $summaryFile ]]; then
        echo -e "COVERAGE\tREPLICATE\tINDIVIDUAL_ID\tNUM_MAPPED_READS_SAMTOOLS\tNUM_RECORDS_SAMTOOLS\tNUM_N_READS\t$header" > $summaryFile
    fi
    numReads=$(samtools view -c $bamFile)
    numRecords=$(samtools view $bamFile | wc -l)
    numMappedReads=$(samtools view -F 0x4 $bamFile | cut -f 1 | sort | uniq | wc -l)
    echo -e "$coverageFolder\t$repID\t$indID\t$numMappedReads\t$numRecords\t$numReads\t$summaryInfo" >> $summaryFile
    tail -n+11 $metricsOutput > $histogramOutput
    samtools index $dedupOutput
done
```



```bash
################################################################################
# 8. INDEL REALIGNMENT
################################################################################
for bamFile in $(find ${CURRENT_DIR}/${CASE_NAME}/mappings -type f | grep dedup.bam$| tail -n+1700); do
    echo "$bamFile"
    outputDIR=$(dirname $bamFile)
    mkdir -p $outputDIR/target/
    targetOutput="$outputDIR/target/$(basename $bamFile .dedup.bam).target.intervals.list"
    realignedBam="$outputDIR/$(basename $bamFile .dedup.bam).realigned.bam"
    java -jar -Xmx4g $GATK \
        -T RealignerTargetCreator \
        -R $referenceFile \
        -I $bamFile \
        -o $targetOutput

    java -jar -Xmx4g $GATK \
        -T IndelRealigner \
        -R $referenceFile \
        -I $bamFile \
        -targetIntervals $targetOutput \
        -o $realignedBam
    samtools index $realignedBam
done
```

```bash
################################################################################
# 9. GATK - single call joint genotyping
################################################################################
for bamFile in $(find ${CURRENT_DIR}/${CASE_NAME}/mappings -type f | grep realigned.bam$); do
    echo "$bamFile"
    outputDIR=$(dirname $bamFile)
    mkdir -p $outputDIR/vcf-singlevc-joint-gt/
    OUTPUTVCF="$outputDIR/vcf-singlevc-joint-gt/$(basename $bamFile .realigned.bam).g.vcf"
    { time java -jar -Xmx4g $GATK \
        -T HaplotypeCaller \
        -R $referenceFile \
        -I $bamFile \
        -ERC GVCF \
        -o $OUTPUTVCF;  } 2>> ${CURRENT_DIR}/${CASE_NAME}/files/time.gatk.HaplotypeCaller.g.vcf.txt
done
```

```bash
for coverageLevel in ${coverages[*]}; do
    coverageFolder="${CURRENT_DIR}/${CASE_NAME}/mappings/$coverageLevel"
    for replicate in $(ls $coverageFolder); do
        individuals=""
        replicateFolder="${CURRENT_DIR}/${CASE_NAME}/mappings/$coverageLevel/$replicate"
        for indFile in $(find ${CURRENT_DIR}/${CASE_NAME}/mappings/$coverageLevel/$replicate -type f | grep .g.vcf$); do
            individuals+=" -V $indFile"
        done
        OUTPUTVCF="$replicateFolder/vcf-singlevc-joint-gt/$replicate.vcf"
        { time java -jar -Xmx4g $GATK \
            -T GenotypeGVCFs \
            -R $referenceFile \
            $individuals \
            -o $OUTPUTVCF ;} 2>> ${CURRENT_DIR}/${CASE_NAME}/files/time.gatk.genotypeGVCF.txt
    done
done
```

```bash
################################################################################
# 10 - Count discovered variants
################################################################################
mkdir ${CURRENT_DIR}/${CASE_NAME}/varsites/
numVariantsSummary="${CURRENT_DIR}/${CASE_NAME}/files/numvariants.summary.txt"
echo -e "COVERAGE\tREPLICATE\tNUM_VARIANTS" >  ${CURRENT_DIR}/${CASE_NAME}/files/numvariants.summary.txt
for coverageLevel in ${coverages[*]}; do
    for vcffile in $(find ${CURRENT_DIR}/${CASE_NAME}/mappings/$coverageLevel -name "*.vcf"| grep -v g.vcf | grep vcf-singlevc-joint-gt); do
        base=$(basename $vcffile)
        repID=$(echo $base |tr "_" " " | tr "." " " | awk '{print $4}' )
        if [[ repID -eq "vcf" ]]; then
            repID=1
        fi
        numVariants=$(cat $vcffile | grep -v "^#" |wc -l)
        mkdir -p ${CURRENT_DIR}/${CASE_NAME}/varsites/$coverageLevel/
        cat $vcffile | grep -v "^#" | awk '{print $2}'  >  ${CURRENT_DIR}/${CASE_NAME}/varsites/$coverageLevel/${base}.varsites
        echo -e "$coverageLevel\t$repID\t$numVariants" >> $numVariantsSummary
    done
done
```

```bash
################################################################################
# 11. get information per coverage on the varibale sites
################################################################################
for coverageLevel in ${coverages[*]}; do
    find ${CURRENT_DIR}/${CASE_NAME}/varsites/$coverageLevel -name "*.varsites" > ${CURRENT_DIR}/${CASE_NAME}/files/varsites.$coverageLevel.files
done
```






# References
- Jukes, T.H. and Cantor, C.R. (1969) Evolution of Protein Molecules. In, Mammalian Protein Metabolism., pp. 21–132.
- Li, H. and Durbin, R. (2009) Fast and accurate short read alignment with Burrows-Wheeler transform. Bioinformatics, 25, 1754–1760.
- Mckenna, A. et al. (2010) The Genome Analysis Toolkit: A MapReduce framework for analyzing next-generation DNA sequencing data. Genome Research, 20, 1297–1303.
- Van der Auwera, G.A. and Carneiro,M.O. (2013) From FastQ data to high‐confidence variant calls: the genome analysis toolkit best practices pipeline. Current protocols in Bioinformatics.
