- [Journal](#journal)
  * [Set up environment](#set-up-environment)
  * [Assignment 1](#assignment-1)
  * [Homework 1](#homework-1)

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

## Annotation resource journal entry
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