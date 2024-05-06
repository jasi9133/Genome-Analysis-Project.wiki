
# Quality Control and Genome Assembly
## Methods:
- Obtained raw Nanopore and Illumina sequencing data for hyperproducer S. rimosus (HP126).
- Performed quality control using FastQC to assess the quality of the sequencing reads.
- Assembled Nanopore reads using Flye to generate initial contigs.
- Trimmed Illumina reads using Trimmomatic to remove adapters and low-quality bases.

## Results:
- FastQC reports indicated high sequencing quality for both Nanopore and Illumina reads.
- Flye assembly produced initial contigs with an N50 of 550792, covering 93.81% of the genome.
- Trimmomatic effectively removed adapter sequences and low-quality bases from Illumina reads.

## Discussion:
- Quality control ensured the use of high-quality reads for assembly, minimizing errors in downstream analyses.
- Flye generated contigs suitable for further analysis, although additional polishing is required.
- Trimmomatic improved the quality of Illumina reads, enhancing the accuracy of subsequent analyses.

# Polishing 
## Methods:
- Illumina reads were used to polish the assembly for error correction and accuracy improvement.
- Utilized Pilon for error correction and refinement of the assembly.

## Results:
- Pilon polishing improved the accuracy of the assembly by correcting errors and filling gaps.

## Discussion:
- Polishing with Pilon increased the accuracy of the assembly, enhancing the reliability of downstream analyses.

# RNA Quality Control
## Methods:
- Three samples of Illumina RNA-Seq reads obtained from Streptomyces rimosus was controlled for quality using FastQC. 

## Results:
- FastQC analysis provided detailed quality metrics for the Illumina RNA-Seq reads, including graphical representations and summary statistics.
- The results showed Illumina RNA-Seq reads to be of high quality with a GC content of about 60%. 

## Discussion:
- RNA quality control is essential to ensure the reliability and accuracy of downstream analyses, such as RNA mapping and transcriptomics.
- FastQC analysis allows for the identification and mitigation of potential issues early in the analysis pipeline, thereby improving the overall quality of the results.
