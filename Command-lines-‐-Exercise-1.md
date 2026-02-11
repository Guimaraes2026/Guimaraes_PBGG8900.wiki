
Homework 1- Exercise 1 ▪ Download the Fasta files using the link: – https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing – https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing

▪ Log on to the GACRC. Open Mobax - New session - ssh login teach.gacrc.uga.edu Got to node Scratch - cd /scratch/fc50043

▪ Create a directory in your folder named: Exercise_1 Go to Commandline_lab folder mkdir Exercise_1

▪ Change into this directory. cd Exercise_1

▪ Transfer the two Fasta files from Local to this Directory. Go to a new window in the server, and go to the directory where you saved the files - Downloads

scp Fasta_1.txt [fc50053@txfer.gacrc.uga.edu](mailto:fc50053@txfer.gacrc.uga.edu):/scratch/fc50043/Commandline_lab/Exercise_1/ scp Fasta_2.txt [fc50053@txfer.gacrc.uga.edu](mailto:fc50053@txfer.gacrc.uga.edu):/scratch/fc50043/Commandline_lab/Exercise_1/

NOT work at all!!! Use WinSCP!/

▪ Create a nano script to count the number of fasta sequences in the files: script.sh

"nano_count_fasta.sh
#!/bin/bash
for file in "$@"
do
    count=$(grep -c "^>" "$file")
    echo "$file: $count sequences"
done" 

$@ → run script;  grep -c and count for all files list in the execution of scrip; 
dont need to add files names in the script

▪ Run the script: 
"bash script.sh bash nano_count_fasta.sh arquivo.Fasta_1.txt Fasta_2.txt  # additional command to execute a sh file is ./count_fasta...

Results - Fasta_1 - 11 seq; Fasta_2 - 4 seq