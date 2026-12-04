# DS310-Project-Proposal
Dataset Description:

This dataset was downloaded from the EMBL-EBI Antimicrobial Resistance Portal. It contains information about antibiotic resistance phenotypes, resistance-associated genes, and bacterial sample characteristics.

Research Question: What factors are associated with ampicillin resistance in *Escherichia coli* isolates?

Data Source:  https://www.ebi.ac.uk/amr/

Original Dataset: 1,191 rows and 51 variables.

Cleaned Dataset: For my project, I kept only the *Escherichia coli* records and removed the one intermediate record and the one repeated sample. The cleaned dataset (`amr_ecoli`) has 1,174 rows and 12 variables: resistance, antibiotic, species, gene, identity, biosample, host, source, country, year, geographical_region, and measurement.


The original data contain combined antimicrobial resistance phenotype and genotype records. Each row represents a resistance record linked to a bacterial sample and genetic annotation.

Every column name in the file starts with `pheno_geno_merged-`. The table below leaves that part out.


## Variables

| Variable | Description |
|:---|:---|
| `antibiotic_name` | Name of the antibiotic tested. All records are ampicillin. |
| `resistance_phenotype` | Ampicillin resistance result: resistant, susceptible, or intermediate. This is the response variable. |
| `gen_measurement` | Reported lab test result, such as "<= 4 mg/L". It is mostly an MIC (Minimum Inhibitory Concentration) in mg/L, and many values are cutoffs and not exact numbers. |
| `BioSample_ID` | Unique ID of the bacterial sample. |
| `assembly_ID` | GenBank ID of the sample's genome assembly. |
| `genus` | Genus of the bacterium. |
| `species` | Name of the bacterial species. |
| `organism` | Full name of the organism. |
| `taxon_id` | NCBI taxonomy ID of the organism. |
| `isolate` | Name the submitter gave the isolate. |
| `host` | Host the sample came from, such as Homo sapiens or "other (non-clinical isolate)". |
| `SRA_accession` | ID of the sequencing data in the Sequence Read Archive. |
| `laboratory_typing_method` | Lab method used to test susceptibility: broth dilution, agar dilution, or disk diffusion. |
| `platform` | Automated testing instrument, when reported. |
| `ast_standard` | Standard used to decide resistant or susceptible: CLSI, EUCAST, or EU. |
| `gen_antibiotic_ontology` | Antibiotic Resistance Ontology term and link for the drug. |
| `region` | Sequence in the genome where the resistance element was found. |
| `region_start` | Start position of the element on that sequence, in base pairs. |
| `region_end` | End position of the element on that sequence, in base pairs. |
| `strand` | DNA strand the element is on (+ or -). |
| `id` | ID of the assembly feature where the element was found. |
| `gene_symbol` | Gene that carries the resistance-associated mutation. |
| `amr_element_symbol` | Exact mutation found in the gene. |
| `element_type` | Type of element detected. All records are AMR. |
| `element_subtype` | Subtype of element. All records are POINT. |
| `class` | Drug class the element affects. All records are MULTIDRUG. |
| `subclass` | Drugs the element is linked to. |
| `split_subclass` | The drug this record matches. All records are AMPICILLIN. |
| `amrfinderplus_method` | Detection method code from AMRFinderPlus. All records are POINTP. |
| `reference_accession` | ID of the reference protein the gene was compared with. |
| `reference_name` | Name of that reference protein. |
| `reference_sequence_coverage` | How much of the reference sequence the hit covers, in percent (%). |
| `reference_sequence_identity` | How closely the gene matches the reference sequence, in percent (%). |
| `gen_evidence_accession` | Supporting evidence ID. It is empty in this dataset. |
| `HMM_evidence_description` | Supporting evidence description. It is empty in this dataset. |
| `gen_annotation_link` | Link to the annotation files for the genome. |
| `annotation_tool_version` | Version of AMRFinderPlus used. |
| `annotation_tool_mode` | Mode the annotation tool ran in (Fast or Full). |
| `collection_year` | Year the sample was collected, in calendar years. |
| `host_age` | Age of the human host, in years. About 93% is missing. |
| `host_sex` | Sex of the human host. About 93% is missing. |
| `isolation_source` | Where the sample was taken from, as the submitter wrote it. |
| `isolation_source_category` | Standardized body-site category for the source. |
| `isolation_latitude` | Latitude of collection, in decimal degrees. |
| `isolation_longitude` | Longitude of collection, in decimal degrees. |
| `AMR_associated_publications` | PubMed ID of a related publication. |
| `used_ECOFF` | Whether an epidemiological cutoff was used to call the result. |
| `database` | Database the record came from. |
| `country` | Country where the sample was collected. |
| `geographical_region` | Continent-level region where the sample was collected. |
| `geographical_subregion` | Smaller region inside the continent where the sample was collected, such as South-eastern Asia. |
