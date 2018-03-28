<a name='A_RNASeq'></a>
## Leveraging RNA-Seq by the PASA Pipeline

Illumina RNA-Seq is quickly revolutionizing gene discovery and gene structure annotation in eukaryotes.  Recent enhancements to the PASA pipeline including advancements in RNA-Seq de novo assembly now enable it to make use of these data for gene structure annotation.  It is now relatively straightforward to generate strand-specific RNA-Seq data via Illumina.  Given the great utility of strand-specific data in differentiating between sense and antisense transcription, plus given the great depth of transcriptome sequencing coverage and the great prevalence of antisense transcription,  strand-specific RNA-Seq data is highly preferred by the PASA pipeline.  PASA can still be used quite effectively in the case of non-strand-specific RNA-Seq, but the execution is quite different (see below).  The dUTP strand-specific RNA-Seq method by [Parkhomchuk et al., NAR, 2009](http://www.ncbi.nlm.nih.gov/pubmed/19620212) is recommended. You can buy an off-the-shelf kit for doing stranded RNA-Seq from Illumina as the [TruSeq stranded mRNA kit](https://www.illumina.com/products/by-type/sequencing-kits/library-prep-kits/truseq-stranded-mrna.html).  For a comparison of strand-specific methods, see [Comprehensive comparative analysis of strand-specific RNA sequencing methods. by Levin et al, Nat Methods, 2010](http://www.ncbi.nlm.nih.gov/pubmed/20711195).

The procedure for leveraging RNA-Seq in the PASA pipeline is very straightforward.  First, assemble the RNA-Seq data using our new [Trinity de novo RNA-Seq assembly software](http://trinityrnaseq.github.io).  The RNA-Seq assembly process can be performed in either a genome-guided (recommended) or genome-free way.  Documentation for Trinity RNA-Seq  assembly (genome-guided or genome-free) is provided at [http://trinityrnaseq.github.io/#genome_guided](http://trinityrnaseq.github.io/#genome_guided).  Instructions for assembly of strand-specific and non-strand-specific RNA-Seq are provided.

### Strand-specific RNA-Seq 

In the case of *strand-specific RNA-Seq*, run PASA with the Trinity transcript assemblies as input, including the '--transcribed_is_aligned_orient' parameter, to indicate that the Trinity transcripts were directionally assembled:

     % $PASAHOME/Launch_PASA_pipeline.pl \
           -c alignAssembly.config \
           -C \
           -R -g genome_sample.fasta \
           --ALIGNERS blat,gmap\
           -t Trinity.fasta \
           --transcribed_is_aligned_orient

The above will cluster and assemble alignments with minimal overlap.  If  your gene density is high and you expect transcripts from neighboring genes to often overlap in their UTR regions,  you can perform more stringent clustering of alignments like so:

      % $PASAHOME/Launch_PASA_pipeline.pl \
          -c alignAssembly.config \
          -C -R \
          -g genome_sample.fasta \
          --ALIGNERS blat,gmap\
          -t Trinity.fasta \
          --transcribed_is_aligned_orient \
          --stringent_alignment_overlap 30.0 

Also, as an alternative, If you have existing gene structure annotations that are reasonably accurate, you can cluster Trinity assemblies by locus (annotation-informed clustering) and further augment full-length transcript reconstruction from overlapping inchworm assemblies like so, with the alternative run command:

      % $PASAHOME/Launch_PASA_pipeline.pl \
          -c alignAssembly.config \
          -C -R \
          -g genome_sample.fasta \
          --ALIGNERS blat,gmap\
          -t Trinity.fasta \
          --transcribed_is_aligned_orient \
          -L --annots_gff3 coding_gene_annotations.gff3 \
          --gene_overlap 50.0 


#### Non-Strand-specific RNA-Seq

In the case of non-strand-specific RNA-Seq, simply exclude the '--transcribed_is_aligned_orient' parameter and run like so:

      % $PASAHOME/Launch_PASA_pipeline.pl \
          -c alignAssembly.config \
          -C -R \
          -g genome_sample.fasta \
          -t Trinity.fasta \
          --ALIGNERS blat,gmap

