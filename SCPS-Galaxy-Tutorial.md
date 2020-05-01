# Welcome to Southern Cross Plant Science Galaxy Tutorial wiki

## Public Resources
Learn about Galaxy from these public resources.
* [Galaxy 101 at Melbourne Bioinformatics](https://www.melbournebioinformatics.org.au/tutorials/tutorials/galaxy_101/galaxy_101/)

* [Learn Galaxy](https://galaxyproject.org/learn/) (from Galaxy Project)

## Introduction to SCPS Galaxy

.. is a specialized deployment of Galaxy with tools and datasets specific to the needs of Southern Cross Plant Science research center.

**SCPS Galaxy home page**

![SCPS Galaxy](https://cloudstor.aarnet.edu.au/plus/s/h8LQ0BZsDguO37S/download)

Main tools: consist of tools for analyses that are commonly used in SCPS (e.g. primer design and validation, enrichment analysis, sequence database search), and can access internally maintained information (e.g. pre-published genomes, custom annotations) and servers (e.g Decypher, with SCPS databases installed).

**SCPS Galaxy main tools**

![SCPS Galaxy main tools](https://cloudstor.aarnet.edu.au/plus/s/6QpjJqILIcqYEUM/download)

**Genomics tools**: is a collection of utilities to search and retrieve information/data from SCPS focus genomes. For a genome of interest, you can:
1. view genome-wide annotation (if done already) of genomes
2. get the annotation of subset list of gene IDs of interest
3. from a list of gene IDs, retrieve the nucleotide or protein sequences
4. find genes of your interest via a free-text search

![SCPS Galaxy genomics tools](https://cloudstor.aarnet.edu.au/plus/s/eMCgY4Uucgqz5Bb/download)

The **proteomics tool**s capture a published methodology for proteomics analyses using Open-source tools. 3 main steps are implemented:
1. convert raw machine outputs (wiff scans) to interchangeable data formats (mzXML, mzML, mgf), using [MSConvert](http://proteowizard.sourceforge.net/tools/msconvert.html).
2. first pass identification of peptides and proteins using a known database, using [MSFragger](https://msfragger.nesvilab.org/).
3. statistical refinement of the first-pass identification, ultimately leading to the final identified sets of proteins/peptides and the respective spectral counts, using [Philosopher](https://philosopher.nesvilab.org/).
Proteomics analyses could be done per-sample, or as a multisample batch process using [FragPipe](http://fragpipe.nesvilab.org/).
The output from (3) could be further analysed using the MS-Windows-based [Skyline](https://skyline.ms/project/home/software/Skyline/begin.view) suite.

![SCPS Galaxy proteomics tools](https://cloudstor.aarnet.edu.au/plus/s/9j97kdoopcKmEYK/download)

**SSR Discovery** implements a published [SSR discovery](http://net.imbe.fr/~emeglecz/qdd.html) pipeline, useful in many genetics applications.


**Click on each tool to see the Menu of each tool, and be acquainted with the needed input data, the adjustable parameters, the databases available (if required) for each tool**



## USE CASES
Activity: You wish to find candidate genes for *flowering* in macadamia, and design gene-based primers for these genes.

Tools:
 
(1) Find-gene-by-terms , (2) Get FASTA sequences by ID/ID-region, (3) Primer3_BASIC, (4) primersearch_EMBOSS

Step-by-step:
1. click on tools pane -> [Find-gene-by-terms]. 
2. On the menu pane, select [Macadamia HAES 741 ...] from the "Which genome do you wish to search?" dropdown (it's pre-selected already anyway).
3. On the menu pane "Search term" area, type "flowering"

![Use case 1-1](https://cloudstor.aarnet.edu.au/plus/s/2Qfqfcn5HzRzuVy/download)


