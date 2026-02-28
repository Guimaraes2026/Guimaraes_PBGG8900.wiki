- Create a nano file with your SRA codes

/nano rose_data.txt   
# create a list the files for download com hi-C, Ilumina e Pac-bio data of rose.
SRX24805347
SRX24803190
SRX24803145

- Create a bash job to download multiple sequences

/nano download_rose_data.sh 

"#!/bin/bash"
"/#SBATCH --job-name=Download_NCBI_Data"
"/#SBATCH --partition=batch"
"/#SBATCH --mail-type=ALL"
"/#SBATCH --mail-user=fc50043@uga.edu"
"/#SBATCH --ntasks=1"
"/#SBATCH --mem=30gb"
"/#SBATCH --time=08:00:00
"/#SBATCH --output=Download_data_NCBI_%j.out"    # nao vai salvar por cima se rodar mais de uma vez
"/#SBATCH --error=BLAST+.%j.err"
"/cd $SLURM_SUBMIT_DIR"
"/ml SRA-Tollkit/3.2.0-gompi-2024a"
"/prefetch --option-file rose_data.txt"  # txt file with SRA codes

- Run job 
"sbatch download_rose_data.sh.sh"