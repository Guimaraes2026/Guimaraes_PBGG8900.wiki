Welcome to the Guimaraes_PBGG8900 wiki!

Homework 1- Exercise 1
▪	Download the Fasta files using the link:
–	https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing
–	https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing

▪	Log on to the GACRC.
Open Mobax - New session - ssh login teach.gacrc.uga.edu
Got to node Scratch - cd /scratch/fc50043 

▪	Create a directory in your folder named: Exercise_1
Go to Commandline_lab folder
mkdir Exercise_1

▪	Change into this directory.
cd Exercise_1

▪	Transfer the two Fasta files from Local to this Directory.
Go to a new window in the server, and go to the directory where you saved the files - Downloads

scp Fast_1.txt fc50053@txfer.gacrc.uga.edu:/scratch/fc50043/Commandline_lab/Exercise_1/ (mailto:fc50053@txfer.gacrc.uga.edu:/scratch/fc50043/Commandline_lab/)

▪	Create a nano script to count the number of fasta sequences in the files: script.sh
nano Count-fasta.txt

Count_fasta - 
grep ?

▪	Run the script: bash script.sh

