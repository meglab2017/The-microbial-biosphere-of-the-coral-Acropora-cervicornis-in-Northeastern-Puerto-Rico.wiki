Welcome to the The-microbial-biosphere-of-the-coral-Acropora-cervicornis-in-Northeastern-Puerto-Rico wiki!

We will provide a step-by-step tutorial for the data analyses applied to 16S rRNA gene sequences produced though the Illumina platform. The aim of this study was to characterize the prokaryotic biomes of inhabiting __A. cervicornis__ corals sampled at two depths in Puerto Rico.  

Data analyses includes standard python QIIME scripts as well as R packages such as VEGAN,ggplot2,reshape2, devtools, RColorBrewer. This tutorial contains the logical workflow, scripts and necessary intermediary files for the production of the data discussed in the manuscript titled: "The microbial biosphere of the coral _Acropora cervicornis_ in Northeastern Puerto Rico" by Godoy-Vitorino, F., Ruiz-Diaz,C.P., Rivera-Seda, A., Ramírez-Lugo, J.S. and Toledo-Hernández, C.

* **TUTORIAL**

# A total of 1,594,650 reads with Phred scores>20 (in file seq_fna.fasta) underwent chimera identification using usearch61, which will provide a list of chimeric sequences. 
You can download these sequences from NCBI BioProject ID PRJNA379103. 

identify_chimeric_seqs.py -m usearch61 -i seq_fna.fasta --suppress_usearch61_ref -o chimera_checking

# Chimeras were then removed using the “ -n” flag

filter_fasta.py -f seq_fna.fasta -o seqs_chimeras_filtered_corales.fna -s chimera_checking/chimeras.txt -n

# Non-chimeric reads (n=1,538,471 in file seqs_chimeras_filtered_corales.fna from previous script) underwent OTU picking with usearch61. 

pick_otus.py -m usearch61 -i seqs_chimeras_filtered_corales.fna -o usearch61_picked_otus

# Representative set of sequences per OTU was selected using script pick_rep_set.py. The resulting rep_set.fna file is available from this github project.

pick_rep_set.py -i usearch61_picked_otus/seqs_chimeras_filtered_otus.txt -f split_library/seq_fna.fasta -o rep_set.fna

# Greengenes Taxonomy was assigned using the August 2013 Greengenes database with the putput being the full lineage information for each representative sequence 

assign_taxonomy.py -i rep_set.fna -r Gg_13_8_99.taxonomy/gg_13_8_99.fasta -t Gg_13_8_99.taxonomy/gg_13_8_99.gg.tax 

# Sequences greater then 200bp were aligned with 97% similarity.

align_seqs.py -i rep_set.fna -e 200 -p 97.0

#The alignment was filtered to remove positions which are gaps in every sequence, to differentiate between non-conserved positions, which are uninformative for tree building, and conserved positions which are informative for tree building.

filter_alignment.py -i pynast_aligned/rep_set_aligned.fasta -o filtered_alignment

# A phylogenetic tree was built. The resulting rep_set.tree file is available from this tutorial. 

make_phylogeny.py -i filtered_alignment/rep_set_aligned_pfiltered.fasta -o rep_set.tre









