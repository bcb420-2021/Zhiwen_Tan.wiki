# Zhiwen Tan's journal entry for BCB420
### **Set up environment** ###
Time estimated: 2 h; taken 2 h; date started: 2021-01-11; date completed: 2021-01-11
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
* Create a new notebook in docker Rstudio   
