## 1. Software Required

* ### Trinotate

    [Download Trinotate here](https://github.com/Trinotate/Trinotate/releases)

* ### [Trinity](http://trinityrnaseq.github.io/)
    Trinity includes support for expression and DE analysis using RSEM and Bioconductor ([download here](https://github.com/trinityrnaseq/trinityrnaseq/releases))

>Note, Trinity is not absolutely required.  It is possible to use Trinotate with other sources of transcript data as long as suitable inputs are available.

* ### [TransDecoder](http://transdecoder.github.io) for predicting coding regions in transcripts
    [Download TransDecoder here](https://github.com/TransDecoder/TransDecoder/releases)

* ### SQLite (required for database integration):
    http://www.sqlite.org/

* ### NCBI BLAST+: Blast database Homology Search ([Download latest version here](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)).
    http://www.ncbi.nlm.nih.gov/books/NBK52640/

* ### HMMER/PFAM Protein Domain Identification:
    http://hmmer.org/

## 2. Below are optional but recommended:

* ### signalP v4 (free academic download)
    http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?signalp

You should edit the following line to read like so, increasing the max number of entries that can be processed, in the **signalP** main script (eg. **/home/patrick/signalp-4.1/signalp** this file can be found where you unpacked signalP binaries):

  `my $MAX_ALLOWED_ENTRIES=2000000;  # default is only 10000`

Also update the path to where you have the signalP software installed eg.(in the same above file):

  `$ENV{SIGNALP} = '/usr/local/src/signalp-4.1';`

* ### tmhmm v2 (free academic download)
http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?tmhmm

You might need to edit the header lines of the scripts `tmhmm` and `tmhmmformat.pl` to read:

  `#!/usr/bin/env perl`

* ### RNAMMER (free academic download)
[http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer](http://www.cbs.dtu.dk/cgi-bin/sw_request?rnammer)

**Installation notes:**
Installing RNAMMER requires a little bit of hacking, unfortunately, and if you follow the instructions below you will likely get it working.
    When you obtain the software bundle from the above website, be sure to untar it in a new directory. For example:

    mkdir RNAMMER
    cd RNAMMER
    mv /path/to/rnammer-1.2.src.tar.Z .
    tar zxvf rnammer-1.2.src.tar.Z

a. RNAMMER requires the older version of hmmsearch (v2). You can obtain the hmmsearch_v2 at [here](http://eddylab.org/software/hmmer/2.3/hmmer-2.3.tar.gz). After building the software, rename this version of hmmsearch as hmmsearch2.

b. Edit the _**rnammer**_ script like so;  In the _**rnammer**_ software configuration, edit the rnammer script to point

    $HMMSEARCH_BINARY = "/path/to/hmmsearch2";
	# be sure to give the complete path to where you installed hmmsearch2.

	# update the INSTALL_PATH setting:
    $INSTALL_PATH = "/dir/where/you/installed/RNAMMER";


   c. Edit the **_core-rnammer_** script like so:

There are two places where you'll find `--cpu 1 --compat`.  Remove the `--cpu 1` at each of these places, and retain the `--compat`.

   d. Be sure that rnammer functions correctly by executing it on their provided sample data. RNAMMER is quite useful, but the current implementation is not robust to error, so check carefully.

##### Visit the example directory included in rnammer

    cd RNAMMER/example

##### Now run the example command like so:
    ../rnammer -S bac -m lsu,ssu,tsu -xml ecoli.xml -gff ecoli.gff -h ecoli.hmmreport < ecoli.fsa

##### If it runs without error AND generates new `ecoli.xml`, `ecoli.gff`, and `ecoli.hmmreport` files (check the datestamps on the files via `ls -ltr`), then congratulate yourself for successfully installing **rnammer**. You will see something like bellow:

    me@master ~/RNAMMER/example $ ls -ltr
    total 196
    -rwxr-xr-x 1 me me 30515 Mar  3  2006 ecoli.fsa
    -rwxr-xr-x 1 me me 49454 Apr 16  2007 example
    -rw-r--r-- 1 me me 30515 Jul  3 11:18 temp.11927.fsa
    -rw-r--r-- 1 me me   634 Jul  3 11:18 11927.lsu.cf
    -rw-r--r-- 1 me me 30515 Jul  3 11:18 temp.11952.fsa
    -rw-r--r-- 1 me me   634 Jul  3 11:18 11952.ssu.cf
    -rw-r--r-- 1 me me 30515 Jul  4 23:27 temp.20337.fsa
    -rw-r--r-- 1 me me   634 Jul  4 23:27 20337.lsu.cf

## 2. Sequence Databases Required