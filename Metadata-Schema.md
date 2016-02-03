#### Goals
* Align dbGap Dataset Metadata with FHIR Metadata
* Align dbGap Dataset Metadata with bioCADDIE Metadata Schema
* Align all metadata schemas with ISO/IEC 11179 Metamodel Schema

#### dbGaP Metadata
* Study
* Variable
* Dataset
* Document
* Analysis

#### FHIR Metadata
* Resources
* Datatypes
* Data Model Elements
* Value Sets

#### bioCADDIE Metadata Schema
* https://biocaddie.org/group/working-group/working-group-3-descriptive-metadata-datasets
* https://github.com/biocaddie/WG3-MetadataSpecifications

#### ISO/IEC 11179 Metamodel Schema
* http://www.cdisc.org/rdf
* https://github.com/phuse-org/rdf.cdisc.org

#### schema.org
* http://schema.org/MedicalStudy
* https://schema.org/Dataset

#####  schema.org strategy discussion
* Analyzing Schema.org http://iswc2014.semanticweb.org/raw.githubusercontent.com/lidingpku/iswc2014/master/paper/87960257-analyzing-schemaorg.pdf?raw=true
* Semantics for Interoperable Systems http://www.jfsowa.com/ikl/
* ontology-forum discussion: https://groups.google.com/forum/#!forum/ontolog-forum

#### Example
* ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs001007/phs001007.v1.p1/pheno_variable_summaries/
* Subject: ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs001007/phs001007.v1.p1/pheno_variable_summaries/phs001007.v1.pht005066.v1.HNSCC_Metastasis_Recurrence_Subject.data_dict.xml
* Subject Phenotypes: ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs001007/phs001007.v1.p1/pheno_variable_summaries/phs001007.v1.pht005068.v1.HNSCC_Metastasis_Recurrence_Subject_Phenotypes.data_dict.xml
* Sample: ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs001007/phs001007.v1.p1/pheno_variable_summaries/phs001007.v1.pht005067.v1.HNSCC_Metastasis_Recurrence_Sample.data_dict.xml
* Sample Attributes: ftp://ftp.ncbi.nlm.nih.gov/dbgap/studies/phs001007/phs001007.v1.p1/pheno_variable_summaries/phs001007.v1.pht005069.v1.HNSCC_Metastasis_Recurrence_Sample_Attributes.data_dict.xml


```xml

@prefix dbgap: <http://www.ncbi.nlm.nih.gov/gap/mms#> .
@prefix biocaddie: <http://biocaddie.org/mms#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix fhir: <http://hl7.org/fhir/mms#> .
@prefix mms:<http://rdf.cdisc.org/mms#> .

## Study
dbgap:phs000722.v1 rdf:type biocaddie:Study;
                   biocaddie:identifier dbgap:phs000722.v1;
                   biocaddie:identifierScheme "dbGaP";
                   biocaddie:title "The Genetic Landscape of Metastasis and Recurrence in Head and Neck Squamous Cell Carcinoma";
                   biocaddie:studyType "Case Set";
                   biocaddie:resultsIn dbgap:pht005066.v1, dbgap:pht005067.v1, dbgap:pht005068.v1, dbgap:pht005069.v1 ;
                   biocaddie:keywords "MESH - Carcinoma, squamous cell of head and neck". 

## Dataset1
dbgap:pht005066.v1 rdf:type biocaddie:Dataset;
                   mms:context fhir:Observation ;
                   biocaddie:producedBy dbgap:phs000722.v1;
                   biocaddie:title "The subject consent file includes subject IDs, consent information, subject aliases and affection status for case control status of the subject. All subjects are patients with metastatic and/or recurrent head and neck squamous cell carcinoma. ";
                   biocaddie:date "Mon Nov 30 09:42:23 2015";
                   biocaddie:hasPartDimension dbgap:phv00253492.v1;
                   biocaddie:hasPartDimension dbgap:phv00253493.v1;
                   biocaddie:hasPartDimension dbgap:phv00253494.v1;
                   biocaddie:hasPartDimension dbgap:phv00253495.v1;
                   biocaddie:hasPartDimension dbgap:phv00253496.v1 .

## Dataset1 - Dimension 1
dbgap:phv00253492.v1 rdf:type biocaddie:Dimension;
                   biocaddie:identifier dbgap:phv00253492.v1;
                   biocaddie:identifierScheme "dbGaP";
                   biocaddie:name "SUBJECT_ID";
                   biocaddie:dimensionType fhir:Patient.identifier ;
                   mms:context fhir:Observation.code ;
                   biocaddie:partOf dbgap:pht005066.v1 .





```