# Project: Functional genetic diversity of carbon cycling microbes in soils through captured metagenomics <br>

*  design of probes, in total 120476 probes targeting extracellular enzymes in C-cycle <br>
*  we have 90 samples/metagenomes <br>
* sequencing on one lane on the Illumina HiSeq 4000 system in paired-end mode (2X150bp) <br>
* all metagenomes were submitted to MG-RAST online tool <br>
* forward and reverse reads were merged with PEAR, the average length is 196bp <br>
* merged sequencing reads were aligned against the custom protein reference database, that was used for the design of oligonucleotide probes, with DIAMOND algorithm <br>
* matrix for all samples and families was generated, following parameters were used: identity:60%, average alignment length: 50 (read length is 196), E-value=1e-10 <br>
* additionally, eggNOG-mapper was used on all merged reads to obtain taxonomic and functional annotations (output files are in Uppmax) <br>
