- Create a nano file with your SRA codes \
nano rose_data.txt   \

-create a list the files for download com hi-C, Ilumina e Pac-bio data of rose.
SRX24805347
SRX24803190
SRX24803145

- Create a bash job to download multiple sequences

/nano download_NCBI_Data.sh 

#!/bin/bash \
#SBATCH --job-name=Download_NCBI_Data \
#SBATCH --partition=batch \
#SBATCH --mail-type=ALL" \
#SBATCH --mail-user=fc50043@uga.edu" \
#SBATCH --ntasks=1" \
#SBATCH --mem=30gb" \
#SBATCH --time=08:00:00 \
#SBATCH --output=Download_data_NCBI_%j.out"   \
#SBATCH --error=BLAST+.%j.err" \
cd $SLURM_SUBMIT_DIR" \
ml SRA-Toolkit/3.2.0-gompi-2024a" \
prefetch --option-file rose_data.txt"  \ # txt file with SRA codes

LIMIT of 20GB to download. Use   prefetch --max-size 0 "$ACC", if want to increase.

- Run job 
sbatch download_NCBI_Data.sh

-Run fastQc to check quality of your results. 

\fasterq-dump --split-files SRR7774156.sra   # command use to convert SRR files in fastq 

\interact # use a node for run this command.

\ module load FastQC/0.12.1-Java-11

\ fastqc –o results SRR7774156_1.fastq  #command to generate the fastqc.html report