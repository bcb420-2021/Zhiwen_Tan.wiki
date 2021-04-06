- [Journal](#journal)
  * [Set up environment](#set-up-environment)
  * [Assignment 1](#assignment-1)
  * [Homework 1](#homework-1)
  * [Homework 2](#homework-2)
  * [Assignment 2](#assignment-2)
  * [Homework 3](#homework-3)
  * [Assignment 3](#assignment-3)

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

**4. Testing**
* Pull from github https://github.com/bcb420-2021/Zhiwen_Tan.git
* Go to current working directory
* Run the code: `docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/BCB420_A1.Rmd',output_file='/home/rstudio/projects/A1_Zhiwen.html')" > processing_output_filename`
* Everything looks fine, output correct html file

**_conclusion_**
* This assignment focused on processing dataset from the GEO website. The first thing we did is to find a dataset, the second step is to clean up low count genes, the third step is to map the gene id to the HUGO gene name using biomart (In my case, the dataset already gives the HUGO gene name). The next step is to find how many genes have gene id, but can not map to HUGO gene symbols. The next thing is to deal with duplicate HUGO symbols. After all the clean-up, we can finally use edgeR package to perform the normalization to the dataset. The final step is to compute the boxplot and density plot for the pre and post normalized data.

* The next step is to do further analysis on the same dataset. 

**_citation_**
* Citations can be found in BCB420_A1.Rmd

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

**1. Summarize Assignment 1**
* Install all packages if needed.
* Show information about this dataset (GSE145412) includes platform information and the description.
* Show the boxplot and density plot for the normalized data

**2. Differential Gene Expression**
* Create a heat map for the normalized data
* Use limma package to make an MDS plot for the heat map
* Reintroduce the group (HO, HL, DO, DL) where H stands for Healthy, L for Lean, D for Disease, O for Obese.
* Create a model matrix and fit normalized data into the model, only used disease (H - healthy, D - disease) column for analysis. Then apply empirical Bayes to compute differential expression. After that, we can extract the number of genes that have a significant(p-value less than 0.05).
* Use Multiple Hypothesis Correction to try to save the data
* Create a model matrix and fit normalized data into the model, use both body type and disease column for analysis. Then the process is the same as above. unfortunately, there are still no genes that passed the correction.
* Get top fit genes using the BH method
* Create an MA plot for the top fit group and highlight those genes we are interested in.
* Visualize tophits using three heat maps, the first one has only one constraint (p-value < 0.05), the second one has two constraints (disease/healthy group and p-value < 0.05), The last one has two constraints (disease/healthy group and p-value < 0.01). we can clearly see the clustering pattern, bottom left and the top right has mostly blue color, bottom right, and top left shows more red color.

**3. Thresholded over-representation analysis**
* Create threshold list for further analysis
* Write all up-regulated genes, down-regulated genes, and all genes into three different text files under the data folder.
* Use g:Profiler to perform enrichment analysis for all up-regulated genes, down-regulated genes, and differentially expressed genes. the significance threshold was set to BH, User threshold was set to 0.05, Data sources are set to GO biological process, KEGG, Reactome, and WikiPathways.
* Use the result to answer the four questions in this section.
* Interpret results

**4. Testing**
* Pull from github https://github.com/bcb420-2021/Zhiwen_Tan.git
* Go to current working directory
* Run the code: `docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2_ZhiwenTan.Rmd',output_file='/home/rstudio/projects/A2_Zhiwen.html')" > processing_output_filename`
* Everything looks fine, output correct html file

**_conclusion_**
* This assignment focused on Differential Gene Expression and ORA analysis. the first thing we did is summarize the result for assignment 1. The second step is to create a simple model with the consideration of disease. Then we use multiple hypothesis testing to create a complex model with the consideration of both body type and disease. After that, we draw a MA plot and highlight all genes of interest. As a result, we use heatmaps to visualize the tophit genes. After that, we create three text files that store names of up-regulated genes, down-regulated genes, and all genes. Finally, we run g:Profiler for up, down, and differentially expressed genes and interpret the results.
* the next step is to do a data set pathway and network analysis using the same dataset.

**_citation_**
* Citations can be found in A2_ZhiwenTan.bib

## Homework 3
**_objective_**

* perform a GSEA preranked analysis using the following parameters: mesenchymal vs immuno rank file, genesets from the baderlab geneset collection from March 1, 2021 containing GO biological process, no IEA and pathways. maximum geneset size of 200, minimum geneset size of 15, gene set permutation.
Time estimated: 2 h; taken 2 h; date started: 2021-03-23; date completed: 2021-03-23

**_progress_**
* Download mesenchymal vs immuno rank file from github
* Downloaded Human_GOBP_AllPathways_no_GO_iea_March_01_2021_symbol.gmt file from Bader Lab
* Downloaded GSEA windows client
* Load rnk and gmt file to GSEA.
* Go to RunGSEAPreranked
* Selected my gene sets database and rank list
* Set Collapse to "no collapse"
* Set Number of permutation = 1000, Max size = 200, Min size = 15
* After it finished running, it gives the "index.html" file, it shows the pos (Mesenchymal) and neg (Immunoreactive)
* After click detail, it shows the enrichment results in html format.

**_question_**
* Explain the reasons for using each of the above parameters.

We set the max to 200 because GSEA is not able to normalize extremely large datasets, so it is better to set the max to 200. Also, this setting can give results faster. The min was set to 15,  this is because we want to avoid GSEA normalizing extremely small datasets. We also set the gene set permutation to 1000, because the estimation would be more stable as the permutation number greater.

* What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions: What is its pvalue, ES, NES and FDR associated with it. How many genes in its leading edge? What is the top gene associated with this geneset.

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION is the top gene set for the Mesenchymal sub-type.

P-value: 0.00, ES: 0.86, NES: 2.57, FDR: 0.00

genes in its leading edge: 145

FBN1 is the top gene associated with this geneset

HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE is the top gene set returned for the Immunoreactive sub-type

P-value: 0.00, ES: -0.86, NES: -2.93, FDR: 0.00

genes in its leading edge: 79

GBP4 is the top gene associated with this geneset

**_citation_**
* Data formats. (n.d.). Retrieved March 23, 2021, from https://software.broadinstitute.org/cancer/software/gsea/wiki/index.php/Data_formats

## Assignment 3
**_objective_**

Data set Pathway and Network Analysis

Time estimated: 2 days; taken 4 days; date started: 2021-04-02; date completed: 2021-04-06

**_progress_**

**1. Summarize Assignment 1 and Assignment 2**
* Install all packages if needed.
* Show information about this dataset (GSE145412) includes platform information and the description.
* Show the boxplot and density plot for the normalized data
* Differential gene expression, visualize top hit result using heat map
* Use g:profiler to perform a threshold analysis, and creat a rank file for MetS vs Normal

**2. Non-thresholded Gene set Enrichment Analysis**
* Convert the text file into a rank file formate 
* Setup GSEA in Rstudio using parameters
* Download gmt file from baderlab website, make sure to get the gmt that has all the pathways and does not include terms inferred from electronic annotations(IEA)
* Run GSEA with maximum geneset size of 200, minimum geneset size of 15 and gene set permutation, rank file will be the file we just created.
* Compare the result with thresholded analysis, the results are similar. only the up-regulated group top hit changes, but since the dataset is so small, so nothing can be concluded from it.

**3. Visualize Gene set Enrichment Analysis in Cytoscape**
* Download Cytoscape for windows 10
* Perform enrichment analysis using EnrichmentMap app under Cytoscape App section, the major problem I have met is the Cytoscape will give me an error about the "---" symbol from the GSEA result. After searching on the web, I found if I change the "---" symbol from negative and positive result file to 1, the problem can be solved. The original website will be list in the citation.
* After I got the result, I annotated the network using AutoAnnotate app in Cytoscape and set all parameter to default.
* Provide a publication-ready figure 
* Using summarized network(collapse) to create a theme network, then indicate founding in the collapsed network.
* Interpret the result and compare the result with g:Profiler and the original paper. 

**4. Dark matter analysis**
* Install GSA package for further analysis
* load GSEA positive and negative results, rank file, expression data file.
* Set FDR threshold to 0.001, then start to extract all dark matter
* Install VennDiagram, then draw the Venn Diagram for dark matter
* Split data into two geneset. The first geneset contains significant genes that are not annotated to any pathways in entire set of pathways used for the analysis. The second geneset contains significant genes that are not annotated to any of the pathways returned in the enrichment analysis.
* Visualize dark matter with Heatmap

**5. Testing**
* Pull from github https://github.com/bcb420-2021/Zhiwen_Tan.git
* Go to current working directory
* Run the code: `docker run --rm -it -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/em_base_image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A3_ZhiwenTan.Rmd',output_file='/home/rstudio/projects/A3_Zhiwen.html')" > processing_output_filename`
* Everything looks fine, output correct html file

**_conclusion_**
* This is the last assignment, and this assignment was focused on sing GSEA and Cytoscape to perform non-thresholded analysis and visualize the result. The first thing we did is to use GSEA to perform non-thresholded analysis and compare the result with thresholded analysis. The result shows there is not much difference. After that, we did a visualization using Cytoscape. The result was consistent with GSEA and g:Profiler result. There is a novel pathway (glycolytic process biosynthetic) in the theme network. This may also be related to MetS or obesity. The last thing I did was capture and drawing a heatmap for Dark Matter.
* This is the end of the project. The next step would be adding the elements that are missing such as pathway analysis and post-analysis for this dataset.

**_citation_**
* BaderLab. (n.d.). Latest version of GSEA (4.1.0) on Windows sets some of the p-values and FDR values to "---" · Issue #432 · BaderLab/EnrichmentMapApp. Retrieved April 06, 2021, from https://github.com/BaderLab/EnrichmentMapApp/issues/432
* Other citations can be found in A3_ZhiwenTan.bib

![Creative Commons Attribution 4.0 International License](https://github.com/creativecommons/cc-cert-core/blob/master/images/cc-by-88x31.png "CC BY")
Licensed under a [Creative Commons Attribution 4.0 International License (CC BY)](https://creativecommons.org/licenses/by/4.0/).