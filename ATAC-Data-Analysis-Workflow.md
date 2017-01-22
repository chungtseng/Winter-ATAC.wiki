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

## 2. RNA sequence Alignment
 