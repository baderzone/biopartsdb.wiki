## BioPartsDB part files
The system requires a Comma Separated Values (CSV) file with the following columns.

1. **Part Name**: arbitrary alpha numerical name
1. **Feature**: biological part type. (e.g. promoter, CDS, rRNA). It is recommended to use sequence ontology to report this field.
1. **Organism**: latin name. (e.g. Saccharomyces cerevisiae)
1. **Chromosome**
1. **Start**: start position 
1. **Stop**: stop position
1. **Strand**: 1 or -1
1. **Sequence**

Each row is a biological part.

An example can be downloaded from [here](https://s3.amazonaws.com/biopartsdb-wiki/parts.csv).  This file can also be created from [BioPartsBuilder](http://public.biopartsbuilder.org)

## BioPartsDB oligo files
The system requires a Comma Separated Values (CSV) file with the following columns.

1. **Plate Name**: arbitrary alpha numerical name
1. **Well**: A01 to H12 (for 96-well plate)
1. **Part Name**: part name matching the one in the database
1. **Oligo Name**: arbitrary alpha numerical name
1. **Oligo Sequence**: DNA sequence

Each row is a well in the plate.

An example can be downloaded from [here](https://s3.amazonaws.com/biopartsdb-wiki/oligo_plate.csv)

## BioPartsDB sequencing reports
The system requires a Comma Separated Values (CSV) file with the following columns.

* **Plate Name**. It must be the same name assigned by BioPartsDB
* **Well**: A01 to H12 (for 96-well plate)
* **Sequencing QC**: PASS, FAIL, CHECK, FIXABLE, MISLABELLED

Each row is a well in the plate.

An example can be downloaded from [here](https://s3.amazonaws.com/biopartsdb-wiki/sequencing_qc.csv)