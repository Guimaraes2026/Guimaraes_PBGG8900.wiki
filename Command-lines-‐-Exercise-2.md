Homework
Introduction to Blast.

6. Loading the program "Blast" 

Download the Zebrafish protein sequences.

"curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download"

**wget or curl** -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download # curl is better because you can specified the file to download using -o and the name of the file. Here only ptn sequences.

"gunzipzebrafish.1.protein.faa.gz"  # unzip file

7. Make database for blast. [Sapelo2 link](https://wiki.gacrc.uga.edu/wiki/BLAST_Databases-Sapelo2).

"module load blast"  #to see options of Blast in Sapelo 2

"module load BLAST+/2.16.0-gompi-2024a" #load this version of Blast" 
   
"makeblastdb -in zebrafish.1.protein.faa -out zebrafish_db -dbtype prot"

8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database. # USE sh bash.

"cp /work/pbgg8900/instructor_data/mgProteome.fasta ." #copy file fasta from instructor diretory to your directory to run blast

"nano Blastp_commands.sh"  
#!/bin/bash
#SBATCH --job-name=Blast_zebrafish \ 
#SBATCH --partition=batch \
#SBATCH --mail-type=ALL \
#SBATCH --mail-user=fc50043@uga.edu \
#SBATCH --ntasks=1 \
#SBATCH --mem=10gb \
#SBATCH --time=08:00:00 \
#SBATCH --output=Blast_%j.out \   # nao vai salvar por cima se rodar mais de uma vez
#SBATCH --error=BLAST+.%j.err \
cd $SLURM_SUBMIT_DIR \
module load BLAST+/2.16.0-gompi-2024a \
blastp \
-query mgProteome.fasta \
-db zebrafish_db \
-out Blast_results.tsv \
-evalue 1e-5 \
-max_target_seqs 5 \
-num_threads 1 \
-outfmt 6

"sbatch Blastp_commands.sh"  # file with commands (Blastp_commands) needs to be in the same directory than db and query files.  

9. Discuss the results.

10. Run the same commands using program "Diamond".