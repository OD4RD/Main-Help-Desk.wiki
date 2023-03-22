**The Orphanet nomenclature is aligned with other international terminologies and reference databases (including ICD-10, ICD-11, SNOMED-CT, OMIM, UMLS, MeSH, MedDRA, and GARD) in order to enable interoperability between different Health Information Systems (HIS).**

# International Classification of Diseases (ICD), WHO
Healthcare Information Systems worldwide predominantly use the **ICD** terminology,  produced by the **World Health Organization (WHO**), for coding purposes. 
Orphanet Nomenclature and ORPHAcodes are progressively implemented in European rare disease registries and HIS. Alignments between the two terminologies enable interoperability helping to standardise the coding of rare diseases in all HIS, facilitating the identification of rare disease patients and allowing for a refined epidemiological surveillance of rare diseases thanks to improved data retrieval and analyses.

Specifically, ICD-10 and ICD-11 mappings are managed by a dedicated information scientist in the Orphanet Coordinating team at INSERM, US-14 (Paris, France), under the supervision of the Orphanet Scientific Director. 
When a double validation is performed, a mention _“Validated”_ is attributed to the specific mapping (not visible on the website page but available on OrphaData). On the other hand, the mention _“Not yet validated”_ means that the coding is provisional and has been checked by only one medical expert within Orphanet. 
_In both cases, if a misalignment is detected, you can contact us here https://github.com/OD4RD/Main-Help-Desk/issues/new/choose. The project manager will analyse your request and if needed, perform the modification._

![alignements-ICD_March2023](https://user-images.githubusercontent.com/104562554/226891852-843b6928-5397-4241-a9cd-3fd4a8eb4357.png)

NB: Some percentages may appear abnormally low for different reasons:
* Orphanet’s mapping rules are adapted according to the targeted terminology.
(e.g. Orphanet/SNOMED-CT collaboration only aims to align exact concepts; In ICD-10 mapping, group of disorders registered on Orphanet are only aligned with an exact relationship.)
* Ongoing alignment process 
(e.g. Orphanet/WHO collaboration for rare diseases implementation in ICD-11) 
 
We will do our best to publish updated procedures on the Orphanet website and gather some key points here for the GitHub community! 

## [ICD-10](https://icd.who.int/browse10/2019/en)

Rare diseases of the Orphanet nomenclature have been aligned to, or attributed, a code from the World Heath Organization’s International Classification of Diseases, 10th edition (ICD-10). 
Orphanet uses the following annotation system to define the nature of the correspondance between an ORPHAcode and the associated ICD-10 code(s): 

**Proximity relationships:** 
* **Exact**: The Orphanet entity and the ICD-10 code have the same range of application, they describe the same pathological entity 
*  **BTNT** (broader term to narrower term): The Orphanet entity has a broader range than the ICD-10 code used to represent it 
* **NTBT** (narrower term to broader term): The Orphanet entity has a narrower range than the ICD-10 code used to represent it 
* **ND** (not yet decided or unable to decide) is reserved for complex cases when the alignment cannot be qualified by any of the preceding labels 
	 
**Specificity relationships:**  
* **Specific code**: Indicates that the Orphanet entity match with an ICD main term that has its own code in ICD-10 
* **Inclusion term**: Indicates that the Orphanet entity match with an ICD term that does not have its own code, but is rather displayed in the ICD-10 tabulated list under the code and main term. 
* **Index term**: Indicates that the Orphanet entity match with an ICD term that does not have its own code and that is only displayed in the Alphabetical Index. 
* **Attributed code**: Indicates that the Orphanet entity has no matching term at all in ICD-10 and the ICD-10 code of its closest corresponding entity according to Orphanet’s rules is used. 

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

### About ICD-10-clinical modification (ICD-10-CM) 
ICD-10-CM codes are more granular than ICD-10 and can provide more information about patient care (ambulatory, expanded injury codes, combination codes for diagnosis/symptoms, etc). This classification has been authorised but is country-dependent  and not produced by WHO. Orphanet, as an international classification for rare diseases, aligns ORPHAcodes only with other international medical classification codes. We understand that countries needed to update ICD-10 over time while waiting for ICD-11 release, but it is technically impossible to align ORPHAcodes with all the country-specific ICD-10 systems that have been created. Our general advice is to use the ICD-10 source alignment provided by Orphanet to help you to find the right group and refine it step by step.  



# SNOMED-CT
Official coding recommendations and collaborative work letter between NIH (SNOMED-CT) and Orphanet (ORPHAcodes) will be released soon.
## Where to find the SNOMED-CT mapping?
The SNOMED CT mappings are available on ORPHAdata website at [https://www.orphadata.com/alignments/ ](https://www.orphadata.com/alignments/)where you can find the most recent map release regrouping the XLSX ORPHA-SNOMEDCT_Mapping_File_production and the release notes co-produced by Orphanet and SNOMED. Mapping files are usually released in October every year, and they are based on the July Nomenclature release of the same year.

# ICD-10 medical terminology

## Where can I find ORPHAcodes-ICD-10 mappings?
If you are looking for a particular disease, you can search for it on the Orphanet website where related codes in other terminologies, including ICD-10, are displayed on every disease page. If you want to know more about the semantic relationships between ORPHAcodes and ICD-10 codes, you should either download the [Orphanet nomenclature files for coding](http://www.orphadata.org/cgi-bin/ORPHAnomenclature.html), use the [API](https://api.orphacode.org/), or browse the [Orphanet datavisualisation tool](https://dataviz.orphacode.org/).

## The ICD-10 code that the clinician is using is not the same that Orphanet has mapped to
Orphanet tries to align ORPHAcodes to their best corresponding ICD-10 code, taking into consideration the main manifestations of a rare disease. However, every patient can show a different set of manifestations within a disease and an ICD-10 code is assigned to a patient also depending on the reason why the patient is visiting the hospital in the first place (therefore not necessarily corresponding to the patient’s main rare disease diagnosis). This is why, the ICD-10 code assigned to a patient in a specific context might not exactly correspond to the one reported in Orphanet. If, however, you think that an ORPHAcode is aligned to a wrong ICD-10 code, you can report it to Orphanet and it will be reviewed and eventually corrected.
# ICD-11 Rare Diseases implementation & transcoding files