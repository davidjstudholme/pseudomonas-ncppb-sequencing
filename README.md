# Genome-resource census of NCPPB *Pseudomonas* records

This project reconciles historical National Collection of Plant Pathogenic Bacteria (NCPPB) catalogue records with NCBI BioSample and assembly metadata and PhytoBacExplorer records. It is a metadata census, not a completed genome-based taxonomic reassessment.

## Historical archive at a glance

| Resource | Count |
| --- | ---: |
| BioSample UID inventory | 10,437 unique identifiers |
| BioSample–assembly link table | 1,380 unique BioSamples |
| Link-table records marked YES | 833 |
| Link-table records marked NO | 547 |
| NCPPB mapping table | 1,325 distinct collection identifiers |

![Historical link-table accounting](docs/figures/link-table-accounting.svg)

The figure describes the archived link table only, not sequencing coverage of the whole collection. The three inventories have different scopes. See [audit](ARCHIVE_AUDIT.md).

## BioProject PRJNA1437286

These two complete genomes are documented in the [central assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/PRJNA1437286-pseudomonas) under [PRJNA1437286](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1437286). This cross-reference leaves the historical counts above unchanged.

| NCPPB | Name in NCBI assembly record | BioSample | Complete genome |
| --- | --- | --- | --- |
| 3063 | *Phytopseudomonas flavescens* | [SAMN56502586](https://www.ncbi.nlm.nih.gov/biosample/SAMN56502586) | [GCA_062052472.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_062052472.1/) |
| 3693 | *Pseudomonas ficuserectae* | [SAMN56502587](https://www.ncbi.nlm.nih.gov/biosample/SAMN56502587) | [GCA_062052470.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_062052470.1/) |

[LPSN](https://lpsn.dsmz.de/species/phytopseudomonas-flavescens) lists *Pseudomonas flavescens* as the original name of *Phytopseudomonas flavescens*. NCPPB 3063 is the type strain. Both names refer to the same collection record here.

## Directory guide

| Directory | Contents |
| --- | --- |
| [01_biosamples_metadata](01_biosamples_metadata/) | NCBI Entrez Direct retrieval and Perl metadata parsing |
| [02_ncppb_catalogue](02_ncppb_catalogue/) | Historical catalogue export and extraction |
| [03_audit](03_audit/) | Historical identifier reconciliation and mapping |

## Research context

The scientific rationale is to clarify the relationship between historical collection records, sample registrations and public genome resources. NCBI Entrez Direct supports database retrieval and linking ([NCBI documentation](https://www.ncbi.nlm.nih.gov/books/NBK179288/)); Perl scripts preserve the historical metadata processing. PhytoBacExplorer provides an additional source of comparative metadata. Exact software versions and retrieval dates require review.

- [Archive audit](ARCHIVE_AUDIT.md)
- [Research roadmap and manuscript plan](RESEARCH_ROADMAP.md)
- [Research handover](RESEARCH_HANDOVER.md)
- [Central assembly catalogue](https://github.com/davidjstudholme/assembling-bacterial-genomes)
- [Separate NCPPB Xanthomonas reassessment](https://github.com/davidjstudholme/ncppb-xanthomonas)

Registration alone does not demonstrate sequencing, and a missing assembly link is not evidence that an isolate has never been sequenced.

## Exeter sequencing QC

[Exeter project 12037](https://github.com/davidjstudholme/assembling-bacterial-genomes/tree/main/exeter-12037-12297) reports the following values for numeric labels matching these collection numbers. The links are provisional. The reports alone cannot tie a read set to a specific deposited assembly.

| NCPPB number | Raw Illumina R1 (million) | Q30 bases after filtering (%) | Nanopore yield (Mb) | Read N50 (bp) |
| --- | ---: | ---: | ---: | ---: |
| 3063 | 12.7 | 97.5 | 3104 | 6904 |
| 3693 | 8.8 | 97.8 | 2468 | 8114 |

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
