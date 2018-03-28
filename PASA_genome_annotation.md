<a name='A_acau'></a>
#### Annotation Comparisons and Annotation Updates
*Incorporating PASA Assemblies into Existing Gene Predictions, Changing Exons, Adding UTRs and Alternatively Spliced Models*

The PASA software can update any preexisting set of protein-coding gene annotations to incorporate the PASA alignment evidence, correcting exon boundaries, adding UTRs, and models for alternative splicing based on the PASA alignment assemblies generated above.  


<a name='A_gapmd'></a>
##### Loading your preexisting protein-coding gene annotations

Comparing to and updating existing gene structure annotations requires that we import these annotations into the PASA database, and are able to extract the suggested updates.  PASA utlizes annotation data adapters to achieve this.  GFF3 data adapters are included in the PASA distribution, but you can write your own, and directly tie the PASA pipeline to your own informatics infrastructure (ie. other relational database).   If you'd prefer to not use GFF3 and to write your own data adapters, visit the [PASA data adapter cookbook](http://pasapipeline.github.io/PASA_data_adapters.html). 

A sample gff3-formatted annotation file is provided in our sample_data directory as *orig_annotations_sample.gff3* and can be loaded like so:

     % $PASAHOME/scripts/Load_Current_Gene_Annotations.dbi \
         -c alignAssembly.config -g genome_sample.fasta \
         -P orig_annotations_sample.gff3

Before loading your own GFF3-formatted annotation files, be sure to check them for PASA compatibility like so:

     % $PASAHOME/misc_utilities/pasa_gff3_validator.pl orig_annotations_sample.gff3

The above gff3-validator will report any entries in your gff3 file that it does not recognize, understand, or otherwise parse properly.  It's not a general purpose gff3-validator since it cares only about your protein-coding genes.  (note that you should only feed protein-coding genes to PASA using the loader above).


##### Performing an annotation comparison and generating an updated gene set

Now that the original annotations are loaded, we can perform a comparison of the PASA alignment assemblies to these preexisting gene annotations, to identify cases where updates can be automatically performed to gene structures in order to incorporate the transcript alignments.  

I've copied the $PASAHOME/pasa_conf/pasa.annotationCompare.Template.txt file to our working directory as 'annotCompare.config'. Then, I replaced the MYSQLDB=<__MYSQLDB__> line with MYSQLDB='sample_mydb_pasa' as before with the alignAssembly.config file.  Notice this config file contains numerous parameters that can be modified to tune the process to any genome of interest.  We'll leave these values untouched for now, relying on the defaults used by PASA, and we'll revisit parameterization later.  For most purposes, the defaults are well suited.  Run the annotation comparison like so:

      % $PASAHOME/Launch_PASA_pipeline.pl \
            -c annotCompare.config -A \
            -g genome_sample.fasta \
            -t all_transcripts.fasta.clean

Once the annotation comparison is complete, PASA will output a new GFF3 file that contains the PASA-updated version of the genome annotation, including those gene models successfully updated by PASA, and those that remained untouched.  This file will be named '$\{mysql_db}.gene_structures_post_PASA_updates.$pid.gff3', where $pid is the process ID for this annotation comparison computation.

You should revisit the status_report.cgi web page as described above under Setting Up the PASA Web Portal.  There, you will be able to navigate the results of the comparison and examine the classifications for annotation updates assigned to each pasa alignment assembly.

>It usually requires at least two cycles of annotation loading, annotation comparison, and annotation updates in order to maximize the incorporation of transcript alignments into gene structures.  Updates made to gene structures in the first round often lead to the capacity to incorporate additional transcript alignments that did not fit well in the context of the earlier gene structures.   You can use the PASA-updated annotations in the GFF3 file created at the end of the annotation comparison step as input for a subsequent annotation comparison round. All of the results from the separate annotation comparison rounds remain accessible via the PASA web portal (see below).  The sample pipeline execution provided as 'run_sample_pipeline.pl' runs the annotation comparison step twice, leveraging the output from the previous round in the subsequent round.



