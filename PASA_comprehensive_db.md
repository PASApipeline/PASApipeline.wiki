<a name='A_ComprehensiveTranscriptome'></a>
## Build a Comprehensive Transcriptome Database Using Genome-guided and De novo RNA-Seq Assembly

Depending on the genome and transcriptome samples under study, the genome may provide a limited view into the transcriptome. Our comprehensive transcriptome database-generating pipeline aims to:

- Capture transcripts for genes missing from the genome (difficult to sequence regions, novel transcripts existing in the sample, etc).
- Capture transcripts that align partially to the genome with exons falling into sequencing gaps.
- Capture transcripts that cannot otherwise be represented properly according to the reference genome due to karyotype differences (ex. genome translocations).

The transcripts are identified and included along with the PASA assemblies yielding a more comprehensive transcriptome database, to be used for downstream investigations into expressed gene content and differential expression analyses.

Our system for building the comprehensive transcriptome database requires multiple sources of inputs: 1. [Trinity de novo](http://trinityrnaseq.github.io) RNA-Seq assemblies (ex. Trinity.fasta), 2. [Trinity genome-guided](http://trinityrnaseq.github.io/genome_guided_trinity.html) RNA-Seq assemblies (ex. Trinity.GG.fasta), and (optionally) 3. [Cufflinks]( http://cufflinks.cbcb.umd.edu/) or [StringTie](https://ccb.jhu.edu/software/stringtie/) transcript structures (ex. cufflinks.gtf).

>When applying Trinity to RNA-Seq samples derived from microbial eukaryotes, using either genome-free or genome-guided de novo assembly, be sure to use the '--jaccard_clip' parameter to reduce the occurrence of falsely-fused genome-neighboring transcripts.  Also, only include Cufflinks transcripts if applying the approach to expansive genomes of animals such as mouse or human, and exclude Cufflinks from application to compact microbial eukaryotic genomes.


After generating the inputs according to their separate procedures linked above, you can run PASA according to the following steps:

1.  Concatenate the Trinity.fasta and Trinity.GG.fasta files into a single 'transcripts.fasta' file.
```
      cat Trinity.fasta Trinity.GG.fasta > transcripts.fasta
```
2.  Create a file containing the list of transcript accessions that correspond to the Trinity de novo assembly (full de novo, *not* genome-guided).
```
     $PASA_HOME/misc_utilities/accession_extractor.pl < Trinity.fasta > tdn.accs
```
3.   [Run PASA alignment assembly](https://github.com/PASApipeline/PASApipeline/wiki/PASA_alignment_assembly) and be sure to include the parameter setting '--TDN tdn.accs'.  To (optionally) include Cufflinks-generated transcript structures, further include the parameter setting '--cufflinks_gtf cufflinks.gtf'.  Note, Cufflinks may not be appropriate for gene-dense targets, such as in fungi; Cufflinks excels when applied to vertebrate genomes, so best to include when applying to mouse or human.

4.   After completing the PASA alignment assembly, generate the comprehensive transcriptome database via:
```
       %  $PASA_HOME/scripts/build_comprehensive_transcriptome.dbi \
           -c alignAssembly.config \
           -t transcripts.fasta \
           --min_per_ID 95 \
           --min_per_aligned 30
```

This examines the Trinity de novo assemblies (specified by the --TDN parameter in the PASA run).  The following groupings are performed:

a.  Those TDN accessions mapping at above the '--min_per_ID' and '-min_per_aligned' values but otherwise failing the stringent alignment validation requirements (splice sites, contiguity, etc) are assigned to PASA assembly clusters (genes) based on exon overlap.  Those not mapping to PASA assemblies retain their gene identifier assigned as the Trinity component.  Likewise, those TDN entries that map poorly to the genome (below --min_per_id and min_per_aligned criteria) or do not map to the genome at all are assigned gene identifers based on the Trinity component identifier.  PASA assemblies and those TDN entries that were not included in PASA assemblies (not mapping or invalid alignments) are reported as a single data set.

The resulting data files should include:

```
  compreh_init_build/compreh_init_build.fasta                :the transcript sequences
  compreh_init_build/compreh_init_build.geneToTrans_mapping  :the gene/transcript mapping file (for use with RSEM, Trinotate, other tools)

  compreh_init_build/compreh_init_build.bed                  :transcript structures in bed format
  compreh_init_build/compreh_init_build.gff3                 :transcript structures in gff3 format

  compreh_init_build/compreh_init_build.details              :classifications of transcripts according to genome mapping status.
```

The classifications include:

```
  pasa  : PASA alignment assembly
  InvalidQualityAlignment_YES_PASAmap : invalid alignment that maps at percent identity and alignment length requirement, and overlaps a PASA exon
  InvalidQualityAlignment_NO_PASAmap : same as above, but doesn't map to a PASA exon
  PoorAlignment_TreatUnmapped : invalid alignment that does not meet percent identity and length requirements (potentially missing from genome)
  TDN_noMap : no alignment to the genome reported (missing from the genome).
```
