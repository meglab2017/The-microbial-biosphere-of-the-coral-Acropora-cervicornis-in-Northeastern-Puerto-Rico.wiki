Welcome to the The-microbial-biosphere-of-the-coral-Acropora-cervicornis-in-Northeastern-Puerto-Rico wiki!

We will provide a step-by-step tutorial for the data analyses applied to 16S rRNA gene sequences produced though the Illumina platform. The aim of this study was to characterize the prokaryotic biomes of inhabiting __A. cervicornis__ corals sampled at two depths in Puerto Rico.  

Data analyses includes standard python QIIME scripts as well as R packages such as VEGAN,ggplot2,reshape2, devtools, RColorBrewer. This tutorial contains the logical workflow, scripts and necessary intermediary files for the production of the data discussed in the manuscript titled: "The microbial biosphere of the coral _Acropora cervicornis_ in Northeastern Puerto Rico" by Godoy-Vitorino, F., Ruiz-Diaz,C.P., Rivera-Seda, A., Ramírez-Lugo, J.S. and Toledo-Hernández, C.

* **TUTORIAL**

# A total of 1,594,650 reads with Phred scores>20 (in file seq_fna.fasta) underwent chimera identification using usearch61, which will provide a list of chimeric sequences. 
You can download these sequences from NCBI BioProject ID PRJNA379103. 

identify_chimeric_seqs.py -m usearch61 -i seq_fna.fasta --suppress_usearch61_ref -o chimera_checking

# Chimeras were then removed using the “ -n” flag

filter_fasta.py -f seq_fna.fasta -o seqs_chimeras_filtered_corales.fna -s chimera_checking/chimeras.txt -n

# Non-chimeric reads (n=1,538,471 in seqs_chimeras_filtered_corales.fna) underwent OTU picking with usearch61 

pick_otus.py -m usearch61 -i seqs_chimeras_filtered_corales.fna -o usearch61_picked_otus









