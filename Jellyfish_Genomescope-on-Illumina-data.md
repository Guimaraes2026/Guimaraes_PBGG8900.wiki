Run Genomescope on Illumina data of Cherokee Rose (Run jellyfish)

Data are in Cherokee_rose / Jellyfish / Illumina_data

Path to dataset
cp -r /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data . \
- to copy all file in the folder use  cp -r

- Run jellyfish in bash script – nano Jellyfish_Illumina_data.sh

#!/bin/bash \

#SBATCH --job-name=Jellyfish_illumina\
#SBATCH --partition=batch\
#SBATCH --mail-type=ALL\
#SBATCH --mail-user=[fc50043@uga.edu](mailto:fc50043@uga.edu)\
#SBATCH --ntasks=1\
#SBATCH --mem=30gb\
#SBATCH --time=08:00:00\
#SBATCH --output=jellyfish_illumina_%j.out\
#SBATCH --error=BLAST+.%j.err \
cd $SLURM_SUBMIT_DIR \
ml Jellyfish/2.3.1-GCC-13.3.0 \
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf \
jellyfish histo reads.jf > reads.histo\

sbatch Jellyfish_Illumina_data.sh\

<img width="951" height="285" alt="image" src="https://github.com/user-attachments/assets/4383d07a-085a-4bf3-a00f-02eb25069d3c" />

<img width="558" height="208" alt="image" src="https://github.com/user-attachments/assets/859cd29f-2fda-4cf8-a646-14333d147d23" />

