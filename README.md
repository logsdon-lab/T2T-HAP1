# T2T-HAP1
This repository provides the first telomere-to-telomere (T2T) reference genome assembly of the near-haploid human cell line HAP1, together with genome annotations, epigenomic profiles and resources for genome engineering. The assembly and associated datasets are available for download and interactive exploration through the UCSC Genome Browser.

## HAP1 Cell Line Background

HAP1 is a near-haploid human cell line first described in 2011, derived from the KBM7 chronic myeloid leukemia line during an unsuccessful attempt to induce pluripotency using retrovirally expressed OCT4, SOX2, KLF4 and MYC. Unlike its suspension-growing parent, HAP1 grows adherently, has a fibroblast-like morphology and lacks hematopoietic markers [PMID: [21866103](https://pubmed.ncbi.nlm.nih.gov/21866103/)]. Its genome contains a single copy of most chromosomes, with an additional approximately 30-Mb segment of chromosome 15 integrated into chromosome 19 [PMID: [25373145](https://pubmed.ncbi.nlm.nih.gov/25373145/?utm_source=chatgpt.com)]. It also contains the BCR-ABL fusion oncogene inherited from the parental KBM7 line. This near-haploid state facilitates genetic screens and genome engineering because disrupting a single allele is generally sufficient to reveal recessive phenotypes.

HAP1 cells have been instrumental in establishing genome-wide maps of gene essentiality and synthetic lethal interactions in human cells [PMID: [26472760](https://pubmed.ncbi.nlm.nih.gov/26472760/)]. More recently, HAP1 cells have become a prominent model for saturation genome editing, enabling the systematic functional characterization of thousands of genetic variants at their endogenous loci and informing the clinical interpretation of variants in disease-associated genes such as BRCA1 and BAP1 [PMIDs: [30209399](https://pubmed.ncbi.nlm.nih.gov/30209399/), [38969833](https://pubmed.ncbi.nlm.nih.gov/38969833/)].

Karyotyping was perfomed and is available [here](validation/HAP1_karyotype.pdf). 

## Genome Assembly
The telomere-to-telomere (T2T) genome assembly for HAP1 was generated using 29.1× PacBio HiFi and 52.3× ONT sequencing data. We then constructed the assembly using [Hifiasm v0.25.0](https://github.com/chhylp123/hifiasm). Short-read 37x Illumina WGS data from [Jado, J.C. et al. 2024](https://doi.org/10.1038/s41598-024-63943-7) SRA (SRR10990525) was used for quality control. All resources are available on this site.

**Genome Assembly Metrics**

| Sample ID | Version | Genome Size (Gbp) | # of contigs | Contig N50 (Mbp)| QV (Merqury) | NucFlag % accurate (HiFi) | HMM-Flagger % accurate (ONT) | # of T2T contigs | # of complete and correct centromeres |
| :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | 
| HAP1 | 1.0 | 3.08 Gb | 290 | 158.64 | 52.6961 | 99.999993% | 98.88% | 12 | 19 |

| **Sample ID** | HAP1 | 
| :------ | :------: |
| **Version** | 1.0 |
| **Genome Size (Gbp)** | 3.08 Gb |
| **# of contigs** | 290 |
| **Contig N50 (Mbp)** | 158.64 |
| **QV (Merqury)** | 52.6961 |
| **NucFlag % accurate (HiFi)** | 99.999993% |
| **HMM-Flagger % accurate (ONT)** | 98.88% |
| **# of T2T contigs** | 12 |
| **# of complete and correct centromeres** | 19 |



All centromeres except those from chromosomes 5, 10, 17, and 18 are correctly assembled.

<figure>
    <img src="QC/ideogram.hap1_v1.0.png" width="100%">
    <br>
    <figcaption>
    Ideogram depicting the alignment of HAP1 genome assembly to the CHM13v2.0 genome. 
    </figcaption>
</figure>

## Resources

### Genome Assembly

- [T2T-HAP1v1.0.fa](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/hap1_v1.0.fa)

### UCSC Track Hub

- T2T-HAP1v1.0: Hub [link](https://genome.ucsc.edu/cgi-bin/hgTracks?db=hub_7483957_hap1_v1.0&lastVirtModeType=default&lastVirtModeExtraState=&virtModeType=default&virtMode=0&nonVirtPosition=&position=chr8%3A41550000%2D49550000&hgsid=4351790055_i5vw0n5SbvMuILlRM80aIG7565NK)

### LiftOver resources  

**HAP1 to CHM13v2.0**
- T2T-CHM13v2.0 -> HAP1v1.0 [chain](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/CHM13_to_HAP1_modified.chain)
- T2T-CHM13v2.0 <- HAP1v1.0 [chain](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/HAP1_to_CHM13_modified.chain) 
- Alingment [paf](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/CHM13_to_HAP1.paf)

**HAP1 to hg38**
- GRChg38 -> HAP1v1.0 [chain]()
- GRChg38 <- HAP1v1.0 [chain]() 
- Alingment [paf]()


### Non-syntenic Regions
- Unique sequences relative to: [hg38](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/HAP1_unique_to_hg38.bb) and [CHM13v2.0](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/HAP1_unique_to_CHM13v2.0.bb)

### Repeat Annotation
- [Cytoband](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1v1.0_cytoBand.bb)
- Repeatmasker v4.1.5 annotations: [bed](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1_v1.0_bigRmsk.bb) and raw [out]()
- [Segmental Duplications (SDs)](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1v1.0.biser.filtered.bed) using BISER

### Centromere Annotation
- [Centromeric coordinates](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/cenmap_complete_cens.bed)
- [CenSat](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1_v1.0.cenSat.bed): comprehensive centromere/satellite repeat annotations
- [Alpha-satellite HOR annotations](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/cenmap_stv_colored.bb)
- [Centromere Dip Regions (CDRs)](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/cenmap_cdr.bb)
- [CenMAP Plots](cenMAP)

### Gene Annotation
- CAT/LiftOff Annotations (GENCODEv35 + RefSeq 110 from CHM13 CAT/Liftoff v5.3): [gff](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1_v1.0_RefSeq_Liftoff_v5.3.gff_polished) and [genePred](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/liftoff_genes.bb)

### Epigenomic Annotations
- CpG DNA Methylation (5mC): [bigWig](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1_v1.0_cpg_methylation.bw)
- Fiber-seq chromatin accessibility and FIRE peak calls

- Chromatin profiles derived from publicly available HAP1 epigenomic datasets realigned to the T2T-HAP1 reference genomeSignal tracks (bigWig)
- Peak calls (BED/bigBed)
- Genome-wide chromatin state annotations generated using ChromHMM
    - [15-state model (7 epigenomic features)](chromHMM/core15)
    - [20-state model (14 epigenomic features)](chromHMM/comprehensive20)
    - [Chromatin state descriptions and interpretation](chromHMM/STATE_ANNOTATIONS.md)


<p align="center">
    <img src="images/mapping_comparison_canon.jpg" width="50%">
    <br>
    <em>
    Improvement in publicly available short-read percent reads mapped (short-read epigenetic mark sequencing - ChIP/CUT&RUN) to T2T_HAP1 genome relative to hg38. 
    </em>
</p>

### CRISPR guides
- [brunello](guide_libraries/brunello.hap1.tsv)
- [jacquere](guide_libraries/jacquere.hap1.tsv)
- [Annotation methodology and filtering criteria](guide_libraries)

<p align="center">
    <img src="images/guides.jpg" width="50%">
    <br>
    <em>
    Number of CRISPR guides from the Brunello and Jacquere libraries that were filtered due to single-nucleotide substitutions within the protospacer or disruption of the canonical NGG PAM in the T2T-HAP1 reference genome.
    </em>
</p>


## Sequencing Data 

### PacBio HiFi Fiber-seq Data
90Gb (29X) PacBio HiFi data with an N50 of 19.83 kb was generated at the University of Pennsylvania's Genomics and Sequencing Core. Prepared using [Fiber-Seq](https://doi.org/10.1126/science.aaz1646) protocol to provide additional m6A tags at regions of open chromatin. 

**Raw HiFi Reads:**
See below for AWS CLI downlaod instructions

- ubam: https://s3-us-west-2.amazonaws.com/t2t-genome-assemblies/genomes/hap1/v1.0/assembly_hub_tracks/raw_sequencing/pacbio_hifi/ubam
- fastq: https://s3-us-west-2.amazonaws.com/t2t-genome-assemblies/genomes/hap1/v1.0/assembly_hub_tracks/raw_sequencing/pacbio_hifi/fastq

### Oxford Nanopore Ultra-long Read Data
161Gb (52x) ONT ultra-long read data with an N50 of 103.92 kb was generated by the Logsdon lab using ONT's ULK-114 sequencing kit and finding nemo HMW DNA extraction protocol. Basecalling (with methylation information) was performed using ONT's [dorado](https://github.com/nanoporetech/dorado). 

**Raw ONT Reads:**
See below for AWS CLI download instructions.

- ubam: https://s3-us-west-2.amazonaws.com/t2t-genome-assemblies/genomes/hap1/v1.0/assembly_hub_tracks/raw_sequencing/ont/ubam
- fastq: https://s3-us-west-2.amazonaws.com/t2t-genome-assemblies/genomes/hap1/v1.0/assembly_hub_tracks/raw_sequencing/ont/fastq

### Illumina WGS 
Illumina short-read whole genome sequencing was obtained from publicly available sequencing information from the following paper:

Citation:
Jado, J.C., Dow, M., Carolino, K. et al. In vitro evolution and whole genome analysis to study chemotherapy drug resistance in haploid human cells. Sci Rep 14, 13989 (2024). https://doi.org/10.1038/s41598-024-63943-7

**Raw Paired-end Reads:**
- SRA: [SRR10990525](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR10990525)

### Notes on Downloading Raw Data
Files are generously hosted by Amazon Web Services under s3://t2t-genome-assemblies/genomes/hap1/v1.0 through their Open Data Sponsorship Program.

You can download the data by using the Amazon Web Services [command-line interface](https://s3-us-west-2.amazonaws.com/human-pangenomics/index.html?prefix=T2T/CHM13). 

The s3 command can be used to get information on the dataset:

```
aws s3 --no-sign-request ls --recursive --human-readable --summarize s3://t2t-genome-assemblies/genomes/hap1/v1.0
```

The entire dataset can be downloaded using the following command:

```
aws s3 --no-sign-request sync s3://t2t-genome-assemblies/genomes/hap1/v1.0 .
```

To download a individual folder, example here is ONT data as unaligned bam files:

```
aws s3 --no-sign-request s3://t2t-genome-assemblies/genomes/hap1/v1.0/assembly_hub_tracks/raw_sequencing/ont/ubam . --recursive
```

To download an individual file, example here is PacBio sequencing data (used for assembly generation, also FIBER-seq treated):

```
aws s3 --no-sign-request s3://t2t-genome-assemblies/genomes/hap1/v1.0/assembly_hub_tracks/raw_sequencing/pacbio_hifi/m84188_260819_214057_s3.hifi_reads.bam .
```

## Contributors 
The generation and annotation of the first T2T HAP1 genome was a collaboration between 5 different laboratories:

**Logsdon Lab (University of Pennsylvania)**
Generated the long-read PacBio (HiFi) and ONT DNA sequencing data prior, assembled and performed genome QC, and annotated repeat regions. 

- Glennis Logsdon, PhD
- Shu-Cheng Chuang, PhD
- Savana Hadjipanteli 
- Aurora Lorusso (University of Bari Aldo Moro)

**Pinglay Lab (University of Washington)**
Contributed cells, cell line validation, and conceptual oversight. 

- Sudarshan Pinglay, PhD

**Koeppel Lab (EMBL Heidelberg)**
Contributed conceptual oversight, as well as epigenetic and CRISR guide RNA annotations.

- Jonas Koeppel, PhD

**Stergachis Lab (University of Washington)**
Generated Fiber-seq and PacBio Kinnex long-read RNA-sequencing data and analysis.

- Andrew Stergachis, MD, PhD
- Anna Minkina, PhD
- Shane J Neph, BS

**Vollger Lab (University of Utah)**
Analyzed Fiber-seq long-read chromatin accessibility data and performed FIRE analysis of putative regulatory elements. 

- Mitchell R Vollger, PhD

**Other**
- Penn Genomics and Sequencing Core
- Cell Line Genetics

## Version History

HAP1v1.0 is the first and current version.
