- [Journal](#journal)
  * [Set up environment](#set-up-environment)
  * [Assignment 1](#assignment-1)
  * [Homework 1](#homework-1)
  * [Homework 2](#homework-2)
  * [Assignment 2](#assignment-2)

# Journal
## Set up environment
**_objective_**
* submit issue in the Student Wiki repo - issues
* Set up Student Wiki Page in the repo.
* Start course journal on your repo wiki.
* Add links to your wiki and repo to the main Student Wiki page
* download and install docker
* create a new image and container from the bcb420 Dockerfile
* Document progress as a new entry in the journal

Time estimated: 2 h; taken 2 h; date started: 2021-01-11; date completed: 2021-01-11

**_progress_**
* Set up github journal entry
* Add my repo and journal link to student wiki page
* Install Docker through terminal
* Run the command 
<pre>
  docker run -e PASSWORD=changeit --rm \
  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
</pre>
* Create a new container using BCB420 dockerfile  
* Create a new notebook in docker Rstudio and save the file to a local folder  

**_conclusion_**
* Setting up all required tools for this course include Github setup and docker installation.

## Assignment 1
**_objective_**

Time estimated: 2 days; taken 3 days; date started: 2021-02-18; date completed: 2021-02-21

**_progress_**

**1. Finding dataset**
* Download GEOmetadb through Rstudio 
* Search for a dataset Using GEOmetadb
* Use Paste function to limit the results, make sure all results are later than 2012. Also, the organism was set to Hono sapiens, the title was set to obese, and the technology was set to high throughput seq. After the search, I choose to use [GSE145412](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE145412 ) as my dataset.

**2. Clean the dataset**
* The first thing is to download the dataset. If the dataset has not been download yet, we will download the dataset using `getGEOSuppFiles('GSE145412')`; and we also store the file as a .rds file for future use. Otherwise, the script will read the .rds file to ensure the dataset will not be download multiple times.
* Then we can access the data by calling `View(mets_data)`, the platform information can also be printed in the HTML file. 
* After assessing data, I start to grouping each sample. Because the original dataset does not indicate grouping, so I need to split all 4 groups manually. The four groups include health lean, health obese, disease lean, and disease obese (disease represents metabolic syndrome). 
* The next step is to remove all low count genes. Since each group has 8 samples, so in my case n = 8. There are 47453 samples with low counts, and 16224 samples remain for further analysis. 
* Since the dataset provided HUGO gene symbols, so there is no need to convert it again. but if the dataset does not contain the HUGO column, then we will use the biomart package to map the Ensembl gene ids to HGNC gene symbols according to the lecture.
* Then I need to know how many genes have no HUGO symbol in the dataset, the result shows there are 3.6 percent of genes have no HUGO symbol. I decide to keep all genes with no HUGO symbol for further analysis. 
* The next problem is to deal with duplicate rows, the result shows most of the duplicate gene names are Y_RNA, SNOR, and U, but in order to make them unique, I will take the average for the duplicates using the aggregate function.

**3. Normalization**
* The first step of normalization is to choose which method to use. In my case, I chose to use the TMM method for normalization because this method will normalize data according to samples.
* The next step is to use the edgeR package to perform TMM according to my grouping. At this point, we got the filtered_data_matrix which contains 32 numeric columns and all rows have a unique HUGO symbol, and the HUGO symbols have been defined as rownames of the matrix.  
* The last step is the compare the boxplot and density plot for the pre and post normalized data. the results are in the HTML file. Since we need a dataframe as the final result, we need to make sure the dataframe is in the correct format.

**_conclusion_**
* This assignment focused on processing dataset from the GEO website. The first thing we did is to find a dataset, the second step is to clean up low count genes, the third step is to map the gene id to the HUGO gene name using biomart (In my case, the dataset already gives the HUGO gene name). The next step is to find how many genes have gene id, but can not map to HUGO gene symbols. The next thing is to deal with duplicate HUGO symbols. After all the clean-up, we can finally use edgeR package to perform the normalization to the dataset. The final step is to compute the boxplot and density plot for the pre and post normalized data.

* The next step is to do further analysis on the same dataset. 

**_citation_**
Citations can be found in BCB420_A1.Rmd

## Homework 1
**_objective_**
* Find an annotation data set for human genes
* Add the annotation source in the journal and add it to the Student wiki
* Answer questions about the data set

Time estimated: 2 h; taken 2 h; date started: 2021-03-02; date completed: 2021-03-03

**_progress_**
* TCGA (The Cancer Genome Atlas) is a database that contains genome data on different kinds of cancer. [Here is the link to the database](https://www.cancer.gov/about-nci/organization/ccg/research/structural-genomics/tcga).
* The most recent update for this database performed on February 02, 2021. It was published in the US. [link to the database](https://portal.gdc.cancer.gov/).
* This database will update their data regularly, different client samples will be added to the database.
* The data can be download in varieties of data formats such as txt and vcf. It does not have specific data formats since different experiments may upload different formate of data.
* The identifier in this database begins with TCGA. A project name will begin with TCGA and plus the cancer type (TCGA-BRCA will represent the breast cancer data set). A case ID will be TCGA + barcode. A complete TCGA barcode will include TSS, participant, sample, vial, portion, analyte, plate, and center. The barcode is complex because different vials will go through different types of analysis. To make everything clear, this barcode system is necessary.

**_conclusion_**
* TCGA is a very important database that contains lots of cancer data. The mutations among patients will be recorded and present in different types of files. TCGA data can also be download from firebrowser, this makes the data easier to gather.

## Homework 2
**_objective_**

Using g:profile to practice enrichment analysis, and understand what information it can give.

Time estimated: 2 h; taken 2 h; date started: 2021-03-09; date completed: 2021-03-09

**_progress_**

* Running the Query using genelist.txt
* Setup g:profile parameters: data sources as Reactome, Go biologoical process, and Wiki pathways. Significance threshold (under Advanced options) to Benjamini hochberg method.

**_questions_**
* **_What is the top term returned in each data source?_**

The top term returned in Go biologoical process is Immune response
The top term returned in Reactome is Immune System
The top term returned in WikiPathways is Allograft Rejection

* **_How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)_**

GO biological process: The genesets of 2326 genes are under the "Immune System"

Reactome: The genesets of 2116 genes are under the "Immune System"

wiki pathways: The genesets of 89 genes are under the "Allograft Rejection" 

* **_How many genes from our query are found in the above genesets?_**

GO biological process: The genesets of 283 genes are under the "Immune System"

Reactome: The genesets of 222 genes are under the "Immune System"

wiki pathways: The genesets of 33 genes are under the "Allograft Rejection" 

* **_Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?_**

Yes, the results changed. Now the top term returned for Reactome, and GO biological process become "cellular response to interferon-gamma", "Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell". The wiki pathways result unchanged.   

* **_Which of the 4 ovarian cancer expression subtypes do you think this list represents?_**

Based on all of the genesets, we can see the terms are immune-related genes. I would say this list represents the immunoreactive subtype.

* **_Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?_**

Yes, It is associated with the terms "response to stimulus","response to stress","cellular response to stimulus","positive regulation of biological process", "positive regulation of cellular process", "negative regulation of biological process", "negative regulation of cellular process", "positive regulation of metabolic process", "positive regulation of macromolecule metabolic process", "biological regulation", "negative regulation of metabolic process", "positive regulation of gene expression", "regulation of biological process", "regulation of cellular process", and "regulation of gene expression".

**_conclusion_**
* This homework focused on how g:profiler works. In general, GO and Reactome has a similar amount of genes in the geneset, and when limiting the size, the top results for both of them changes. Wiki pathways have smaller genesets returned. g:profler is a very useful tool when analyzing data.

**_citation_**
* Reimand, J., Kull, M., Peterson, H., Hansen, J., &amp; Vilo, J. (2007). G:Profiler—a web-based toolset for FUNCTIONAL profiling of GENE lists from large-scale experiments. Nucleic Acids Research, 35(Suppl_2). doi:10.1093/nar/gkm226

## Assignment 2
**_objective_**

Differential Gene expression and Preliminary ORA

Time estimated: 2 days; taken 3 days; date started: 2021-03-11; date completed: 2021-03-14

**_progress_**

**_questions_**

**_conclusion_**
* This homework focused on how g:profiler works. In general, GO and Reactome has a similar amount of genes in the geneset, and when limiting the size, the top results for both of them changes. Wiki pathways have smaller genesets returned. g:profler is a very useful tool when analyzing data.

**_citation_**
* Citations can be found in BCB420_A2.Rmd

![Creative Commons Attribution 4.0 International License](https://github.com/creativecommons/cc-cert-core/blob/master/images/cc-by-88x31.png "CC BY")
Licensed under a [Creative Commons Attribution 4.0 International License (CC BY)](https://creativecommons.org/licenses/by/4.0/).