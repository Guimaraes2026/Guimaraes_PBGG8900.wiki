Homework
Introduction to Blast.

6. Loading the program "Blast" 

Download the Zebrafish protein sequences.

"curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download"

**wget or curl** -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download # curl is better because you can specified the file to download using -o and the name of the file. Here only ptn sequences.

"gunzipzebrafish.1.protein.faa.gz"   # unzip file

7. Make database for blast. [Sapelo2 link](https://wiki.gacrc.uga.edu/wiki/BLAST_Databases-Sapelo2).

"module load blast"  # to see options of Blast in Sapelo 2

"module load BLAST+/2.16.0-gompi-2024a" # load this version of Blast" 
   
"makeblastdb -in zebrafish.1.protein.faa -out zebrafish_db -dbtype prot" # to make your database

8. Run blast to compare "mgProteome.fasta" peptide sequence to Zebrafish database. # USE sh bash.

"cp /work/pbgg8900/instructor_data/mgProteome.fasta ." #copy file fasta from instructor diretory to your directory to run blast; it contain the queries.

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

- my option outfmt only show statistics. To see aligments, modify nano file and use -outfmt0

9. Discuss the results.
"cut -f1 Blast_results.tsv | sort | uniq | wc -l"  # count number of blast results with at least one confident hit - total 191\

"awk '$3 >= 30 && $11 <= 1e-5 {print $1}' Blast_results.tsv | sort | uniq | wc -l" # selecting using evalue and >30% if identity.\

"grep -c "^>" mgProteome #count number of queries \

BLASTP analysis of 476 protein queries against the zebrafish genome, using an E-value threshold of 1e−5 and a minimum sequence identity of 30%, identified significant hits for 191 sequences, with 122 classified as high-confidence matches.

10. Run the same commands using program "Diamond". 

"module avail diamond" \
"module load DIAMOND/2.1.15-GCC-13.3.0 \
"diamond makedb --in zebrafish.1.protein.faa -d zebrafish_db" \

nano Blastp_commands_diamond.sh \
#!/bin/bash \
#SBATCH --job-name=Diamond_zebrafish \
#SBATCH --partition=batch \
#SBATCH --ntasks=1 \
#SBATCH --mem=10G \
#SBATCH --time=04:00:00 \
#SBATCH --output=Diamond_%j.out \
#SBATCH --error=Diamond_%j.err \

cd $SLURM_SUBMIT_DIR
module load DIAMOND/2.1.15-GCC-13.3.0

diamond blastp \
  --query mgProteome.fasta \
  --db zebrafish_db.dmnd \
  --out Diamond_results.tsv \
  --outfmt 6 \
  --evalue 1e-5 \
  --max-target-seqs 5 \
  --threads 1

sbatch Blastp_commands_diamond.sh

FINAL CONCLUSION - A total of 476 queries were submitted to the Diamond search against the zebrafish protein database.
The search produced 12,267 hits in total. Among these, 6,413 queries had at least one significant hit, and 555 hits met the high-confidence criteria (e-value ≤ 1e-5 and identity ≥ 30%). After filtering for high-confidence matches among the original queries, 204 queries remained. These results indicate that approximately 43% of the submitted queries found reliable matches in the zebrafish proteome under the chosen parameters.

A total of 476 queries were submitted to the BLAST search against the zebrafish protein database. The search produced 695 hits in total. Among these, 191 queries had at least one significant hit, and 122 queries met the high-confidence criteria (e-value ≤ 1e-5 and identity ≥ 30%). These results indicate that approximately 26% of the submitted queries found reliable matches in the zebrafish proteome under the chosen parameters.

