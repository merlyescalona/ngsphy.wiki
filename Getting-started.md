NGSphy is designed to simulate reads (or read counts) from alignments originated from single gene trees or gene-tree distributions (originated from species-tree distributions). It is designed to read directly from [SimPhy](http://github.com/adamallo/SimPhy) (a simulator of gene family evolution) in the case of gene-tree distributions, but it can also be fed with gene trees directly. These trees can contain orthologs, paralogs and xenologs. Alignments are simulated using [INDELible](http://abacus.gene.ucl.ac.uk/software/indelible/)  and can represent multiple haploid and/or diploid individuals per species. Then, either Illumina reads (using [ART](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm)) or read counts are simulated for each individual, with the depth of coverage allowed to vary between species, individuals and loci. This flexibility allows for the simulation of both off-target (captured but not targeted) and uncaptured (targeted but not captured) loci.

You will need a NGSphy settings file and the required files according to the input mode selected (see bellow).
- Examples of setting files can be found  [here](https://github.com/merlyescalona/ngsphy/tree/master/data/settings).
- For installation please go [here](https://github.com/merlyescalona/ngsphy/wiki/Manual#4-installation)
- For a detailed explanations please search in the [full manual](https://github.com/merlyescalona/ngsphy/wiki/Manual).
- In the [Wiki](https://github.com/merlyescalona/ngsphy/wiki/) you can you can find tutorials for each of the possible input modes.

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

## 1.2. Output
- NGS reads (required for downstream analysis):
    - [FASTQ](https://en.wikipedia.org/wiki/FASTQ_format)
    - [ALN](http://meme-suite.org/doc/clustalw-format.html)
    - [BAM](https://samtools.github.io/hts-specs/)
- read counts (required for downstream analysis):
    - [VCF](https://samtools.github.io/hts-specs/)
- sequence alignments (required for downstream analysis):
    - [FASTA](https://en.wikipedia.org/wiki/FASTA_format)
- coverage variation (intermediate output):
    - [CSV](https://en.wikipedia.org/wiki/Comma-separated_values)
- log files (intermediate output)
- bash scripts (intermediate output)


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


# 3. Coverage heterogeneity

NGSphy allows to introduce coverage heterogeneity for three different kind of scenarios, following statistical distributions (more details on [Manual - Section 6.3](Manual#63-coverage-block)):
- **Experiment coverage:** allows to introduce expected coverage for each replicate, and the variation of coverage across individuals and across loci.
    - Available for all input/simulation modes.
- **Targeted sequencing parameters:** allow the user to emulate the variation in depth of coverage that can occur in a targeted-sequencing experiment. These parameters identify the on-target/off-target loci as well as the number of loci that may not be captured.
    - Only possible for input mode 4 - gene tree distributions (SimPhy data).
- **Taxon-specific effects:** allows the user to define of coverage variation for specific taxa. It can be used for example to emulate a decay in coverage, related to the phylogenetic distance of the a species to the reference species used to build the target-loci probes.
    - Available for all input/simulation modes.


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
