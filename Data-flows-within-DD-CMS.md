# **Data flows in DD-CMS**



## **Objectives**

1. Define the flows of RDF data in the CMS
2. Leverage metadata to part-automate the creation of data driven content
3. Implement data and metadata enabled software components  



## **Data formats and standards**

### [RDF](https://www.w3.org/RDF/)

### [RDFa](https://en.wikipedia.org/wiki/RDFa)

### [CSV and CSV-W](https://www.w3.org/TR/tabular-data-primer/)

### [TidyData](https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html)

### [DCAT](https://w3c.github.io/dxwg/dcat/)

### [Dublin Core](https://www.dublincore.org/)



### **Data sources**

The CMS will load data initially from two sources:

- SPARQL endpoints (e.g. Publish My Data)

- CSV and CSV-W files

  

### **Data driven components**

Some example data driven components are:

- Chart and map builder
- Data table
- Formatted statistic
- Data catalog (search and view datasets)



### **User Experience**

What is the best user experience we can offer for selecting data and creating content from it?

- automation through metadata
- low friction (small number of steps / intuitive UI)



### **Performance considerations**

- Caching data 
- Linking data
- Sharing common data between consumers



### **Tasks**

Set up staging server for CIS data with datasets and associated metadata:

- Line and bar chart data
- Geographical (map and GeoJson)  data 