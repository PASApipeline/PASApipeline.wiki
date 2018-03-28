## PasaWeb via Docker

Our [PASA Pipeline image from DockerHub](https://hub.docker.com/r/pasapipeline/pasapipeline/) additionally includes all software components required for running PasaWeb.

Assuming you're using PASA with an SQLite database, first change your current working directory to where that PASA SQLite database is located.

Then, launch PasaWeb from Docker like so:

    %  docker run --rm -it \
          -v /tmp:/tmp \
          -v `pwd`:`pwd` \
          -p 9000:9000 \
          pasapipeline/pasapipeline:latest \
          /usr/local/src/PASApipeline/run_PasaWeb.pl 9000

where the 9000 number above is the port number that we want to use on the system.  You can choose a different port number if you'd like (eg. 8080 is a commonly used one).

Once the above is running, you can then visit PasaWeb via your web browser.  Then, follow the documentation for [PasaWeb](PasaWeb) to begin navigating your data.
