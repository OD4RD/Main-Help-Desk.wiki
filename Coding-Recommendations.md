# With what level of detail should I code the diagnosis of a patient?
We recommend to code the diagnosis of a patient with the most precise code available at the level “disorder” or “subtype of disorder”. Of note, whichever granularity you decide to choose between the two levels, the “disorder” level is the one recommended as the aggregation level for statistical purposes and data sharing across Europe. On the other hand, we strongly advise against using the “group of disorders” level for coding confirmed diagnosis. This practice is tolerated for coding non confirmed diagnosis if a diagnosis assertion option is available in the coding system. However, the group code will need to be replaced by a disorder code when investigations are concluded. Orphanet classification can be visualised in Orphanet website [Orphanet website classification](https://www.orpha.net/consor4.01/www/cgi-bin/Disease_Classif.php?lng=EN). For a friendlier visualisation, the use of the Dataviz tool [Dataviz Tool](https://dataviz.orphacode.org/) is recommended to select the appropriate level of classification. Recomandations for coding can be found at [Guidance for Coding](https://www.orphadata.com/orphanet-nomenclature-for-coding/).

# Elements to consider while answering questions about the use of more than one ORPHAcode:

1. ORPHAcodes describe diagnosis, not patients; they are not meant to be used as phenotypic descriptors and their correct usage allows to perform reliable statistical analysis and to generate data on Rare diseases. ORPHAcodes can be complemented with other terminologies, and it is very important that a coding system includes the use of other descriptors (such as HPO, Genetic info, etc), even within a specific descriptive text field.
2. If patients are effectively affected by two or more independent diseases, it's fine to code them with 2 or more ORPHAcodes, but if instead they are affected by a single disease and coders are using ORPHAcodes as phenotypic descriptors, this use is strongly discouraged. This is because:
- it is improprer to use a code for an isolated malformation to describe a patient with a multisystemic disease
- this incorrect usage misrepresents/overrepresents certain diseases, compromising data reliability
3. Eventually give an example (e.g. Trisomy 21 + anorectal malformation)
4. Use the RD-CODE guidelines to support your claims and show what is officially recommended.

# [RD-CODE](https://www.rd-code.eu/) official guidelines
## Coding undiagnosed rare diseases patients using ORPHA:616874