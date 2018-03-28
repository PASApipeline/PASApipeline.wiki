# Running PASA via Docker

<img src="https://s3.amazonaws.com/media-p.slid.es/uploads/602799/images/3238125/moby.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/r/pasapipeline/pasapipeline/), which contains PASA and required software components.

Pull the latest Docker image for PASA like so:

    % docker pull pasapipeline/pasapipeline


Given a target genome, transcripts, and PASA run-configuration file, you can run PASA from within Docker like so:

    # here, $base_dir corresponds to your working directory that contains your input data.
    #   Replace $base_dir with your actual directory name (don't use it as a variable)

    %  docker run --rm -it -v /tmp:/tmp -v $base_dir:$base_dir \
         pasapipeline/pasapipeline:latest \
         bash -c 'cd /$base_dir && /usr/local/src/PASApipeline/Launch_PASA_pipeline.pl \
                     -c alignAssembly.conf -C -R --ALIGNER gmap -g genome.fa -t transcripts.cdna.fasta '


and just to give you a concrete example of how I do this in my own environment (with paths specified according to my project structure), my own docker command for running PASA on the provided sample data is:

    %   sudo docker run --rm -it \
          -v /tmp:/tmp \
          -v /home/bhaas/GITHUB/pasapipeline/sample_data:/home/bhaas/GITHUB/pasapipeline/sample_data  \
           pasapipeline/pasapipeline:latest \
            bash -c 'cd /home/bhaas/GITHUB/pasapipeline/sample_data \
                  && /usr/local/src/PASApipeline/Launch_PASA_pipeline.pl \
                  -c sqlite.confs/alignAssembly.config -C -R \
                  --ALIGNER gmap -g genome_sample.fasta -t all_transcripts.fasta.clean'

and the provided sqlite.confs/alignAssembly.config is set up to use a SQLite database at /tmp/sample_mydb_pasa.sqlite



