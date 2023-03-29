# Classification description
 
The Orphanet nomenclature is classified by medical specialties to reflect the multidimensional nature of rare diseases. Every entity can belong to multiple specialties according to their clinical presentation, and so be included in several classifications.
For this purpose, the classification follows a clinical criterion and is mainly organised by anatomical or functional systems, corresponding to the **33 classification medical specialties**.
_e.g. the respiratory system gives rise to the 'Orphanet Classification of Rare Respiratory Diseases', which corresponds to pneumology. _
_Furthermore, hereditary, anatomical-clinical, imaging, histological, or even mechanistic criteria can be adopted according to practices._ 

This defines the '**classification level**' according to the typology of each clinical entity, from the broadest to the narrowest:
* **Group of disorders**: clinical entity defined by a set of common features shared by several disorders and used to group them together. 
* **Disorders**: clinical entity defined by a set of phenotypic abnormalities with a homogeneous evolution and allowing a confirmed clinical diagnosis.
* **Subtypes of disorders**: subdivision of a disorder, only created when this level of precision is used in clinical practice (not for descriptive purposes) or as confirmed diagnosis. 
For detailed definitions, see [Orphanet nomenclature and classification of rare diseases](https://www.orpha.net/orphacom/cahiers/docs/GB/eproc_disease_inventory_R1_Nom_Dis_EP_04.pdf) procedural document.

## How can I browse the Orphanet classifications?
The [Orphanet datavisualisation tool](https://dataviz.orphacode.org/) is a very good tool to visualise and browse Orphanet classification.
Orphanet classification is also available from the [Orphanet webpage](https://www.orpha.net/consor4.01/www/cgi-bin/Disease_Classif.php?lng=EN)

## Why should rare diseases be preferentially classified by an ORPHAcode?
Orphanet nomenclature is the only medical terminology specific to **Rare Diseases**. ORPHAcodes ensure that all rare diseases are visible in health information systems, by giving each rare disease its own unique traceable code, following evolution of knowledge and including all the newly described rare diseases. In other generic medical terminologies rare diseases are not flagged as 'rare' and are classified along with all the other diseases. As a result, it is not possible to answer question regarding the burden of RDs or the range of rare diseases affecting the patients in a given center/country. 

Moreover, implementation of ORPHAcodes provides a common language to enable **interoperability of data**, as ORPHAcodes are aligned with the main medical terminologies. Using ORPHAcodes allows to combine and share rare disease data across systems, such as hospitals, laboratories, biobanks and health records, allowing also cross-border sharing. Therefore, integration of ORPHAcodes, along other medical terminologies such as ICD-10/11 is the only way to represent all rare patients in health and research information systems, allowing to gather more precise data and advocate for specific actions in the rare disease policies.

## What is the Aggregation level?
A subset of ORPHAcodes is recommended to be used for **data sharing and statistical analysis at EU-level**. This subset, based on the disorder level excluding groups and subtypes, establishes the “**Aggregation level**”. For every disorder or subtype of the Orphanet nomenclature, the aggregation level is provided in the Orphanet nomenclature file. For more details, see [here](https://www.rd-code.eu/wp-content/uploads/2020/06/Aggregation-Level.pdf).

## What does is mean Orphanet classification is multihierarchical?
The Orphanet classifications have been created to organize the nomenclature in a way that would be relevant to clinical practice for diagnostic and therapeutic use. 
Each entity of the nomenclature is classified depending on its clinical presentation and on the relevant medical specialties. There are 33 major classification groups in the Orphanet classification, each corresponding to one specific medical specialty.
A single disorder can be classified in as many classification groups as needed according to the medical specialties it is relevant to. This is because many rare diseases are **multisystemic** (_i.e. involve different organ systems). This is why the Orphanet classification system is organised in a multi-hierarchical structure_).

## How to find the "preferential parent" of a rare disease in Orphanet classification? 
Each entity in the Orphanet nomenclature is assigned one preferred classification group reflecting the **specialty or system mostly affected in the disease** (or according to a set of explicit rules where no major affected system is recognisable). This is called a "**preferential parent**".  
This attribution is done by Orphanet in order to enable the sorting out of all clinical entities by medical domain, and to avoid bias counting of multi-classified entities in statistical analysis when using Orphanet datasets.  
This process is called « linearisation », and a descriptive procedure is freely available on the Orphanet website [Linearisation rules](https://www.orpha.net/orphacom/cahiers/docs/GB/Orphanet_linearisation_rules.pdf).
_e.g. the disorder Atypical HUS (ORPHA:2134) has 'two parents' and is classified under the « Genetic hemolytic uremic syndrome » group (ORPHA:576742) in the hematologic classification and under the « Hemolitic uremic syndrome » group (ORPHA:544458) in the renal classification._

### How to find and access this information in the linearisation file downloadable from Orphadata [Nomenclature Pack](https://www.orphadata.com/pack-nomenclature/):  
1. Save xml file 
2. Open Excel and open xml file in xls 
3. Select Open xml ‘As a read-only workbook'
4. Then you can just save the file as an xls document 
5. When you open the xls document, you will find the ORPHAcode in the 'AD' column and **the preferential parent in the 'X' column**. 