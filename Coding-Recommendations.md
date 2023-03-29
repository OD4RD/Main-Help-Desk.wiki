## With what level of detail should I code the diagnosis of a patient?
We recommend to code the diagnosis of a patient with the most precise code available at the level **“disorder” or “subtype of disorder”**. 

Of note, whichever granularity you decide to choose between the two levels, the “disorder” level is the one recommended as the **aggregation level** for statistical purposes and data sharing across Europe. On the other hand, we strongly advise against using the “group of disorders” level for coding confirmed diagnosis. This practice is tolerated for coding non confirmed diagnosis if a diagnosis assertion option is available in the coding system. However, the group code will need to be replaced by a disorder code when investigations are concluded. 
Orphanet classification can be visualised in:
* Orphanet website [Orphanet website classification](https://www.orpha.net/consor4.01/www/cgi-bin/Disease_Classif.php?lng=EN). 
* Data Vizualisation tool [DataViz Tool](https://dataviz.orphacode.org/) is recommended for a friendlier visisto select the appropriate level of classification. 
* Recommendations for coding can be found at [Guidance for Coding](https://www.orphadata.com/orphanet-nomenclature-for-coding/).

# Elements to consider while answering questions about the use of more than one ORPHAcode:

1. **ORPHAcodes describe diagnosis**, not patients; they are not meant to be used as phenotypic descriptors and their correct usage allows to perform reliable statistical analysis and to generate data on Rare diseases. ORPHAcodes can be complemented with other terminologies, and it is very important that a coding system includes the use of other descriptors (such as HPO, Genetic info, etc), even within a specific descriptive text field.
2. If patients are effectively affected by two or more independent diseases, it's fine to code them with 2 or more ORPHAcodes, but if instead they are affected by a single disease and coders are using ORPHAcodes as phenotypic descriptors, this use is strongly discouraged. 
* **It is improprer to use a code for an isolated malformation to describe a patient with a multisystemic disease**
* **This incorrect usage misrepresents/overrepresents certain diseases, compromising data reliability**
3. Eventually give an **example** (_e.g. Trisomy 21 + anorectal malformation_)
4. Use the **RD-CODE guidelines** to support your claims and show what is officially recommended.

# [RD-CODE](https://www.rd-code.eu/) official guidelines
## How to code undiagnosed rare diseases patients using ORPHA:616874?
In the frame of the RD-CODE project, **undiagnosed patients** have been defined as patients for whom no clinically known disorder could be confirmed by a RD expert center after all reasonable efforts to obtain a diagnosis according to the state of the art and diagnostic capabilities available.

3 recommendations have been assessed  [RD-CODE guidelines for coding undiagnosed patients](http://www.rd-code.eu/wp-content/uploads/2022/02/D5.2_RDCODE_VF2021_FV.pdf): 

* Whenever possible, capture the diagnostic assertion for all RD cases. Use the options “Suspected rare disease”, “Confirmed rare disease” and “Undetermined diagnosis”. 
* **Use the new code: [ORPHA:616874](https://www.orpha.net/consor/cgi-bin/OC_Exp.php?lng=EN&Expert=616874), 'Rare disorder without a determined diagnosis after full investigation', alone or in addition to the diagnostic assertion. Provide a phenotype and a genotype description of undiagnosed patients, especially in registries.**
* In registries, each undiagnosed patient should be described by its phenotype, using HPO. When available, the genotype should be associated to help future diagnosis, using HGVS. Additional phenotypic descriptors could be used (_i.e. ICD, SNOMED, Orphanet categories, etc_) as well as genetics descriptors (using a system generally recommended to describe genetic or genomic anomalies).

_Note: ORPHAcodes should never be used as phenotypic descriptors. Hence as mentionned 'Orphanet categories' or Group of Disorders should be mentioned as a complementary information only if RD experts can restrain the diagnosis orientation to a single system or medical specialty (e.g. not in a multisystemic syndrome context)_