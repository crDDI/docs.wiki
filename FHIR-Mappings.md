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
