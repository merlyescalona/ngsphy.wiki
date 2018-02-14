NGSphy is designed to simulate reads (or read counts) from alignments originated from single gene trees or gene-tree distributions (originated from species-tree distributions). It is designed to read directly from [SimPhy](http://github.com/adamallo/SimPhy) (a simulator of gene family evolution) in the case of gene-tree distributions, but it can also be fed with gene trees directly. These trees can contain orthologs, paralogs and xenologs. Alignments are simulated using [INDELible](http://abacus.gene.ucl.ac.uk/software/indelible/)  and can represent multiple haploid and/or diploid individuals per species. Then, either Illumina reads (using [ART](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm)) or read counts are simulated for each individual, with the depth of coverage allowed to vary between species, individuals and loci. This flexibility allows for the simulation of both off-target (captured but not targeted) and uncaptured (targeted but not captured) loci.

You will need a NGSphy settings file and the required files according to the input mode selected (see bellow).
- Examples of setting files can be found  [here](https://github.com/merlyescalona/ngsphy/tree/master/data/settings).
- For installation please go [here](https://github.com/merlyescalona/ngsphy/wiki/Manual#4-installation)
- For a detailed explanations please search in the [full manual](https://github.com/merlyescalona/ngsphy/wiki/Manual).
- In the [Wiki](https://github.com/merlyescalona/ngsphy/wiki/) you can you can find tutorials for each of the possible input modes.
- Validation and use cases experiments are included here [Validation test](https://github.com/merlyescalona/ngsphy/wiki/Validation-test) and here [Use case test](https://github.com/merlyescalona/ngsphy/wiki/Use-case-test).

# 1. Input/output files

## 1.1. Input

[Single gene-tree scenario]
- [NGSPhy settings file](Manual#6-the-settings-file)
- [INDELible control file](Manual#626-indelible-control-file---ngsphy-version)
- [Newick file](http://evolution.genetics.washington.edu/phylip/newicktree.html) with single gene tree
- ancestral sequence file ([FASTA](https://en.wikipedia.org/wiki/FASTA_format)) (optional)
- [reference allele file](Manual#651-reference-allele-file-optional) (optional)

[Species-tree scenario]
- [NGSPhy settings file](Manual#6-the-settings-file)
- [SimPhy output](http://github.com/adamallo/SimPhy)
- [reference allele file](Manual#651-reference-allele-file-optional) (optional)

## 1.2. Key output files
- NGS reads
    - [FASTQ](https://en.wikipedia.org/wiki/FASTQ_format)
    - [ALN](http://meme-suite.org/doc/clustalw-format.html)
    - [BAM](https://samtools.github.io/hts-specs/)
- read counts
    - [VCF](https://samtools.github.io/hts-specs/)
- sequence alignments
    - [FASTA](https://en.wikipedia.org/wiki/FASTA_format)

## 1.3 Run information files
- coverage variation
    - [CSV](https://en.wikipedia.org/wiki/Comma-separated_values)
    - plain text
- log files
- bash scripts



# 2. Input modes

## 2.1. Single gene-tree scenarios:
- **inputmode 1**: allows you to generate DNA sequences from a single gene tree, generate haploid or diploid individuals (by random mating within the same species) and produce reads or read counts [[Tutorial 1](Tutorials-setting-examples#1-generating-read-counts-from-a-single-gene-tree)].


![inputmode 1](img/ngsphy.inputmode1.png)


- **inputmode 2**: allows you to simulate data from a single gene tree and a known ancestral sequence. DNA sequences are evolved from the ancestral sequence under the specified gene-tree,  haploid or diploid individuals and reads or read counts  generated [[Tutorial 2](Tutorials-setting-examples#2-generating-illumina-reads-from-a-single-gene-tree-using-an-ancestral-sequence)].


![inputmode 2](img/ngsphy.inputmode2.png)


- **inputmode 3**: allows you to simulate reads/read counts from a single gene tree and a known anchor (tip) sequence. Tree is re-rooted in the anchor sequence before the simulation of DNA sequences [[Tutorial 3](Tutorials-setting-examples#3-generating-read-counts-from-a-single-gene-tree-using-an-anchor-sequence)].


![inputmode 3](img/ngsphy.inputmode3.png)


## 2.2. Gene-tree/Species-tree distributions

- **inputmode 4**: this mode uses the output from [SimPhy](http://github.com/adamallo/SimPhy) to generate reads or reads counts. SimPhy generates distributions of gene trees and species trees under some desired conditions. Each species tree is here considered a replicate. Given replicates with the same number of tips for all the gene trees, within NGSphy you can then filter the species tree replicates if the contained gene trees do not match your requirements for downstream analyses (eg. number of gene-tree tips per species and your (even) requirement if you want to simulate diploids) [[Tutorial 4](Tutorials-setting-examples#4-generating-illumina-reads-from-gene-tree-distribution)].

![inputmode 4](img/ngsphy.inputmode4.png)


# 3. NGS coverage heterogeneity

NGSphy can introduce coverage heterogeneity at three different levels: experiment, individual and locus-wide, according to to user-defined statistical distributions, One can also try to mimic the variation in coverage expected for targeted sequencing, including off-target loci, non-captured loci and taxon-specific effects (more details on [Manual - Section 6.3](Manual#63-coverage-block)). These parameters can be used to recreate different experimental situations:

- **NGS run effects:** where we expect to obtain different coverages for different runs (replicates), and  variation of coverage across individuals and across loci. within single runs.
*[Available for all input/simulation modes]*

- **Targeted sequencing:** where some target loci are not captured (non-capture loci), some are captured with different coverage but were not targeted (off-target loci).
*[Only possible for input mode 4 (gene tree distributions (SimPhy data))]*

- **Taxon-specific effects:** they can be used, for example, to emulate a decay in coverage related to the phylogenetic distance of the species of interest to the reference sequence used to build the target/capture probes.
*[Available for all input/simulation modes]*

# 4. Usage

NGSphy does not have a Graphical User Interface (GUI) and works on the Linux/Mac command line in a non-interactive fashion.

```
usage: ngsphy  [-s <settings_file_path>]
               [-l <log_level>] [-v] [-h]
```

- Optional arguments:
    - `-s <settings_file_path>, --settings <settings_file_path>`:
        - Path to the settings file. This is optional, by default NGSphy looks for a `settings.txt` file in the current working directory. You can also specify a particular settings file with:
        ```
        ngsphy -s my_settings.txt
        ```
    - `-l <log_level>, --log <log_level>`: Specified hierarchical log levels that will be shown through the standard output. A detailed log will be stored in a separate file. Possible values:
        - `DEBUG`: shows very detailed information of the program's process.
        - `INFO` (default): shows only information about the state of the program.
        - `WARNING`: shows only system warnings.
        - `ERROR`: shows only execution errors.

- Information arguments:
    - `-v, --version`: Show program's version number and exit.
    - `-h, --help`: Show help message and exit.
