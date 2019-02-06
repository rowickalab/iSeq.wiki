Welcome to the _**iSeq**_ mini-wiki!

_**iSeq:**_ software for analysis and interpretation of DSB-Sequencing data.
This page provides information and guidelines on how to download, install and use Instant Sequencing (iSeq), the software suite dedicated to the analysis and interpretation of DSB-sequencing data (such as BLESS). Please refer to the Tutorial section for more information. 

This section describes how to download the iSeq suite of software. We also explain how to install hygestat_BLESS, the main component of iSeq.
The Tutorial section contains information on how to install and use additional modules: hygestat_genes, hygestat_annotation, find_gene and the Matlab visualization procedure.
Hygestat_BLESS is the core part of the iSeq software that identifies regions statistically significantly enriched in DNA double stranded breaks using DSB sequencing data such as BLESS.
The software has been optimized and tested on the latest versions of Fedora (Fedora 24) and Kubuntu (Kubuntu 16.10). Please download the following files:

for complete manual please visit http://breakome.utmb.edu/software.html

How to install hygestat_bless, hygestat_genes, hygestat_bed and find_gene

    Download hygestat_bless from the link above or here
    Decompress the file $ tar xvzf hygestat_bless-xxx.tar.gz
    Go to the main directory $ cd hygestat_bless-xxx
    Run the configuration script $ ./configure [option]
    install hygestat_BLESS with bowtie, fastqc and samstat
        If bowtie is not in your PATH (check with the command $ which bowtie): run $ ./configure --with-bowtie=/path/to/bowtie/ (step 4)
        To install hygestat_BLESS with fastqc: run $ ./configure --with-fastqc=/path/to/fastqc/ (step 4)
        To install hygestat_BLESS with samstat: run $ ./configure --with-samstat=/path/to/samstat/ (step 4)
        Example: installation with bowtie, fastqc and samstat : run $ ./configure --with-bowtie=/path/to/bowtie/ --with-fastqc=/path/to/fastqc/ --with-samstat=/path/to/samstat/
        If you do not have administration privileges on your computer: run $ ./configure --prefix=/path/to/install/ , then $ export PATH=$PATH:/path/to/install/
    Run the Makefile $ make
    Proceed to the installation (as root) $ make install
    If successfuly installed open the help menu of hygestat_BLESS $ hygestat_bless --help

To install hygestat_genes, hygestat_bed and find_gene perform steps 2, 3 and 5 above using appropriate name instead of "hygestat_bless".
See tutorial for information on how to install hygestat_annotation and hygestat_plots.
How to run hygestat_BLESS
hygestat_BLESS currently supports two types of usage:

    hygestat_bless -i config_file.txt [default]
    config_file.txt : configuration file that contains all the parameters (example can be downloaded here).
    This is the recommended option as many parameters can be kept as default.
    hygestat_bless [options] control.[fastq/zip] treatment.[fastq/zip]
    In this option, all parameters are specified in the command line (expand table for the list of options).
    Click here to expand/hide hygestat_BLESS options
    Option 	Extended Option 	Parameter 	Description 	Default Behavior
    -o 	--output-dir 	<hygest-results> 	write all output files to this directory 	[ default: ./ ]
    -O 	--output-file 	<output.txt> 	main output file name 	[ default: output.txt ]
    -p 	--num-threads 	<1> 	number of threads used during analysis 	[ default: 1 ]
    -G 	--genomeDir 	</path/to/genome> 	absolute directory path to the reference genome 	[ default: ./ ]
    -g 	--genomeType 	<genome> 	genome type (currently support mouse human and yeast genome) 	[no default: ]
    -F 	--fastqControl 	<control.fastq> 	control fastq file 	[ no default: ]
    -N 	--natureControl 	<bless/genomic> 	nature of the control data 	[ default: genomic]
    -f 	--fastqTreatment 	<treatment.fastq> 	treatment fastq file 	[ no default: ]
    -n 	--natureTreatment 	<bless/genomic> 	nature of the treatment data 	[ default: bless]
    -d 	--dataDir 	</path/to/fastq/files> 	absolute directory path to the data 	[ default: ./ ]
    -m 	--mapDir 	</path/to/mappability/files> 	absolute directory path to the data 	[ default:no mappability]
    -b 	--noBowtie 	<FALSE/TRUE> 	skip alignement with bowtie 	[ default: FALSE ]
    -t 	--telomere 	<FALSE/TRUE> 	estimate telomeres contribution to the analysis 	[ default: FALSE ]
    -s 	--time-serie 	<FALSE/TRUE> 	time serie analysis [provide a configuration file] 	[ default: FALSE ]
    	--time-serie-file 	<config_time_serie.txt> 	time serie configuration file 	[no default: ]
    	--time-serie-rare 	<FALSE/TRUE> 	rarefaction correction of time serie data 	[ default: FALSE ]
    	--time-serie-rand 	<20> 	number of rarefaction data [will use number +1] 	[ default: 20]
    -a 	--preCheck 	<FALSE/TRUE> 	use FastQC for pre-quality check of all fastq files 	[ default: FALSE]
    -k 	--wigOutput 		output wig files for visualization 	[ default: yes ]
    -A 	--postCheck 	<FALSE/TRUE> 	use samstat for post alignment analysis 	[ default: FALSE]
    -r 	--resolution 	<10250> 	resolution of the dsb detection 	[ default: 10250]
    -w 	--windowsAdvance 	<1> 	windows advance 	[ default: 1]
    -c 	--correction 	<false/true> 	run bless with correction 	[ default: false ]
    	--corTreatment 	<correction_treatment.fastq> 	treatment sample for correction 	[ no default: ]
    	--corTreatmentNat 	<bless/genomic> 	nature of the correction treatment 	[ no default: ]
    	--corControl 	<correction_control.fastq> 	control sample for correction 	[ no default: ]
    	--corControlNat 	<bless/genomic> 	nature of the correction control 	[ no default: ]
    	--corFibroblast 	<correction_fibroblast.fastq> 	fibroblast 	[ no default: ]
    	--corFibroblastNat 	<bless/genomic> 	nature of fibroblast 	[ no default: ]
    -y 	--cytoPath 	<cytoband-human.txt> 	absolute path to the cytoband file 	[ no default: ]
    -Y 	--fragilePath 	<fragile-band-human.txt> 	absolute path to the fragile band file 	[ no default: ]
    -v 	--verbose 		log-friendly verbose processing (no progress bar) 	[ default: FALSE ]
    -q 	--quiet 		log-friendly quiet processing (no progress bar) 	[ default: FALSE ]
    -h 	--help 		print help menu 	[ no default: ]
    	--no-update-check 		do not contact server to check for update availability 	[ default: FALSE ]

