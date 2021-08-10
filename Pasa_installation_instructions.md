<a name='A_sii'></a>
## Software Installation Instructions 

>Note, if you can, more simply use our [PASA Pipeline Docker image](https://github.com/PASApipeline/PASApipeline/wiki/PASA_Docker) and save yourself the hassle :-) .

<a name='A_psc'></a>
### Prerequisite Software Components


In addition to the PASA software obtained here, you will need the following:

- Relational Database  (SQLite or MySQL)
 * [MySQL](http://www.mysql.com)
   *  the more challenging option (go with SQLite for ease of use), but faster due to multithreading / concurrent access enabled.
   *  create a user/password with read-only access
   *  create a user/password with all privileges
   *  a basic guide to [setting up mysql for pasa is provided](setting-up-pasa-mysql)
 * [SQLite](https://www.sqlite.org/index.html)
   * slower, as doesnt allow concurrent database access / multithreading.
- Perl Modules from [CPAN](http://www.cpan.org):
  * DBD::mysql
  * DBD::SQLite
  * DB_File

- Bioinformatics Tools:
   * Tom Wu's [GMAP](http://research-pub.gene.com/gmap/) cdna alignment utility.
   * The parallel [pblat](https://github.com/icebert/pblat/releases) version of Jim Kent's BLAT aligner
   * Heng Li's [minimap2](https://github.com/lh3/minimap2/releases) aligner.
   * Bill Pearson's [FASTA](http://faculty.virginia.edu/wrpearson/fasta/fasta36/fasta-36.3.8g.tar.gz) general sequence alignment utility.   Note that the fasta utility is bundled with other utilities as part of the Fasta3 suite.  The fasta utility (ie. named fasta3...) should be renamed (or symlinked to) 'fasta'.  This utility is required for annotation comparisons, but not needed for alignment assembly or alt-splicing analysis.

>The utilities provided by each software package above should be available via your PATH setting.

The full set of instructions for installing PASA are available in a [Dockerfile](https://github.com/PASApipeline/PASApipeline/blob/master/Docker/Dockerfile), and a corresponding [Docker image](https://hub.docker.com/r/pasapipeline/pasapipeline/) is available for the PASA pipeline for those that prefer to use Docker.

<a name='A_upd'></a>
### Unravelling the PASA distribution

Move the PASA distribution to a location on your filesystem that we can call PASAHOME, such as /usr/local/bin/PASA.  From henceforth, we'll refer to this location as $PASAHOME.

Build the components of PASA that require compilation by running:

    % make

in the $PASAHOME directory.  This will build the utilities: pasa, slclust, cdbyank, and cdbfasta, and place them in the $PASAHOME/bin directory.

<a name='A_ccdpp'></a>
### Configuring the PASA Pipeline 

After installing each of the software tools above, all that is needed before running PASA is to configure it.  The PASA configuration relies on the file:
      $PASAHOME/pasa_conf/conf.txt

      A template configuration file is provided at
      $PASAHOME/pasa_conf/pasa.CONFIG.template

You can simply copy pasa.CONFIG.template to conf.txt and update settings as needed.

If you're using MySQL, set the values for your MySQL database settings.  You only need concern yourself with the following values:
      PASA_ADMIN_EMAIL=(your email address)
      
      MYSQLSERVER=(your mysql server name)
      MYSQL_RO_USER=(mysql read-only username)
      MYSQL_RO_PASSWORD=(mysql read-only password)
      MYSQL_RW_USER=(mysql all privileges username)
      MYSQL_RW_PASSWORD=(mysql all privileges password)

>If you require a user-specific or runtime-specific conf.txt file, create one and set the path to it in env var PASACONF.

If you're using SQLite, then the MySQL settings above are not essential.