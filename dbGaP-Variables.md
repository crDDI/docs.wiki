

#### Select variables (as of January 28, 2016)
* search term "cancer": http://www.ncbi.nlm.nih.gov/gap/?term=cancer
* search results: 324 studies, 15160 variables, and 956 datasets
* collect the data dictionaries for 100 studies, containing 3157 clinical variables
* select top 20 variables for annotations


#### OpenRefine script
* jsonize(forEach(value.parseHtml().select('variable name'), n, n.htmlText()))
* jsonize(forEach(value.parseHtml().select('variable'), n, n.htmlAttr("id")))




