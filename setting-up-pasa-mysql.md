# Setting up MySQL for use with PASA

## Linux (easiest)





## MacOS (harder than it should be, but doable)

Try using [homebrew](https://brew.sh/) for installations. It's a life-saver IMHO for Mac software installations.
Note these are instructions based on my latest experience doing this on MacOSX Mojave.

Install mysql
```
    brew install mysql
```

Install the mysql connector and openssl
```
   brew install openssl mysql-connector-c
```

Install the perl DBD::mysql module
```
   wget https://cpan.metacpan.org/authors/id/D/DV/DVEEDEN/DBD-mysql-4.050.tar.gz

   tar xvf DBD-mysql-4.050.tar.gz
   
   cd cd DBD-mysql-4.050

   perl Makefile.PL --mysql_config=/usr/local/mysql/bin/mysql_config
  
   make

   make install
```

Because there's now an issue with not being able to define environmental variables like LD_LIBRARY_PATH (or DYLD_LIBRARY_PATH) and have it used on mac due to the new [Mac System Integrity Protection](https://support.apple.com/en-us/HT204899), you'll need to sym-link the shared libraries directly to your /usr/local/lib/ area so they can be found by DBD::mysql

```
   cd /usr/local/lib
  
   ln -s /usr/local/mysql/lib/*dylib .

```

Now check that it works:

```
   perl -MDBD::mysql -e 'print "Hello there!";'
```

If the above doesn't error out, there's a good chance that it was set up correctly.



   