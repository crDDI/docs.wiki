
# Feasibility Study of Indexing Clinical Research Data Using HL7 FHIR
* This is a bioCADDIE Pilot Project on Harvester
* bioCADDIE pilot project announcement https://biocaddie.org/pilot-project-harvester-announcement
* BioCADDIE Homepage https://biocaddie.org/

## Action Items (October 28, 2015)
* build services to convert dbGaP data dictionaries into JSON-LD
* create an initial set of mappings between local variables and FHIR data elements using SKOS mapping properties
* build tools that can embed the FHIR data elements into dbGaP dd in JSON-LD
* in next step will look at the FHIR-based query machanism.
* Create the repository in biocaddie GitHub at https://github.com/biocaddie

## FHIR Mappings
### 
* ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs000385/phs000385.v1.p1/pheno_variable_summaries/phs000385.v1.pht002341.v1.Epigenetic_Colorectal_Cancer_Subject_Phenotypes.data_dict.xml

```xml
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbgap: <http://www.ncbi.nlm.nih.gov/gap/dataset/> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix fhir: <http://hl7.org/fhir/> .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161705.v1> rdfs:label "SUBJID" ;
	skos:closeMatch <http://hl7.org/fhir/Patient.identifier> .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161706.v1> rdfs:label "Site of Primary (Event)" ;
	skos:closeMatch <http://hl7.org/fhir/Observation.bodySite> .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161707.v1> rdfs:label "age" ;
	skos:closeMatch <http://hl7.org/fhir/Patient.birthDate> .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161708.v1> rdfs:label "sex" ;
	skos:closeMatch <http://hl7.org/fhir/Patient.gender> .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161709.v1> rdfs:label "Site(s) of Disease" ;
	skos:closeMatch <http://hl7.org/fhir/Condition.bodySite> .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161710.v1> rdfs:label "Treatment Status" ;
	skos:closeMatch <http://hl7.org/fhir/MedicationAdministration.status> .

```

##  schema.org strategy discussion
* Analyzing Schema.org http://iswc2014.semanticweb.org/raw.githubusercontent.com/lidingpku/iswc2014/master/paper/87960257-analyzing-schemaorg.pdf?raw=true
* Semantics for Interoperable Systems http://www.jfsowa.com/ikl/
* ontology-forum discussion: https://groups.google.com/forum/#!forum/ontolog-forum

## Useful Links
* XML2JSON http://informatics.mayo.edu/cts2/services/xmlToJson/
* JSON-LD Playground http://json-ld.org/playground/
* Shape Expressions (ShEx) JSON Formats http://shexspec.github.io/primer/ShExJ#schema
* dbGaP data dictionary: ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs000722/phs000722.v1.p1/pheno_variable_summaries/phs000722.v1.pht003899.v1.Colon_CIP_Subject_Phenotypes.data_dict.xml
* FHIR RDF representation: http://hl7-fhir.github.io/rdf.html
* CIMI Homepage http://www.opencimi.org/
* JSKOS JSON-LD Context https://gbv.github.io/jskos/jskos.html#json-ld-context
* JSKOS Mapping Property Example http://gbv.github.io/jskos/jskos.html#mappings-1
* http://www.ddialliance.org/
