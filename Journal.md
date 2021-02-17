- [Journal](#journal)
  * [Set up environment](#set-up-environment)
  * [Assignment 1](#assignment-1)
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

Time estimated: 2 days; taken 2 days; date started: 2021-02-16; date completed: 2021-02-18

**_progress_**

* Download GEOmetadb through Rstudio 
* Search for a dataset Using GEOmetadb
* Use Paste function to limit the results, make sure all results are later than 2012. Also, the organism was set to Hono sapiens, the title was set to obese, and the technology was set to high throughput seq. After a search, I choose to use [GSE145412](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE145412 ) as my dataset.

**_conclusion_**