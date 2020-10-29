The matcher supports .owl, .rdf, .xls/.xlsx, IXSI (.xsd), NeTEx (.zip), GBFS (.zip).  
More information about each:

### .owl
Any kind of .owl is supported.

### .rdf:
Must be formatted as a [RDF Schema](https://www.w3.org/TR/rdf-schema/)

### .xls/.xlsx:
The spreadsheet need to be formatet a specific way to be parsed. Look at the image below for an example.
![example_spreadsheet](https://i.imgur.com/MVZVRCK.png)
First row is not used in the parsing. It is instead used to describe the columns to the user.  
Each other row describes the ontologies and should be formatted this way:
* **Element** The name of the ontology.
* **Attributes** The attributes to the current ontology.
* **Description** Description of the ontology/attribute.
* **Comment** Won't be used in the parsing, good for documentation.

### IXSI (.xsd)
The file must be formatted as IXSI to be parsed.  
See [here](https://github.com/RWTH-i5-IDSG/ixsi) for more information about IXSI.

### GBFS (.zip)
Zip the GBFS folder (a folder containing all the .json files) and use the zipped file for parsing.   
See [here](https://github.com/NABSA/gbfs/blob/v2.0/gbfs.md#gbfsjson) for more information about GBFS.

### NeTEx (.zip)

