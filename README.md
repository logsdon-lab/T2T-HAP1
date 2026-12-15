# T2T-HAP1
This repository provides the first near-telomere-to-telomere (T2T) reference genome assembly of the near-haploid human cell line HAP1, together with genome annotations, epigenomic profiles and resources for genome engineering. The assembly and associated datasets are available for download and interactive exploration through the UCSC Genome Browser.

## HAP1 Cell Line Background

HAP1 is a near-haploid human cell line first described in 2011, derived from the KBM7 chronic myeloid leukemia line during an unsuccessful attempt to induce pluripotency using retrovirally expressed OCT4, SOX2, KLF4 and MYC. Unlike its suspension-growing parent, HAP1 grows adherently, has a fibroblast-like morphology and lacks hematopoietic markers [PMID: [21866103](https://pubmed.ncbi.nlm.nih.gov/21866103/)]. Its genome contains a single copy of most chromosomes, with an additional approximately 30-Mb segment of chromosome 15 integrated into chromosome 19 [PMID: [25373145](https://pubmed.ncbi.nlm.nih.gov/25373145/?utm_source=chatgpt.com)]. HAP1 also retains the BCR::ABL1 fusion oncogene resulting from the reciprocal translocation between chromosomes 9 and 22 (the Philadelphia chromosome), which was inherited from the parental KBM7 line. This near-haploid state facilitates genetic screens and genome engineering because disrupting a single allele is generally sufficient to reveal recessive phenotypes.

HAP1 cells have been instrumental in establishing genome-wide maps of gene essentiality and synthetic lethal interactions in human cells [PMID: [26472760](https://pubmed.ncbi.nlm.nih.gov/26472760/)]. More recently, HAP1 cells have become a prominent model for saturation genome editing, enabling the systematic functional characterization of thousands of genetic variants at their endogenous loci and informing the clinical interpretation of variants in disease-associated genes such as BRCA1 and BAP1 [PMIDs: [30209399](https://pubmed.ncbi.nlm.nih.gov/30209399/), [38969833](https://pubmed.ncbi.nlm.nih.gov/38969833/)].

The HAP1 cells used in this study have a karyotype of **23,X,t(9;22)(q34;q11),ins(19;15)(p13.1;q22q25).** The complete karyotyping report is available [here](validation/HAP1_karyotype.pdf). 

## Genome Assembly
The near-telomere-to-telomere (T2T) genome assembly for HAP1 was generated using 29.1× PacBio HiFi and 52.3× ONT sequencing data. We then constructed the assembly using [hifiasm v0.25.0](https://github.com/chhylp123/hifiasm). Short-read 37x Illumina WGS data from [Jado, J.C. et al. 2024](https://doi.org/10.1038/s41598-024-63943-7) SRA (SRR10990525) was used for quality control. All resources are available on this site.

**Genome Assembly Metrics**

| Sample ID | Version | Genome Size (Gbp) | # of contigs | Contig N50 (Mbp)| QV (Merqury) | NucFlag % accurate (HiFi) | HMM-Flagger % accurate (ONT) | # of T2T contigs | # of complete and correct centromeres |
| :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | :------: | 
| HAP1 | 1.0 | 3.08 | 290 | 158.64 | 52.6961 | 99.999993% | 98.88% | 12 | 19 |


All centromeres except those from chromosomes 5, 10, 17, and 18 are correctly assembled.

<p align="center">
    <img src="images/ideogram.hap1_v1.0.png" width="100%">
    <br>
    <em>
    Ideogram depicting the alignment of HAP1 genome assembly to the CHM13v2.0 genome, where changes in color indicate a switch in the contig mapping to the chromosome. 
    </em>
</p>

## Resources

### Genome Assembly

- [T2T-HAP1v1.0.fa](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/hap1_v1.0.fa)

### UCSC Track Hub

- T2T-HAP1v1.0: Hub [link](https://genome.ucsc.edu/s/glogsdon1/t2t_hap1_v1.0)

### LiftOver resources  

**CHM13v2.0**
- T2T-CHM13v2.0 -> HAP1v1.0 [chain](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/liftOver/CHM13_to_HAP1_modified.chain)
- T2T-CHM13v2.0 <- HAP1v1.0 [chain](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/liftOver/HAP1_to_CHM13_modified.chain) 
- Alignment [paf](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/liftOver/CHM13_HAP1.paf)

**GRCh38**
- GRCh38 -> HAP1v1.0 [chain](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/liftOver/hg38_to_HAP1.chain)
- GRCh38 <- HAP1v1.0 [chain](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/liftOver/HAP1_to_hg38.chain) 
- Alignment [paf](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/liftOver/hg38_HAP1.paf)

### Non-syntenic and HAP1-specific Regions
- Unique sequences relative to: [hg38](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/HAP1_unique_to_hg38.bed) and [CHM13v2.0](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/HAP1_unique_to_CHM13v2.0.bed)

### Repeat Annotation
- [Cytoband](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/hap1v1.0_cytoBand.bb)
- RepeatMasker v4.1.5 annotations: [bed](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/repeatmasker.bb) and raw [out](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/repeat_annotations/hap1_v1.0.RepeatMasker.v4.1.5.fa.out)

### Centromere Annotation
- [Centromeric coordinates](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/cenmap_complete_cens.bed)
- [CenSat](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/hap1_v1.0.cenSat.bed): comprehensive centromere/satellite repeat annotations
- [Alpha-satellite HOR annotations](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/cenmap_stv_colored.bb)
- [Centromere Dip Regions (CDRs)](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/cenmap_cdr.bb)
- [CenMAP Plots](CenMAP)

### Segmental Duplications (SDs)
- [SDs](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/hap1v1.0.biser.simple10_filtered.biser.bed) were identified using BISER and filtered to retain alignments longer than 1 kbp with ≥90% gap-compressed sequence identity, ≤70% satellite DNA content, and ≤10% simple repeat content.

### Gene Annotation
- LiftOff Annotations (GENCODE v35 + RefSeq 110, from CHM13 CAT/Liftoff v5.3): [gff](https://storage.googleapis.com/ucsc_assembly_hub/hap1_hub/hap1_v1.0/tracks/hap1_v1.0_RefSeq_Liftoff_v5.3.gff_polished) and [genePred](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/liftoff_genes.bb)

### Epigenomic Annotations
- CpG DNA methylation (5mC): [bigWig](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/assembly_hub_tracks/hap1_v1.0/tracks/hap1_v1.0_cpg_methylation.bw)
- Fiber-seq [chromatin accessibility](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=assembly_hub_tracks/hap1_v1.0/tracks/fiber_seq/bw) and [FIRE peak calls](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=assembly_hub_tracks/hap1_v1.0/tracks/fiber_seq/bb)
- Chromatin profiles derived from publicly available HAP1 epigenomic datasets realigned to the T2T-HAP1 reference genome 
    - Peak calls ([BED/bigBed](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=assembly_hub_tracks/hap1_v1.0/tracks/peaks))
    - Genome-wide chromatin state annotations generated using ChromHMM ([BEDs](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=assembly_hub_tracks/hap1_v1.0/tracks/chromHMM))
        - 15-state model [(7 epigenomic features)](chromHMM/core15)
        - 20-state model [(14 epigenomic features)](chromHMM/comprehensive20)


<p align="center">
    <img src="images/mapping_comparison_canon.jpg" width="50%">
    <br>
    <em>
    Improvement in publicly available short-read percent reads mapped (short-read epigenetic mark sequencing - ChIP/CUT&RUN) to T2T-HAP1 genome relative to hg38. 
    </em>
</p>

### CRISPR guides
- [Brunello](guide_libraries/brunello.hap1.tsv)
- [Jacquere](guide_libraries/jacquere.hap1.tsv)
- [Annotation methodology and filtering criteria](guide_libraries)

<p align="center">
    <img src="images/guides.jpg" width="50%">
    <br>
    <em>
    Number of CRISPR guides from the Brunello and Jacquere libraries that were filtered due to single-nucleotide substitutions within the protospacer or disruption of the canonical NGG PAM in the T2T-HAP1 reference genome.
    </em>
</p>

### Publicly Available Data
We have compiled a [list of publicly available HAP1 sequencing datasets](PUBLIC_DATASETS.md) to facilitate their use with the HAP1v1.0 genome assembly.

## Sequencing Data 

### PacBio HiFi Fiber-seq Data
A total of 90 Gb (29x) of PacBio HiFi data with an N50 of 19.83 kb was generated at the University of Pennsylvania's Genomics and Sequencing Core. Prepared using [Fiber-seq](https://doi.org/10.1126/science.aaz1646) protocol to provide additional m6A tags at regions of open chromatin. 

**Raw HiFi Reads:**
See below for AWS CLI download instructions

- [ubam](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=raw_sequencing/pacbio_hifi/ubam)
- [fastq](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=raw_sequencing/pacbio_hifi/fastq)

### Oxford Nanopore Ultra-long Read Data
161 Gb (52x) ONT ultra-long read data with an N50 of 103.92 kb was generated by the Logsdon lab using ONT's ULK-114 sequencing kit and FindingNemo HMW DNA extraction protocol. Basecalling (with methylation information) was performed using ONT's [Dorado](https://github.com/nanoporetech/dorado). 

**Raw ONT Reads:**
See below for AWS CLI download instructions.

- [ubam](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=raw_sequencing/ont/ubam) 
- [fastq](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html?prefix=raw_sequencing/ont/fastq) 

### Illumina WGS 
Illumina short-read whole-genome sequencing was obtained from publicly available sequencing information from the following paper:

Citation:
Jado, J.C., Dow, M., Carolino, K. et al. In vitro evolution and whole genome analysis to study chemotherapy drug resistance in haploid human cells. Sci Rep 14, 13989 (2024). https://doi.org/10.1038/s41598-024-63943-7

**Raw Paired-end Reads:**
- SRA: [SRR10990525](https://trace.ncbi.nlm.nih.gov/Traces?run=SRR10990525)

## Downloading Data
Data files are generously hosted through the Amazon Web Services (AWS) Open Data Sponsorship Program and can be accessed using the AWS Command Line Interface (CLI) under ```s3://t2t-genome-assemblies/genomes/hap1/v1.0``` or through this [web interface](https://t2t-genome-assemblies.s3.us-west-2.amazonaws.com/genomes/hap1/v1.0/index_2.html).

The AWS CLI s3 command can be used to get information on the dataset:

```
aws s3 ls --no-sign-request --recursive --human-readable --summarize s3://t2t-genome-assemblies/genomes/hap1/v1.0
```

The entire dataset can be downloaded using the following command:

```
aws s3 sync --no-sign-request s3://t2t-genome-assemblies/genomes/hap1/v1.0 .
```

To download an individual folder, follow this example for the ONT data as unaligned bam files:

```
aws s3 cp --no-sign-request s3://t2t-genome-assemblies/genomes/hap1/v1.0/raw_sequencing/ont/ubam . --recursive
```

To download an individual file, follow this example for PacBio sequencing data as unaligned bam files (used for assembly generation):

```
aws s3 cp --no-sign-request s3://t2t-genome-assemblies/genomes/hap1/v1.0/raw_sequencing/pacbio_hifi/m84188_260819_214057_s3.hifi_reads.bam .
```

## Contributors 
The generation and annotation of the first near-T2T HAP1 genome was a collaboration between five different laboratories:

**Logsdon Lab (University of Pennsylvania)**
Generated the long-read PacBio (HiFi) and ONT DNA sequencing data, performed the genome assembly and QC, and annotated repeat regions. 

- Glennis Logsdon, PhD
- Shu-Cheng Chuang, PhD
- Savana Hadjipanteli 
- Aurora Lorusso (University of Bari Aldo Moro)

**Pinglay Lab (University of Washington)**
Contributed cells, cell line validation, and conceptual oversight. 

- Sudarshan Pinglay, PhD

**Koeppel Lab (EMBL Heidelberg)**
Contributed conceptual oversight, as well as epigenomic and CRISPR guide RNA annotations.

- Jonas Koeppel, PhD

**Stergachis Lab (University of Washington)**
Generated Fiber-seq and PacBio Kinnex long-read RNA-sequencing data and analysis.

- Andrew Stergachis, MD, PhD
- Anna Minkina, PhD
- Shane J Neph, BS

**Vollger Lab (University of Utah)**
Analyzed Fiber-seq long-read chromatin accessibility data and performed FIRE analysis to identify putative regulatory elements. 

- Mitchell R Vollger, PhD

**Other**
- Penn Genomics and Sequencing Core
- Cell Line Genetics

**Funding**
This resource is made possible, in part, due to a gift from Google.org and a grant to S.P. from the Fund for Science and Technology (FFST). The data is generously hosted by AWS Open Data.

### Contact
Please direct all requests and inquiries to Dr. Glennis Logsdon (glogsdon@pennmedicine.upenn.edu). 

## Data Reuse and License
All data is available for public use and shared in accordance with the [NIH Genomic Data Sharing Policy](https://grants.nih.gov/grants/guide/notice-files/not-od-14-124.html). We would appreciate it if you acknowledged this repository for the creation of this data 

## Version History

HAP1v1.0 is the first and current version.
