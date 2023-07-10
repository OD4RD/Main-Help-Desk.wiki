**The Orphanet nomenclature is aligned with other international terminologies and reference databases (including ICD-10, ICD-11, SNOMED-CT, OMIM, UMLS, MeSH, MedDRA, and GARD) in order to enable interoperability between different Health Information Systems (HIS).**

![alignements-ICD-SNOMED_March2023](https://user-images.githubusercontent.com/104562554/228594532-d1f65e3b-385d-4bb1-9f18-767146df8937.png)
![alignements-ICD-SNOMED_OMIM_June2023](https://github.com/OD4RD/Main-Help-Desk/assets/104562554/7fc7524b-a6d4-488d-a33c-a20a5d72ee99)


NB: Some percentages may appear abnormally low for different reasons:
* Orphanet’s mapping rules are adapted according to the targeted terminology.
(e.g. Orphanet/SNOMED-CT collaboration only aims to align exact concepts; In ICD-10 mapping, group of disorders registered on Orphanet are only aligned with an exact relationship.)
* Ongoing alignment process 
(e.g. Orphanet/WHO collaboration for rare diseases implementation in ICD-11) 

We will do our best to publish updated procedures on the Orphanet website and gather some key points here for the GitHub community! 

# International Classification of Diseases (ICD), WHO
Healthcare Information Systems worldwide predominantly use the **ICD** terminology,  produced by the **World Health Organization (WHO**), for coding purposes. 
Orphanet Nomenclature and ORPHAcodes are progressively implemented in European rare disease registries and HIS. Alignments between the two terminologies enable interoperability helping to standardise the coding of rare diseases in all HIS, facilitating the identification of rare disease patients and allowing for a refined epidemiological surveillance of rare diseases thanks to improved data retrieval and analyses.

Specifically, ICD-10 and ICD-11 mappings are managed by a dedicated information scientist in the Orphanet Coordinating team at INSERM, US-14 (Paris, France), under the supervision of the Orphanet Scientific Director. 
1. When a double validation is performed, a mention _“Validated”_ is attributed to the specific mapping (not visible on the website page but available on OrphaData). 
2. On the other hand, the mention _“Not yet validated”_ means that the coding is provisional and has been checked by only one medical expert within Orphanet. 

_In both cases, if a misalignment is detected, you can contact us [here](https://github.com/OD4RD/Main-Help-Desk/issues/new/choose). The project manager will analyse your request and if needed, perform the modification._

## [ICD-10](https://icd.who.int/browse10/2019/en)

Rare diseases of the Orphanet nomenclature have been aligned to, or attributed, a code from the World Heath Organization’s International Classification of Diseases, 10th edition (ICD-10). 
Orphanet uses the following annotation system to define the nature of the correspondance between an ORPHAcode and the associated ICD-10 code(s): 

**Proximity relationships:** 
* **Exact**: The Orphanet entity designated by an ORPHAcode and the ICD-10 code used have the same range of application, they describe the same pathological entity (The two concepts are equivalent)
*  **BTNT** (broader term to narrower term): The Orphanet entity designated by an ORPHAcode has a broader range than the ICD-10 code used to represent it (ORPHAcode is broader than the ICD-10 code)
* **NTBT** (narrower term to broader term): The Orphanet entity designated by an ORPHAcode has a narrower range than the ICD-10 code used to represent it (ORPHAcode is narrower than the ICD-10 code)
* **ND** (not yet decided or unable to decide): This relation is reserved for complex cases when the alignment cannot be qualified by any of the existing labels (not yet decided/unable to decide)
	 
**Specificity relationships:**  
* **Specific code**: The Orphanet entity designated by an ORPHAcode corresponds specifically to one or several ICD-10 main term(s) and has own code(s) in ICD-10 (ORPHAcode has its own code in the ICD-10)
* **Inclusion term**: The Orphanet entity designated by an ORPHAcode is matched by an ICD-10 term that does not have its own code, but is rather displayed in the ICD-10 tabulated list under the code and main term of an ICD-10 category (Orphanet entity included under an ICD-10 category and has not its own code)
* **Index term**: The Orphanet entity designated by an ORPHAcode is matched by an ICD-10 term does not have its own code and that is only displayed in the ICD-10 alphabetical index (Orphanet entity listed in the ICD-10 Index)
* **Attributed code**: The Orphanet entity designated by an ORPHAcode has no matching term at all in ICD-10 and the ICD-10 code assigned corresponds to the closest entity according to Orphanet’s rules (ICD-10 code attributed by Orphanet)

### ICD-10 examples
1. _Paroxysmal nocturnal hemoglobinuria, ORPHA:447_ aligned to D59.5, Relation: Exact specific code
Orpha entity is displayed in ICD-10 terminology. Exactly the same concept. 
2. _Farber disease, ORPHA:333_ aligned to E75.2, Relation: NTBT inclusion term 
Orpha entity is displayed in the tabulated list under a code corresponding to a broader concept. 
3. _Cystic fibrosis, ORPHA:586_ aligned to E84.0-E84.1-E84.8, Relation: BTNT specific code
Orpha entity is broader than the ICD-10 entity but they represent the same concept.  
4. _Canavan disease, ORPHA:141_ aligned to E75.2, Relation: NTBT index term
Orpha entity is display in the alphabetical index (i.e. ICD-10 search toolbar). 
5. _Sialidosis type 1, ORPHA:812_ aligned to E77.1, Relation: NTBT attributed 
Orpha entity does not exist in ICD-10, Orphanet attribute a code corresponding to the closest entity. 

### How to establish the aligment between ORPHAcodes and ICD-10-CM instead of ICD-10?
**ICD-10-Clinical Modification (ICD-10-CM) codes** are more granular than ICD-10 and can provide more information about patient care (outpatient care, expanded injury codes, combination codes for diagnosis/symptoms, etc). This classification has been authorised but is country-dependent  and not produced by WHO. Orphanet, as an international classification for rare diseases, aligns ORPHAcodes only with other international medical classification codes. We understand that countries needed to update ICD-10 over time while waiting for ICD-11 release, but it is technically impossible to align ORPHAcodes with all the country-specific ICD-10 systems that have been created. Our general advice is to use the ICD-10 source alignment provided by Orphanet to help you to find the right group and refine it step by step.  

### Where can I find ORPHAcodes-ICD-10 mappings?
If you are looking for a particular disease, you can search for it on the Orphanet website where related codes in other terminologies, including ICD-10, are displayed on every disease page. If you want to know more about the semantic relationships between ORPHAcodes and ICD-10 codes, you should either:
* download the [Orphanet nomenclature files for coding](http://www.orphadata.org/cgi-bin/ORPHAnomenclature.html), 
* use the [API](https://api.orphacode.org/), 
* browse the [Orphanet datavisualisation tool](https://dataviz.orphacode.org/).

### Why the ICD-10 code used by the clinician is not the same that Orphanet has mapped to?
Orphanet tries to align ORPHAcodes to their best corresponding ICD-10 code, taking into consideration the main manifestations of a rare disease. However, every patient can show a different set of manifestations within a disease and an ICD-10 code is assigned to a patient also depending on the reason why the patient is visiting the hospital in the first place (therefore not necessarily corresponding to the patient’s main rare disease diagnosis). This is why, the ICD-10 code assigned to a patient in a specific context might not exactly correspond to the one reported in Orphanet. 

## [ICD-11](https://icd.who.int/en)

ICD-11 coding rules apply to all Orphanet clinical entities and specifically aim to cover the totality of entities at the "Disorder" classification level, which is the first level recommended to be used as the confirmed clinical diagnosis and the aggregation level for statistical reporting. Orphanet has defined specific guidelines for ICD-11 mapping: 
* Subtypes of disorders are aligned with an ICD-11 code when an exact match exists, otherwise they inherit the ICD-11 code attributed to the disorder.
* Groups of disorders are only aligned with an ICD-11 code when an exact match exists. 
	
The Orphanet entities are preferably aligned with four-character ICD-11 codes which correspond to the WHO-recommended level that should be used as the definitive clinical diagnosis and for statistical reporting. Indeed, a small proportion of the Orphanet clinical entities is included in ICD-11 and most of them are presented in the [Foundation ](https://icd.who.int/dev11/f/en) and not in the [MMS](https://icd.who.int/browse11/l-m/en). These diseases are represented by a **URI** that cannot be used in medical/public health practice.  

Only cross-referencing with the Orphanet Nomenclature of rare diseases will allow to retrieve the "rare" status of a disease.
The curation and update of the Orphanet Nomenclature of rare diseases is a very dynamic process: on average 10 clinical entities (ORPHAcodes) are created monthly.
Up to date [June 2023], Orphanet aligned about 5000 ORPHAcodes with ICD-11 corresponding to 62% of Orphanet clinical entities at the disorder and 66% at subtype levels. 

The RD domain is in constant evolution and new RD are discovered and characterised every month. This evolution of knowledge is carefully and continuously monitored by Orphanet. Moreover, Orphanet also collects all RD coding needs coming from RD experts and patients/caregivers. Orphanet then updates the Nomenclature of RD not only following this evolution of knowledge in the research and clinical literature, but also by consulting experts of the domain. Rare disease inclusion and modification in the Orphanet Nomenclature is evaluated by Orphanet according to standardised procedures, working with international rare disease expert networks.
In this sense, ICD-11 is not indended to replace ORPHAcodes, as it does not provide the expert curation to include newly described rare disease.

Orphanet uses the following annotation system to define the nature of the correspondance between an ORPHAcode and the associated ICD-11 code(s): 

**Proximity relationships:** 
* **Exact**: The Orphanet entity designated by an ORPHAcode and the ICD-11 MMS code used have the same range of application, they describe the same pathological entity (The two concepts are equivalent)
*  **BTNT** (broader term to narrower term): The Orphanet entity designated by an ORPHAcode has a broader range than the ICD-11 MMS code used to represent it (ORPHAcode is broader than the ICD-11 MMS code)
* **NTBT** (narrower term to broader term): The Orphanet entity designated by an ORPHAcode has a narrower range than the ICD-11 MMS code used to represent it (ORPHAcode is narrower than the ICD-11 MMS code)
* **ND** (not yet decided or unable to decide): is reserved for complex cases when the alignment cannot be qualified by any of the existing labels (not yet decided/unable to decide)
	 
**Specificity relationships:**  
* **Specific code**: The Orphanet entity designated by an ORPHAcode corresponds specifically to one or several specific ICD-11 main term(s) in the MMS and has specific MMS code(s) (ORPHAcode has its own code in the ICD-11 MMS)
* **Index term**: The Orphanet entity designated by an ORPHAcode corresponds to a term in the ICD-11 Foundation that does not have its own code in the ICD-11 MMS (Orphanet entity listed in the ICD-11 Foundation)
* **Attributed code**: The Orphanet entity designated by an ORPHAcode has no matching terms at all in ICD-11 and the ICD-11 MMS code assigned corresponds to the closest entity according to Orphanet’s rules used (ICD-11 MMS code attributed by Orphanet)

### ICD-11 examples
1. _Alexander disease (ORPHAcode:58)_ aligned to 8A44.2 in the MMS and 2023359698 in the foundation, Relation: Exact specific code -> Orphanet entity is displayed in the ICD-11 MMS terminology. Exactly the same concept.  
 
2. _Rheumatic fever (ORPHAcode:3099)_ aligned to 1B40-1B41 in the MMS and 2058300982-535094176 respectively in the foundation, Relation: BTNT specific code 
-> Orphanet entity is broader (=BTNT) than the ICD-11 MMS entity but they include the same concept (=specific code).    
 
3. _Systemic monochloroacetate poisoning (ORPHAcode:90069)_ aligned to NE61 in the MMS, Relation: NTBT attributed  
-> Orphanet entity is included in a broader entity (=NTBT) in the MMS and does not exist in the ICD-11 foundation. Orphanet has attributed an ICD-11 code to the closest concept. 
 
4. _Kennedy disease (ORPHAcode:481)_ aligned to 8B61.4 in the MMS and 1604214898 in the foundation, Relation: NTBT index term 
-> Orphanet entity is included in a broader entity (=NTBT) in the MMS but displayed in the alphabetical index (i.e. ICD-11 MMS search toolbar) meaning that the entity exists in the foundation with a specific URI (=index term). 

# [SNOMED-CT](https://www.snomed.org/)
SNOMED-CT, as for “**Systematized Nomenclature of Medecine Clinical Terms**”, is a comprehensive, multilingual clinical healthcare terminology that enables the representation of clinical content in electronic health records and is currently used in more than eighty countries.  
 
Orphanet, in collaboration with SNOMED-CT, publishes every year in October a [mapping files](https://www.orphadata.com/alignments/) on Orphadata, following an in depth validation process of all alignments between ORPHAcodes and SNOMED-IDs. 

* SNOMED-CT is not a terminology dedicated to code rare diseases and it does not include any mention to specify if a given disease is rare or not. 
* Rare diseases included in SNOMED-CT do not have a dedicated classification of rare diseases for data aggregation but are mixed together with non-rare diseases. Therefore, using only SNOMED-CT to code rare patients will not allow to retrieve any specific rare disease data nor to make any specific statistical analysis on rare diseases.
* Interoperability with other systems that does not use SNOMED-CT and registers of rare diseases (using ORPHAcodes) is not granted just by using SNOMED-CT codification. 
 
About the collaboration process: 
1. ORPHANET is the only existing medical terminology dedicated to Rare Diseases. Orphanet produces the Nomenclature of rare diseases following the evolution of knowledge in the research and clinical literature and by consulting experts of the domain. Rare disease inclusion and modification in the Orphanet Nomenclature is evaluated by Orphanet according to standardized procedures, working with international rare disease expert networks. 
 
2. The information produced by Orphanet is transmitted to SNOMED-CT as part of an ongoing collaboration. This proposed updated information is then evaluated directly by SNOMED-CT according to their internal rules for inclusion. Because of the different inclusion criteria, a 100% equivalence between the two nomenclatures is not possible to achieve. Therefore, despite the high level of alignment between both terminologies that consents an optimal level of interoperability, the entirety of rare disease is not represented in SNOMED CT. 

### Where to find the SNOMED-CT mapping?
The SNOMED CT mappings are available on ORPHAdata website at [https://www.orphadata.com/alignments/ ](https://www.orphadata.com/alignments/) where you can find the most recent map release regrouping the _XLSX ORPHA-SNOMEDCT_Mapping_File_production_ and the release notes co-produced by Orphanet and SNOMED-CT. _Mapping files are usually released in October every year, and they are based on the July Nomenclature release of the same year._

# [UMLS](https://www.nlm.nih.gov/research/umls/index.html)
 
* The UMLS, or **Unified Medical Language System** is a set of files and software that brings together many [health and biomedical vocabularies and standards](https://www.nlm.nih.gov/research/umls/sourcereleasedocs/index.html) to enable interoperability between computer systems.
 
* ORPHAcodes are aligned with UMLS terminology with **an exact relationship**. Orphanet started a close collaboration with UMLS to update and increase the number of alignments by the end of 2023.

### Is it possible to convert OMIM and HPO directly to ORPHAcode?
* Orphanet database of RD is annotated with the **Human Phenotype Ontology (HPO)** terms, a standardized and controlled terminology covering phenotypic abnormalities in human diseases. The description of RD by HPO terms can be found on [Orphanet](https://www.orpha.net/consor4.01/www/cgi-bin/Disease_HPOTerms.php?lng=EN) and [Orphadata](https://www.orphadata.com/phenotypes/).

* The mapping between **Online Mendelian Inheritance in Man (OMIM)** and Orphanet is not fully possible. Indeed, alignment is qualified following 3 different relationships: exact, NTBT (narrower term to broader term) or BTNT (broader term to narrower term). The direct conversion is only possible for the **exact mapping**. On the Orphanet website, you can use the search tool using an OMIM number. The output will give you all the ORPHAcodes linked to this OMIM number.



