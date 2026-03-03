-First download you data. Use checksum to verify if you hava completed download your data. It is a code (letter + number) that apear after you have completed the download.

/ md5sum Arabidospis.fa

-Download data from NCBI

/module load SRA-Toolkit/3.2.0-gompi-2024a   # module to donwload SRA data from NCBI

/prefetch SRR7774156.sra  # command to download a few SRA data from NCBI. If have many, use sh job.

-Run fastQc to check quality of your results. 

/fasterq-dump --split-files SRR7774156.sra   # command use to convert SRR files in fastq 

/ interact # use a node for run this command.

/module load FastQC/0.12.1-Java-11
/ fastqc –o results SRR7774156_1.fastq  #command to generate the fastqc.html report

- Copy the html file to your computer. I use the WinSCP! 

<img width="1434" height="630" alt="image" src="https://github.com/user-attachments/assets/1c8fdc6a-6b6d-487c-b3c7-5b1566c9728e" />

 