## What is the format and mean of an ORPHAcode?
* **ORPHAcodes should be written: ORPHA:XXX** _e.g. ORPHA:355 Gaucher disease._
The format of the ORPHAcode has **no clinical meaning**. The ORPHAcode is a random and never re-used number automatically assigned by the Database to every newly created entity. Shorter digits ORPHAcodes were created earlier in the lifespan of the Database and longer digits ORPHAcodes correspond to more recent creations.
* **ORPHAcodes are unique**, and every clinical entity is attributed a **single and unique ORPHAcode**. However, some names looks like very similar, as they are variants or subtypes, and may make it seem like multiple codes exist for the same disorder (_e.g. Charco-Marie Tooth subtypes_). In order to identify the ORPHAcode that better suits your coding situation, you can refer to the classification level (i.e. Group of disorders, disorder or subtypes of disorder) and/or read the ORPHAcode’s definition and/or browse the Orphanet classification.

# Orphanet Nomenclature update
The Orphanet nomenclature of Rare Diseases is updated on a **daily basis**. However, to ensure continuity in the coding process of RD, the Orphanet nomenclature files for coding are delivered on an annual basis, in July. The previous versions stay available on the [RD-CODE GitHub](https://github.com/orphanet-rare-diseases-issues/RD-CODE) project as well as the change logs.

![Numbers_clinicalentities_June 2023](https://insermfrance-my.sharepoint.com/:i:/g/personal/marie-cecile_gaillard_inserm_eu/EY918ovBAiNDveXTwRlLi-8BLsFMLHzkO8y8p_ZtS_mZ_w?e=Oy3BcW)

## How can we be reassured that an ORPHAcode is up to date?
The Orphanet Nomenclature knowledge base is manually curated according to the most up to date clinical literature and is updated on a daily basis. The Orphanet Nomenclature Pack, however, is released once per year in July, therefore reflecting the state of the art of the Orphanet nomenclature at that precise time. If you think that an ORPHAcode coming from the nomenclature pack is not up to date, we suggest to look at the website to see if changes have been made by the Orphanet team. If you still think that an Orphanet entry is not up to date after looking at the website, we invite you to reach to us, and our team will be happy to re-analyze the concerned entity and eventually consult experts from the field.
## Who is updating the nomenclature or an ORPHAcode to the Orphanet database?
Propositions for the creation/modifications of ORPHAcodes are documented according to the most up-to-date literature by Orphanet Information Scientists (IS) with a medical/scientific background. These suggestions are then validated on a monthly basis by the Orphanet medical and scientific committee, composed by medical doctors and IS. When the committee is not able to make a clear decision based on the literature, medical experts of the field are consulted.
## When the Nomenclature Pack is updated?
The Nomenclature pack is **updated once a year, in July**, to ensure stability and continuity of coding, as well as to facilitate updating in the health systems through versioning. July was chosen to allow users to manage this versioning before the actual implementation which often takes place at the end of the year.
This decision was taken during the [RD-ACTION project](https://www.rd-code.eu/faq/www.rd-action.e), by a working group that has produced Guidelines for coding with ORPHAcodes (lead by the 3 stakeholders from the countries where ORPHAcodes are implemented: DIMDI now Bfarm in Germany, APHP In Paris and Veneto Region in Italy). It was a consensus decision that accommodates most of national situations involved in the discussions. These guidelines are being updated by the same working group in the new [RD-CODE project](https://www.rd-code.eu/faq/www.rd-code.eu), DO NOT HESITATE TO SHARE YOUR FEEDBACK with them.

# ORPHAcode creation 
## Why Orphanet does not create ORPHAcodes for "non-specific" phenotypes? (Use case of Intellectual disabilities syndromes)
Non-specific clinical features such as developmental delay, speech disorders, intellectual disability (ID) and non-specific dysmorphic facial features, even in the presence of a genetic diagnosis, do not automatically grant the creation of a new syndrome in Orphanet, even if the non-specific phenotype is rare. 

This is why the code '**_Non-specific syndromic intellectual disability_', ORPHA:528084** has been created in Orphanet, to group those genes that present with ID but do not have a specific and clinically clearly recognisable phenotype. This is different in the case of a specific facial dysmorphism, that renders the disorder clinically recognisable.

More and more with the use of genetics and deep sequencing technologies, new “diseases” that are linked to mutations in specific genes are defined, but other than intellectual disability and a handful of unspecific signs have nothing in common. Unfortunately, there is no global consensus on how to treat the discovery of those “new diseases”. 
There is a genetic approach that is in favor of the interpretation '1 gene = 1 disease'. 
However, a more clinical oriented approach, that respects the notion of disease endorsed by the WHO, is in favor of considering '**1 clinically recognizable phenotype = 1 disease**'. 
In Orphanet we firmly believe that all diseases should be defined as clinically recognisable entities, and more so when we consider the unequal access to genetic diagnostic methods worldwide.

In order to objectify the decision of when to link the gene(s) to a specific or non-specific ID entity, Orphanet has developed a decisional diagram to assist in the process. This diagram defines syndromic IDs by the presence of congenital malformations, dysmorphic features and/or specific phenotypes (_e.g. sensorineural deafness, obesity, etc._). 
Syndromic ID entities are considered specific if the combination of recognisable congenital anomalies and dysmorphic or specific features are described in at least 30% of reported patients (with a minimum of 2 patients). 
**However, specific facial dysmorphic features when reported should be interpreted cautiously taking into consideration the variable facial features of the background population.**
The decisional diagram can be accessed in the [Orphanet's genes procedure](http://www.orpha.net/orphacom/cahiers/docs/GB/Orphanet_Genes_inventory_R1_Ann_gen_EP_02.pdf) which will be published soon.

## Are non genetic diseases classified by ORPHAcodes?
Orphanet repertories all rare diseases, defined according to the European legislation with a prevalence threshold of not more than 5 affected persons per 10 000 (_Regulation (EC) N°141/2000 of the European Parliament and of the Council of 16 December 1999 on orphan medicinal products_). Orphanet includes both **genetic and non-genetic rare diseases**. [As of July 2022, there are 6227 rare disorders in the Orphanet database, 73% of which are genetic disorders].

# ORPHAcode inactivation
## **Why can’t I find an ORPHAcode anymore?**
The Orphanet nomenclature of Rare Diseases evolves continuously according to knowledge development. Three situations can explain the removal of an ORPHAcode from the Orphanet nomenclature:
* The disease is no longer rare in Europe; (In the EU, a rare disease, is one that affects no more than 1 person in 2,000).
* Two diseases initially separately described are now recognized as a unique entity. One of the ORPHAcode is deprecated, the second is kept in the nomenclature. Orphanet stores this relationship for a better traceability;
* The entity has been obsoleted for upkeep purposes (duplicates or categories that are not used anymore to organize the Orphanet classifications). Whenever possible, Orphanet suggests an ORPHAcode in use in replacement.

In any case, the inactive ORPHAcodes are still available in the Orphanet nomenclature files along with the ORPHAcode suggested in replacement (when available).

## **What is the difference between obsoleted and deprecated entities?**
* The ORPHAcode is deprecated when the phenotype was initially considered as an independant diagnosis, but it now considered as part of another diagnosis as a result of the evolution knowledge. The deprecated ORPHAcode is removed from the Orphanet nomenclature of Rare Diseases. However, it is kept in the Orphanet nomenclature files along with the ORPHAcode to be used in replacement (« moved to » relationship).
_Example: ORPHA:98836 Bilineal acute leukemia, initially recognized as a unique and separate entity, is now part of ORPHA:530995 Mixed phenotype acute leukemia according to the 2016 revision to the World Health Organization classification of myeloid neoplasms and acute leukemia._

* The ORPHAcode is obsoleted for upkeep purposes encompassing exact duplicate of another existing clinical entity, unclear entity that connot be precisely characterised, only one published case in the litterature, or organisational category that is no longer in use. In case of duplication, a relationship is provided between the obsoleted ORPHAcode and the ORPHAcode retained in the Orphanet nomenclature (“referred to” relationship). Otherwise, a relationship between the obsoleted ORPHAcode and an active ORPHAcode is suggested only if relevant.
_Example: ORPHA:480773 Fibular aplasia-tibial campomelia-oligosyndactyly syndrome is obsoleted because it duplicates ORPHA:2492 FATCO syndrome, that is the ORPHAcode of replacement._

_Of note: on orpha.net, for deprecated and obsoleted entities a text informing the users that the entity has been excluded from the Orphanet nomenclature and has been respectively 'moved to' or 'refered to' a new code is visible at the bottom of the page._
In any case, it belongs to the user to make sure that the ORPHAcode of replacement (target ORPHAcode) is adapted to setting.

## What happened to diseases & associated data that "disappear" from Orphanet webpage?
Indeed, Orphanet entities can be inactived for different and justified reasons (Obsolescence, deprecation or non-rare) and associated data are then unlinked from the entity since they are considered out of the Rare Diseases scope.
Orphanet does not provide list of inactivated entities each year. To overcome this need we suggest to work with different files that can be used independently or in combination:
* Information Scientists (IS) could go through the ‘[CR total RM](https://network.orphanet.org/disease-meeting-total-report-files/)’ file they can access on ONW to find detailed information about the reason(s) for inactivation and then transmit specific information to expert center (or user, patient organisation, registry...)
* Anyone can extract ‘[Nomenclature Pack](https://www.orphadata.com/pack-nomenclature/)’ file and use excel filters to track changes over time and create a 'differential file' upon request.
* IS can also extract ‘PatAls’ file from Plator tool and use Excel filters, for which a recent training has been provided [IS tools for Orphanet](https://network.orphanet.org/training-sessions-2023/).

## If an entity in the ORPHA nomenclature is classified as "moved to" are we allowed to still use the ORPHAcode of this entity?
If an entity has been deprecated it means there was an evolution of scientific knowledge (based on recent literature) and Orphanet assessed that the current representation is no longer accurate and a disease initially recognized independently is now described as part of another disease. Thus, the corresponding ORPHAcode has been inactivated and a relationship 'moved to' is applied toward the target entity. The deprecated code should not be used anymore and the target ORPHAcode is the one recommended to use.


