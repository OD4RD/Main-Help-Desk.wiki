# How can I browse the Orphanet classifications?
The [Orphanet datavisualisation tool](https://dataviz.orphacode.org/) is a very good tool to visualise and browse Orphanet classification.
Orphanet classification is also available from the [Orphanet webpage](https://www.orpha.net/consor4.01/www/cgi-bin/Disease_Classif.php?lng=EN)

# Why should rare diseases be preferentially classified by an ORPHAcode?
Orphanet nomenclature is the only medical terminology specific to Rare Diseases. ORPHAcodes ensure that all rare diseases are visible in health information systems, by giving each rare disease its own unique traceable code, following evolution of knowledge and including all the newly described rare diseases. In other generic medical terminologies rare diseases are not flagged as 'rare' and are classified along with all the other diseases. As a result, it is not possible to answer question regarding the burden of RDs or the range of rare diseases affecting the patients in a given center/country. Moreover, implementation of ORPHAcodes provides a common language to enable interoperability of data, as ORPHAcodes are aligned with the main medical terminologies. Using ORPHAcodes allows to combine and share rare disease data across systems, such as hospitals, laboratories, biobanks and health records, allowing also cross-border sharing. Therefore, Integration of ORPHAcodes, along other medical terminologies such as ICD-10/11 is the only way to represent all rare patients in health and research information systems, allowing to gather more precise data and advocate for specific actions in the rare disease policies.

# What is the Aggregation level?
A subset of ORPHAcodes is recommended to be used for data sharing and statistical analysis at EU-level. This subset, based on the disorder level excluding groups and subtypes, establishes the “Aggregation level”. For every disorder or subtype of the Orphanet nomenclature, the aggregation level is provided in the Orphanet nomenclature file. For more details, see [here](https://www.rd-code.eu/wp-content/uploads/2020/06/Aggregation-Level.pdf).

# What does is mean Orphanet classification is multihierarchical?

# How to find the "preferential parent" of a rare disease in Orphanet classification? 
Each entity in the Orphanet nomenclature is assigned one preferred classification group reflecting the specialty or system it is more affected in the disease (or according to a set of explicit rules where no major affected system is recognisable). This is called a "**preferential parent**".  
This attribution is done by Orphanet in order to enable the sorting out of all clinical entities by medical domain, and to avoid bias counting of multi-classified entities in statistical analysis when using Orphanet datasets.  
This process is called « linearisation », and a descriptive procedure is freely available on the Orphanet website [Linearisation rules](https://www.orpha.net/orphacom/cahiers/docs/GB/Orphanet_linearisation_rules.pdf).

## How to find and access this information in the linearisation file downloadable from Orphadata [Nomenclature Pack](https://www.orphadata.com/pack-nomenclature/):  
1. Save xml file 
2. Open Excel and open xml file in xls 
3. Select Open xml ‘As a read-only workbook'
4. Then you can just save the file as an xls document 
5. When you open the xls document, you will find the ORPHAcode in the 'AD' column and **the preferential parent in the 'X' column**. 