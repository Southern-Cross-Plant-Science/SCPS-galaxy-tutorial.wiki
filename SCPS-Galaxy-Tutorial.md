# Welcome to Southern Cross Plant Science Galaxy Tutorial wiki

## Public Resources
Learn about Galaxy and how to use it from these public resources.
* [Galaxy 101 at Melbourne Bioinformatics](https://www.melbournebioinformatics.org.au/tutorials/tutorials/galaxy_101/galaxy_101/)

* [Learn Galaxy](https://galaxyproject.org/learn/) (from Galaxy Project)

***

## Introduction to SCPS Galaxy

SCPS Galaxy is a specialized deployment of Galaxy with tools and datasets specific to the needs of Southern Cross Plant Science research center.

**SCPS Galaxy home page**  
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/scps_galaxy_home-2.png" width="750">
<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/K75sRXoZ9A7fOgG/download" width="750"> -->
<br/>
<br/>


Main tools: consist of tools for analyses that are commonly used in SCPS (e.g. primer design and validation, enrichment analysis, sequence database search), and can access internally maintained information (e.g. pre-published genomes, custom annotations) and servers (e.g. Decypher with SCPS databases installed, Linux file server).

**SCPS Galaxy main tools**  
<br/>

<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/RBw1YKJhu6uCOAd/download" width="200"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/scps_gxy_main_tools-2.png" width="200">
<br/>
<br/>

**Genomics tools** is a collection of utilities to search and retrieve information/data from SCPS focus genomes. For a genome of interest, you can:
1. find genes of your interest via a free-text search
2. get the annotation of subset list of gene IDs of interest
3. from a list of gene IDs, retrieve the nucleotide or protein sequences
4. from a genome region, get the ist of gene IDs and annotation, if available
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/eMCgY4Uucgqz5Bb/download" width="200"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/scps_gxy_genomics.png" width="200">
<br/>
<br/>

The **proteomics tools** is based on a published methodology [(Meyer 2019)](https://www.mdpi.com/2409-9279/2/1/8/htm) for proteomics analyses using Open-source tools. 3 main steps are implemented:  
1. convert raw machine outputs (wiff scans) to interchangeable data formats (mzXML, mzML, mgf), using [MSConvert](http://proteowizard.sourceforge.net/tools/msconvert.html).
2. first pass identification of peptides and proteins using a known database, using [MSFragger](https://msfragger.nesvilab.org/).
3. statistical refinement of the first-pass identification, ultimately leading to the final identified sets of proteins/peptides and the respective spectral counts, using [Philosopher](https://philosopher.nesvilab.org/).  

Proteomics analyses could be done per-sample, or as a multisample batch process using [FragPipe](http://fragpipe.nesvilab.org/).  
The output from (3) could be further analysed using the MS-Windows-based [Skyline](https://skyline.ms/project/home/software/Skyline/begin.view) suite.
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/scps_gxy_proteomics.png" width="200">
<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/9j97kdoopcKmEYK/download" width="200"> -->
<br/>
<br/>

**SSR Discovery** implements a published [SSR discovery](http://net.imbe.fr/~emeglecz/qdd.html) pipeline, useful in many genetics applications.  
<br/>


<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/scps_gxy_ssr_discov.png" width="200">
<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/jCRIraZYy5imE4X/download" width="200"> -->
<br/>
<br/>

## **GENERIC GALAXY USE**  
<br/>

A typical Galaxy session would be the following:  
1. Log-in (if not yet done). Request for an account if you have none yet.
2. Upload data(set) to analyse using [**Get Data -> Upload File**] from [**Tools**] pane.  
Inspect the uploaded data in the **History** pane by clicking on the data name or the *eye* icon.
3. Select the tool you wish to use in [**Tools**] pane.
4. Select the uploaded data set as input for your tool of choice (if needed) and the program parameters (if required).
5. Click **Execute**. Wait for the output of the tool in the **History** pane.  
<br/>

That's it!  
<br/>


## **EXPLORE THE TOOLS!**

Click on each tool to see the Menu of each tool, and be acquainted with the function of each tool, the needed input data, the adjustable parameters, the databases available (if required) for each tool.  
Each tool could be used on their own, or as part of an analysis workflow.  
The **NCBI Blast plus Blastn** interface tool is shown below as an example. It's fairly intuitive to use.  
<br/>

<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/S51WanwVbvfbRn2/download" width="750"> -->
<!-- <img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/scps_gxy_decypherTBP.png" width="750"> -->

<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy-tutorial/blob/master/scps_galaxy_ncbi_blastn.jpg" width="750">
<br/>
<br/>


***

## USE CASES
### Use case 1
You wish to find candidate genes for *flowering* in macadamia, and design gene-based primers for these genes.  

Tools:  
 
(1) Find-gene-by-terms , (2) Get FASTA sequences by ID/ID-region, (3) Primer3_BASIC, (4) primersearch_EMBOSS  

Step-by-step:  
1. click on tools pane -> [**Find-gene-by-terms**]. 
2. On the menu pane, select "*Macadamia HAES 741 ...*" from the "*Which genome do you wish to search?*" dropdown (it's pre-selected already anyway).
3. On the menu pane "*Search term*" area, type "*flowering*", then click "*Execute*". 
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/ccJSIKvFv8fQzLH/download" width="750">-->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/usecase1_findgene_2.png" width="750">
<br/>
<br/>


Galaxy will run the program and you can see in the history pane the progress of search. After it finishes running (the object in history pane turns **GREEN**). 
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/q1eMlmNWjjyHIrM/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/usecase1_findgene-finished.png" width="750">
<br/>
<br/>



You can click on the output object to view the content of the output.  
In this example you can see 19 genes annotated for flowering or are flowering-related.  
Clicking on the **name of the output** object gives a preview of the output in the history pane.  
Clicking on the **EYE icon** gives a full view of the output in the Main pane.
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/dyJIYzAtXZhXkvO/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/usecase1_findgene-viewOutput2.png" width="750">
<br/>
<br/>


There are several columns in this output. The relevant info you need to extract the nucleotide sequences is the GENE ID, which is **Column 5**. This info will be used in the next tool.  
*Note that the column where gene IDs are stored may vary from genome to genome*.

4. Click on the tool pane -> [**Get FASTA sequences by ID/ID-region**]. the main menu will ask which data input it needs in "*Select (gene)ID/region list*". Choose the output from the previous step (#2 in the history pane).  
Select Column: 5 for the gene ID column dropdown. NOTE: the genome region/gene list file SHOULD BE tabular data type!.  
In the "*Will you select a reference genome from your history or use a built-in genome database?*" area, select "*Use a built-in gene/peptide database*". **NOTE:** *this database is internally built at SCPS.*  
Choose "*M. integrifolia HAES 741 v3 transcripts*" in "*Select reference database*", then finally click "*Execute*"
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/fck0i9W6c9RKNL9/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/usecase1_getFasta2.png" width="750">
<br/>
<br/>




The tool will then extract the fasta sequences for each gene ID in column 5 and place it on the history pane as output.  After execution, you can view the output in main pane as before.
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/1opD7ul0RAhbFdF/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/usecase1_getFasta-output.png" width="750">
<br/>
<br/>


5. To find primers for ONE of the output sequences, we will use [**Primer3_BASIC**] tool.  
First, you need to copy one FASTA sequence first from the main pane view (select sequence + highlight, right-click Copy).  
Then use the [**Get Data -> Upload File**] tool, select "*Paste/Fetch data*", and paste your sequence to the area.  
You may wish to rename the file to something to remind you of this data (in the example, "*sequence1*").  
Click "*Start*" and "*Close*", the upload will continue.
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/DtrNn8SJYHztgQ5/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/blob/master/usecase1_primer3_upload.png" width="750">
<br/>
<br/>


Once the file is in history pane, click on [**Primer3_BASIC**], and select the uploaded sequence as input file.
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/WX55agzBmnQFi3J/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/usecase1_primer3_menu.png" width="750">
<br/>
<br/>


Use the default settings for now. Scroll down the menu, and click on "*Execute*". After running, check the output in the history pane.
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/h4QtiBxARRzW3RF/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/usecase1_primer3_output.png" width="750">
<br/>
<br/>


You can now see the top primer pair designed and the location in the target sequence. Inspect the entire output in the MAIN pane.  

6. Primer pairs can optionally be validated for multiple hits in the target genome (if available) using [**primersearch_EMBOSS**].  
Copy the primer pairs first from the main pane output into the paste are of the [**Get Data -> Upload File**] tool, then edit in-place to reformat to the same as shown in the figure. Use multiple spaces as separators.  
After upload, use this file as input data for [**primersearch_EMBOSS**].
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/67GdeBxKf9Ipmcv/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/usecase1_primersearch_input.png" width="750">
<br/>
<br/>


We have the macadamia genome database, which we'll use to search the primer pair against.  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/JEFE9clTKSEeQcc/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/usecase1_primersearch_menu.png" width="750">
<br/>
<br/>


After executing the tool, view the output in the MAIN pane. You can see that in this example, the top primer pair hits only **ONE position** in the genome, hence it's unique.  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/nmOQvdkCKf4XYZi/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/usecase1_primersearch_output.png" width="750">
<br/>
<br/>


***

### Use case 2
Proteomics analysis tutorial: from raw wiff scan files to discovered peptides/proteins.

Analysis Flow:  

wiff/scan file(s) --> **MSConvert** --> mzXML file(s) --> **MSFragger** --> pepXML file(s) --> **Philosopher prepareDB / Philosopher peptideProphet / Philosopher proteinProphet** --> peptide/protein detected (tsv); **Skyline**-ready data (interact.*yoursamples*.pep.xml)  

Tools:

1. **MSConvert**: Convert raw wiff/scan files to mzXML  

The conversion of machine raw data (in SCPS, it's *wiff + wiff.scan* files) to standard interchangeable textual format (mzXML, mzML, or mgf) is carried out in MSConvert. You can do the conversion outside of Galaxy using [**MSConvertGUI**](http://proteowizard.sourceforge.net/download.html) in MS Windows. To do this outside Galaxy, download MSConvertGUI and follow the installation and use of the software.  
<br/>

In SCPS Galaxy, [**MSConvert**], a Linux server runner tool, is installed, which allows conversion of wiff files stored already in a registerd user's storage directory. You don't need to upload the wiff files via Galaxy, and importing back converted files into Galaxy is done one file at a time.  
To make sure your wiff files are in your user directory, run [**MSConvert**] with "Run MSConvert in server, or just browse your data folder for wiff/wiff.scan files?*" set to "*Don't run, check data folder only*", then "*Execute*".  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/RvvwnI81F9uCzhW/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-dirOnly.png" width="750">
<br/>
<br/>




<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-wiffList.png" width="200">
<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/UCKeX8Lu0ix4Rhh/download" width="200"> -->
<br/>
<br/>


Once you see your wiff & wiff.scan files in the directory, let's do a one-at-a-time conversion plus import to Galaxy. Click on [**MSConvert**], selecting "*Run in server, MOVE results to Galaxy (1 file at a time only)*", leave the other selections to their default, then "*Execute*".  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/hShanAvu5ywFCUB/download" width="750">-->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-1aTime.png" width="750">
<br/>
<br/>


This process will take some time to finish. The resulting mzXML output would be used by the next step, **MSFragger**.  
<br/>


<!--<img src="https://cloudstor.aarnet.edu.au/plus/s/469kqCJlbRX2hP5/download" width="750">-->
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/8CKuHpAOC0sc8wN/download" width="750"> -->
<br/>


<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-1aTime-result1.png" width="750">
<br/>
<br/>


Viewed in main pane...  
<br/>


<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-1aTime-result2.png" width="750">
<br/>
<br/>


[**MSConvert**] also allows conversion of multiple wiff files as a batch process in the server. By keeping the converted files in the server, you can also do batch analysis of these files using [**FragPipe**] tool.  

You can again check the Linux server for the presence of the multiple wiff files using [**MSConvert**] -> "*Don't run, check data folder only*". After validating multiple wiffs, run [**MSConvert**] again, choosing "*Run in server, KEEP results there ...*".  
In this example, there are 2 wiff file set in the user directory.  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/z9eehfVUNrOZpgv/download" width="750">-->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-multiAtATime-menu.png" width="750">
<br/>
<br/>


Click "*Execute*" then the conversion happens in the server, and the resulting mzXML files will be left in the server.  
:information_source: *There is a tutorial later using multiple files mzXML files in [**FragPipe**]*  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/Xpt4vaGqrFeVARd/download" width="400"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msconver-multiAtATime-output.png" width="400">
<br/>
<br/>



2. **MSFragger** peptide identifier : mzXML to pepXML  
Before using [**MSFragger**], prepare the protein database to use for peptide/protein discovery using [**Philosopher_prepare_DB_proteomics**] tool, using a pre-prepared multipeptide fasta file that you've compiled from prior knowledge, or through a Genomics [**Find-gene-by-terms**] -> [**Get FASTA sequences by ID/ID-region**] session as demonstrated in [**USE CASE 1**](#use-case-1).  
<br/>


Find gene by term:flowering  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/12eIMQgz9mvnrH1/download" width="750">-->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/usecase1_findgene_2.png" width="750">
<br/>
<br/>


Get FASTA , using previous output  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/XGvZzb76Rocbl4N/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_findgene-getsequence_db_prep.png" width="750">
<br/>
<br/>


Examining the output ...  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/aTSD5yanLUjS2hC/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_findgene-getsequence_db_prep2.png" width="750">
<br/>
<br/>


After the previous step, click on [**Philosopher_prepare_DB_proteomics**] and select the prepared or uploaded protein fasta file in "*Select your multi-protein FASTA in history*", choose the default settings for now, then "*Execute*".  
The output would be the protein database with decoys and contaminants for use in [**MSFragger**].  
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/Vqj2tSxBjGPQD5Z/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_philo_prepareDB.png" width="750">
<br/>
<br/>



Output:  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/265V9YkBC6gvf21/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_philo_prepareDB_out.png" width="750">
<br/>
<br/>



Using [**MSFragger**] is pretty straight-forward: just select the output from [**MSConvert**] for "*Processed spectral file (mzML/mzXML) to identify proteins from*", the output from [**Philosopher_prepare_DB_proteomics**] for "*Proteome database (pre-processed) to search against.*" then "*Execute*".  
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/0A5ofWXL5VduIJK/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_msfragger_menu.png" width="750">
<br/>
<br/>



The output would be the rough peptide/protein identification file (**pepXML**) for further processing by the [**Philosopher_pipeline**] tool.  


3. **Philosopher pipeline** : pepXML to protein.tsv, peptide.tsv, interact.*yoursample*.pep.xml
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/L9lb9R7h2kGjCfu/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_philo_pipe_menu.png" width="750">
<br/>
<br/>



Click on the [**Philosopher_pipeline**] tool, select the [**MSFragger**] output file as input for "*MSFragger pepXML output for refinement of protein identification*".  
 
Select the processed database output of [**Philosopher_prepare_DB_proteomics**] as input for "*Proteome database (pre-processed) to search against.*". Click on "*Execute*".  

The outputs will contain the detected peptides/proteins tables, the FDR scores, and the interact.*yoursample*.pep.xml, which is now ready for analysis in **Skyline**.  
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/h26LiDmwzMY3fz3/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_philo_pipe_out.png" width="750">
<br/>
<br/>


If you have multiple wiffs and you wish analyze them one at a time, just repeat the steps from [**MSConvert**] until [**Philosopher_pipe**].  
<br/>


4. **FragPipe**: automating steps 2-3 in the SCPS server.  

To process multiple samples (multi wiffs) at a time, the [**FragPipe**] tool automates steps 2 and 3 as a batch process. 

For step 1, you can generate multiple mzXML files by batch using [**MSConvert**] in batch mode, having multiple wiff files as inputs, then keeping the converted mzXML files in the server.  
 
Similar to the step-wise analysis, [**FragPipe**] requires all input mzXML files to be on the server, and the final output files will be copied into Galaxy **EXCEPT** for the per-sample "interact.*yoursample*.pep.xml".  

[**FragPipe**] is simple to use: first check if your mzXML files are in the Linux server by selecting "*Don't run - check data folders only*" for the "*Run MSFragger-Philosopher Pipe in server, or just browse your data folder?*".  
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/sfisg2BCitui3eM/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_fragpipe_menu_dirOnly.png" width="750">
<br/>
<br/>



Once you are certain the needed mzXML files are there, re-run [**FragPipe**] choosing "*Run in server, KEEP interact.*.pep.xml results there ...*" from "*Run MSFragger-Philosopher Pipe in server, or just browse your data folder?*".  
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/DsuJ8ZA9CHebpmH/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_fragpipe_menu_runServer.png" width="750">
<br/>
<br/>


Click on "*Execute*". This may take some time to finish especially if there are many samples to process.  
There are 4 outputs from [**FragPipe**] that will be in the History pane:  
- the FDR cutoff scores,  
- the detected proteins fasta file, and  
- 2 tab-separated text files for the detected peptides and proteins, with spectral counts and other parameters measured.  
<br/>



<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/FS8sR8X3PkPGApe/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_fragpipe_output.png" width="750">
<br/>
<br/>



:information_source: To get/use the "interact.*yoursamples*.pep.xml" files, either download them to your local computer via **scp** (you can use WinSCP or any other scp client program) from the Linux server, OR , import these files one-at-a-time into Galaxy using the tool [**SCPS_server_file_uploader**].  
<br/>


List files in your server directory...  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/JH0lIqTVvZKZGKL/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_import-to-galaxy.png" width="750">
<br/>
<br/>


Move a file ...  
<br/>


<!-- <img src="https://cloudstor.aarnet.edu.au/plus/s/nJnKidRg9CEWkCz/download" width="750"> -->
<img src="https://github.com/Southern-Cross-Plant-Science/SCPS-galaxy/raw/master/uc2_import-to-galaxy2.png" width="750">
<br/>
<br/>


### More Use Cases to follow...