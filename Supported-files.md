The matcher supports .owl, .rdf, .xls/.xlsx, IXSI (.xsd), NeTEx (.zip), GBFS (.zip).  
More information about each:

### .owl
Any kind of .owl is supported.

### .rdf:
Must be formatted as a [RDF Schema](https://www.w3.org/TR/rdf-schema/)

### .xls/.xlsx:
The spreadsheet need to be formatet a specific way to be parsed. Look at the image below for an example.
![example_spreadsheet](https://i.imgur.com/MVZVRCK.png)
First row is not used in the parsing. It is instead used to describe the elements below it to the user.  
Each other row describes the ontologies and should be formatted this way:
* **Element** The name of the ontology.
* **Attributes** The attributes in the current ontology.
* **Description** Description of the ontology/attribute.
* **Comment** Won't be used in the parsing, good for documentation.
