The matcher supports .owl, .rdf, .xls/.xlsx, IXSI (.xsd), NeTEx (.zip), GBFS (.zip).  
More information about each:

### .owl
Any kind of .owl is supported.  
See [here](https://www.w3.org/2007/OWL/wiki/Document_Overview) for more information about .owl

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
See [here](https://github.com/NABSA/gbfs/blob/v2.0/gbfs.md) for more information about GBFS.

### NeTEx (.zip)
Before parsing the NeTEx, you will need to do some fixes/changes to it.
* For each .xsd inside NeTEx/xsd/gml you must change the opening and closing braces from "schema" to "xsd:schema"
* Make sure NeTEx/xsd/siri_utility/siri_types-v2.0.xsd imports xml/xml.xsd from the correct folder. It should say "../wsdl/xml/xml.xsd" and not "../xml/xml.xsd" at the import.
* Inside NeTEx/xsd/netex_service/netex_dataObjectRequest_service.xsd, remove each substitutionGroup="XXX"

After that, zip the xsd folder and use the zipped file for parsing.  
See [here](https://github.com/NeTEx-CEN/NeTEx) for more information about NeTEx.
