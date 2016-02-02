#### FHIR Mappings

* variable_names	FHIR_Element
* Age	Observation.code(Age.C25150)
* age	Observation.code(Age.C25150)
* AGE	Observation.code(Age.C25150)
* AGE_AT_DIAGNOSIS	Observation.code(Age.C25150)
* Age_baseline	Observation.code(Age.C25150)
* age_onset	Observation.code(Age.C25150)
* bmi	Observation.code(Body_Mass_Index.C16358)
* BMI	Observation.code(Body_Mass_Index.C16358)
* weight	Observation.code(Body_Weight.C81328)
* Weight	Observation.code(Body_Weight.C81328)
* ETHNICITY	Observation.code(Ethnic_Group.C16564)
* Ethnicity	Observation.code(Ethnic_Group.C16564)
* ethnicity	Observation.code(Ethnic_Group.C16564)
* height	Observation.code(Height.C25347)
* Height	Observation.code(Height.C25347)
* race	Observation.code(Race.C17069)
* Race	Observation.code(Race.C17069)
* RACE	Observation.code(Race.C17069)
* Stage	Observation.code(Stage.C16899)
* VITAL_STATUS	Observation.code(Vital_Status.C25717)
* gender	Observation.subject(Patient.gender)
* GENDER	Observation.subject(Patient.gender)
* Gender	Observation.subject(Patient.gender)
* sex	Observation.subject(Patient.gender)
* SEX	Observation.subject(Patient.gender)
* Sex	Observation.subject(Patient.gender)
* SUBJECT_ID	Observation.subject(Patient.identifier)
* subjid	Observation.subject(Patient.identifier)
* SUBJID	Observation.subject(Patient.identifier)


#### for a particular data dictionary 
* ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs000385/phs000385.v1.p1/pheno_variable_summaries/phs000385.v1.pht002341.v1.Epigenetic_Colorectal_Cancer_Subject_Phenotypes.data_dict.xml

```xml
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix dbgap: <http://www.ncbi.nlm.nih.gov/gap/mms#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix fhir: <http://hl7.org/fhir/mms#> .
@prefix mms: <http://rdf.cdisc.org/mms#> .
@prefix ncit: <http://ncit.org/owl#> .

<http://www.ncbi.nlm.nih.gov/gap/mms#phv00161705.v1> rdfs:label "SUBJID" ;
	skos:closeMatch <http://hl7.org/fhir/mms#Patient.identifier> ;
        mms:context fhir:Observation.subject .

<http://www.ncbi.nlm.nih.gov/gap/mms#phv00161706.v1> rdfs:label "Site of Primary (Event)" ;
	skos:closeMatch <http://hl7.org/fhir/mms#Observation.bodySite> ;
        mms:context fhir:Observation.bodySite .

<http://www.ncbi.nlm.nih.gov/gap/mms#phv00161707.v1> rdfs:label "age" ;
	skos:closeMatch ncit:Age.C25150 ;
        mms:context fhir:Observation.code .

<http://www.ncbi.nlm.nih.gov/gap/mms#phv00161708.v1> rdfs:label "sex" ;
	skos:closeMatch <http://hl7.org/fhir/mms#Patient.gender> ;
        mms:context fhir:Observation.subject .

<http://www.ncbi.nlm.nih.gov/gap/mms#phv00161709.v1> rdfs:label "Site(s) of Disease" ;
	skos:closeMatch ncit:code.x ;
        mms:context fhir:Observation.code .

<http://www.ncbi.nlm.nih.gov/gap/dataset/phv00161710.v1> rdfs:label "Treatment Status" ;
	skos:closeMatch ncit:code.x ;
        mms:context fhir:Observation.code .

```
