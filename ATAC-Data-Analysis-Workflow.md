# ATAC Data Analysis Workflow 
## 1. Quality Control 
`# copy data to Quest `
`dhcp-10-102-159-159:_Shared_Data chungtseng$ scp -r ATACseq_data_011317 czf9697@quest.northwestern.edu:/home/czf9697/Winter_rotation/rawdata`

`dhcp-10-102-159-159:_Shared_Data chungtseng$ scp Zaba_dataset_01NOV2016_KA.xlsx czf9697@quest.northwestern.edu:/home/czf9697/Winter_rotation/rawdata`

`# Unzip the raw data from fastq.gz to fastq `
`[czf9697@quser13 ATACseq_data_011317]$ gunzip *.gz`

`# Quality Control of fastq data `
`# helpful links on quest `
`# http://www.it.northwestern.edu/research/user-services/quest/genomics.html  `
`# running fastQC for the fastq data `
`[czf9697@quser13 ATACseq_data_011317]$ module load fastqc/0.11.5`
`[czf9697@quser13 ATACseq_data_011317]$ fastqc *.fastq`

`# Export Quality Control file to Box `
`dhcp-10-102-159-159:ATACseq_data_011317 chungtseng$ scp -r czf9697@quest.northwestern.edu:/home/czf9697/Winter_rotation/rawdata/ATACseq_data_011317/QC_folder /Users/chungtseng/BoxSync/Hinchcliff_Lab/_Shared_Data/ATACseq_data_011317`

`# open the quality control file `
`dhcp-10-102-159-159:QC_folder chungtseng$ open *.html`

### Quality Control Result 

## 2. ATAC sequence Alignment
1. Bowtie2 Aligner [Bowtie2-Manual](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)
### First Build a index from a known reference  
    1. How to select a human reference genome: unmasked reference genome is recommended against masked reference genome in [Here](http://homer.salk.edu/homer/basicTutorial/mapping.html). Masked means the repetitive regions are hidden away(turned into N's) and this causes loss of information and may lead to the erroneous mapping. This filtering is recommended after alignment
    2. Download FASTA files for the unmasked genome of human from UCSC, concatenate FASTA files into a single file   
`wget --timestamping 'ftp://hgdownload.cse.ucsc.edu/goldenPath/hg19/chromosomes/*'` 
 
     Remove the "_random.fa" chromosomes, these often contain part of the canonical chromosomes in addition to regions that       cannot be placed in assembly. The problem with these regions is that the part shared with the canonical chromosomes will be present twice, making it difficult to map the reads to a unique location; The chr*_random sequences are unplaced sequence on those reference chromosomes.The chrUn_* sequences are unlocalized sequences where the corresponding reference chromosome has not been determined. In order to keep it simple, I will only use chromosome 1-22, X, Y and M to build my own reference genome. In epigenetic studies, mitochondria DNA can be excluded from the reference genome because first of all   
`[czf9697@quser11 reference]$ rm -r *_random*`  
`[czf9697@quser11 reference]$ rm -r *chrUn_*.fa`  
`[czf9697@quser11 reference]$ rm -r *_hap*.fa  `  
`[czf9697@quser11 reference]$ cat *.fa > ref_genome.fa`

    3. From directory containing the reference_genome file, build the index for reference genome. It outputs 6 files with .bt2 file extension.   
    `[czf9697@quser11 reference]$ module load bowtie2/2.2.6  `  
    `[czf9697@quser11 reference]$ bowtie2-build ref_genome.fa hg19`  
### Then align FASTQ format against the index 
`[czf9697@quser11 ATACseq_data_011317]$ bowtie2 -x /home/czf9697/Winter_rotation/rawdata/reference/hg19 -1 1a-SScReg-1873-ficol-Ad2-10_S10_L001_R1_001.fastq -2 1a-SScReg-1873-ficol-Ad2-10_S10_L001_R2_001.fastq > 1a.sam`

Jason Buenrostro's paper recommends to use parameters -x2000 and -m1 to ensure that fragments up to 2 kb were allowed to align and the only unique alignment reads were collected(-m1). However the our sequences are 50 bp the maximum length.  

In addition, how to extract the alignment summary when the alignment finished. How to extract the alignment summary from the sam files.  


## 3. Using HOMER for motif discovery and sequencing analysis[Reference](http://homer.salk.edu/homer/ngs/tagDir.html)
1. Download HOMER   
`[czf9697@quser12 ATACseq_data_011317]$ wget http://homer.salk.edu/homer/configureHomer.pl`  
`# install HOMER  `  
`[czf9697@quser12 Homer]$ perl configureHomer.pl -install`
`# Downloading Homer Pacakages `  
`[czf9697@quser12 Homer]$ perl configureHomer.pl -install hg19`  

2. Create "Tag Directory" using HOMER   
The make-directory basically parse through the alignment files and splits the tags into separate files based on their chromosome. The tag directories are like sorted bam files. 
`[czf9697@quser12 ATACseq_data_011317]$ /home/czf9697/Winter_rotation/rawdata/ATACseq_data_011317/Homer/bin/makeTagDirectory ATAC_Tag_Directory *.sam `    

Usually will run the tag directory for different individuals: for example  
`[czf9697@quser10 ATACseq_data_011317]$ /home/czf9697/Winter_rotation/rawdata/ATACseq_data_011317/Homer/bin/makeTagDirectory ./tag_dir_separate/1a_tag 1a.sam`  

Basic Tag Information:   
* tagInfo.txt: what I am expecting for these values? Unique Position? Total Tags? peakSize Estimate? tagsPerBP? averageTagsPerPosition, averageTagLength, averageFragmentGCcontent(what does this mean if the value equals to -1).   
* readLengthDistribution.txt, a histogram of read lengths used for alignment. 99.17% tags have average length of 50 bp.  
* tagCountDistribution.txt: files containing a histogram of clonal read depth, showing the number of reads per unique position.In this project, the experiment looks ideal, with unique reads instead of same reads over and over.   
* tagAutocorrection.txt: a distribution of distances between adjacent reads in the genome. ? 

 


 



