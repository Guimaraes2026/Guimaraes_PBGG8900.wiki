Homework
Introduction to Blast.

6. Loading the program "Blast"
Download the Zebrafish protein sequences.

**curl -o ** zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

**wget or curl** -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download # curl is better becouse you can specified the file to download using -o and the nome of the file. Here only ptn sequences.

**gunzip** zebrafish.1.protein.faa.gz # unzip file

7. Make database for blast. [Sapelo2 link](https://wiki.gacrc.uga.edu/wiki/BLAST_Databases-Sapelo2).

**makeblastdb**

8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database. USE sh bash.

**cp** /work/pbgg8900/instructor_data/mgProteome.fasta .

9. Discuss the results.

10. Run the same commands using program "Diamond".