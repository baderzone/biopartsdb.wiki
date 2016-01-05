## BioPartsBuilder design file

## BioPartsDB oligo files
The system requires a Comma Separated Values (CSV) file with the following columns.
1. Part Name: arbitrary alpha numerical name
2. Feature: biological part type. (e.g. promoter, CDS, rRNA). It is recommended to use sequence ontology to report this field.
3. Organism: latin name. (e.g. Saccharomyces cerevisiae)
4. Chromosome
5. Start: start position 
6. Stop: stop position
7. Strand (1 or -1)
8. Sequence

Each row is a biological part.

## BioPartsDB sequencing reports