
# Data December 2022
## Data sources:
**1) UFIS** (handmade xml in FHIR format, [UFIS](https://ufisbrowse20220824144527.azurewebsites.net/); [extracted data](https://github.com/unicom-project-eu/source-data/tree/main/ufis/extracted)):
* Sweden (268 medicinal products; there should be some more xml-s in the NCA that were not uploaded to UFIS)
* Estonia (34 medicinal products)
* single entries from AT (1 product, full DADI data), UK (4 products), FI (1 product), PT (1 product). 

**2) Database 6.1 ([link](https://unicom.datawizard.it/fhir/swagger-ui/))** 

* Italy (5388 packages; included in Excel data)
* Belgium (33 packages; included in Excel data)

**3) Excel/CSV ([link](https://github.com/unicom-project-eu/source-data/tree/main/Data%20As%20Is))**
* Portugal (1214 medicinal products; 1636 packages). The winner of the prettiest Excel contest. See progress in UNICOM IG [issue](https://github.com/hl7-eu/unicom-ig/issues/82).
* Estonia (new data, see progress in UNICOM IG [issue](https://github.com/hl7-eu/unicom-ig/issues/67)).

**The following Excels are not considered final by WP8:**
* Greece (239 of packages). Newest version unchecked.
* Italy (9966 of packages?). See progress in UNICOM IG [issue](https://github.com/hl7-eu/unicom-ig/issues/77).
* Finland (5702 packages)
* Belgium (33 packages) 

**4) Other or Unknown**
* Norway (xls should be somewhere. Export from legacy database. Manually enhanced, PhPIDs added)
* Norway [SAFEST FHIR API](https://simplifier.net/guide/SAFEST-implementation-guide/SAFEST-implementation-guide-L1/FHIR-API.page.md?version=current)_ More or less ISO IDMP compatible output.
* Austria provides FHIR data directly to the NCP (ELGA, [ASP Liste](https://wiki.hl7.at/index.php?title=ASP_Liste) starting ~March 2023)
* Finland provides data directly to the NCP
* US - unknown (should be xls somewhere?)

## Data Quality (IDMP compatibility)  

Quality of data is validated by [UNICOM FHIR Implementation Guide](https://build.fhir.org/ig/hl7-eu/unicom-ig/branches/mpd-r4b/regulatory.html), which is based on EMA IG. Please see the IG section [Known Issues](https://build.fhir.org/ig/hl7-eu/unicom-ig/branches/mpd-r4b/issues.html) for technical considerations. 

### Existing data 
**NB! Estimation based on the export file, not the source system!**
There is no good way to estimate the IDMP-readiness of the data before importing it seeing if all the links add up to good-quality IDMP-data. Certain shortcomings are easy to overcome with technical solutions. Some other problems are impossible to detect without manual validation. It would be fair and more useful to rate the quality of data at the destination system.  

However, prelimenary results:

* UFIS (Estonia, Sweden). Very high IDMP compatibility; fully structured; SPOR codes; reference strength (and substance); manual submission (=> sporadic errors).
* DB6.1. Basic IDMP compatibility, some technical import errors (will be fixed), end result dependant on source data quality.

* Portugal. Very high IDMP compatiblity; fully structured; SPOR codes; manual/automatic (not sure).
* Finland. Weak/medium IDMP compatibility; mostly structured; reference strength mostly present (no substance); SPOR and EDQM codes; automatic.
* Greece. Need to see the new file to estimate.
* Italy. Medium IDMP compoatibility; mostly structured; strength and reference strength are the same, but different substance; EDQM codes. Data incomplete for liquids and complex packaging.

# Use of Data
## Countries eHDSI/UNICOM piloting

**Countries piloting under eHDSI/UNICOM:**
- Finland (also in WP4). Local NCP db solution.
- Portugal (also in WP4). Local NCP db solution. 
- Italy. Local proprietary db.

**Countries probably piloting under eHDSI/UNICOM:**
- Greece
- Austria (also in WP4). Local NCP solution. 

**Possible other candidates:**
- Sweden (also in WP4)
- Ireland (also in WP4) 

(Full table from Anderson with distinction between PS and eP/eD and wave numbers)

## List of Deliverables/Tasks
- T8.1 Link between IDMP (PHPID-SET L4) and international drug classifications. Data from a reasonable number of countries, good quality data needed.
- T8.2 (IDMP and Big Data) also a broad collection of countries for the 4S would be needed. It will be used for Cross national comparison of the therapeutic arsenal (diversity of MP, MPP and PHP). and for a pharmaco-epi study on diclofenac cardiovascular safety (depending on the type of salt) in CONCEPTION databases
- T8.3 patient facing APP with IT, GR, US, and we have done the necessary effort to collect drug data for full batches of products for 4 substances (minimal data set 4S4C).  Here we have to work with the quality of the data as it is, and be prepared to do a lot of manual work to bring it up to sufficient level of maturity. 
* D8.5 Patient-Facing App Ecosystem and Repository of Reusable Components (M42)
* D8.6 Demonstration of Patient Empowerment App (M47)

- D6.2 Substitution component (all PPL, starting from 4 substances, at least 2 countries)

- D9.3 Specification(s) and delivery technology for IDMP data delivery from NCA to MPD (data requirements to be discussed)

Not in DoA:
PHPID creation 

Related:
D4.12 : Prototype presentation of ISO IDMP compliant datafeeds to eHealth consumers [42]
D4.14 Delivery of selected ISO IDMP medicinal product data for cross-border pilots
