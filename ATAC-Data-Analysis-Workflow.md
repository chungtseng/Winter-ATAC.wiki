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
	Per base sequence quality 	Per title sequence quality 	Per sequence quality scores 	Per base sequence content 	Per sequence GC content 	Per base N content 	Sequence length distribution 	Sequence duplication levels 	Overrepresented sequences 	Adaptor control 	Kmer content 
1a R1				W					W		W
1aR2				W							W
2aR1				W	W						F
2aR2				W	W						W
3bR1				F							F
3bR2				F							W
3cR1				F							F
3cR2				F							W
3DR1				F							W
3DR2				F							W
3ER1				W							F
3ER2				W							W
4aR1				W	W						W
4aR2				F	W						W
5aR1				W							W
5aR2				F							W
6aR1				W							W
6aR2				F							W
7aR1				W	W						F
7aR2				F	W						W
8aR1				W	W						F
8aR2				W	W						W
9aR1				W							W
9aR2				F							W
10aR1				W							W
10aR2				F							W
11aR1				W							W
11aR2				F							W

## 2. RNA sequence Alignment
 