# A simple awk command will get us there. 
`awk '{if ($1 > 22) print $2}' raw-TN-data.bim > TUNISIA.xchrsnps `

`plink --noweb --bfile raw-TN-data  --exclude TUNISIA.xchrsnps --make-bed --out TUN_autosomes` 

# **Identification of individuals with elevated missing data rates or outlying heterozygosity rate**

# **At the shell prompt type **
`plink --noweb  --bfile TUN_autosomes --missing --out TUN_autosomes` to create the files _raw-TN-data.imiss_ and _raw-TN-data.lmiss_. The fourth column in the imiss file (N_MISS) gives the number of missing SNPs and the sixth column (F_MISS) gives the proportion of missing SNPs per individual.

# **At te shell prompt type** 
`plink  --noweb --bfile TUN_autosomes --het --out TUN_autosomes` to create the file TUN_autosomes .het where the third column gives the observed number of homozygous genotypes [O(Hom)] and the fifth column gives the number of non-missing genotypes [N(NM)], per individual.

# ** Identification of duplicated or related individuals**
To reduce the computational complexity the number of SNPs used to create the IBS matrix can be reduced by pruning the dataset so that no pair of SNPs (within a given number of base-pairs) has an r2 greater that a given threshold (typically 0.5). 
a list of regions in high-LD-regions can be downloaded from  
In real datasets where LD is present the data can be pruned by typing at the shell prompt 
‘plink --noweb --bfile TUN_autosomes --exclude high-LD-regions.txt --range --indep-pairwise 50 10 0.8 --out TUN_autosomes’ to create the file TUN_autosomes.prune.in, the list of SNPs to be kept in the analysis. 
This also excludes SNPs from extended regions of high LD listed in high-LD-regions.txt.

Type ‘plink --bfile raw-GWA-data –-extract raw-GWA-data.prune.in –-genome --out raw-GWA-data’ at the shell prompt to generate pair-wise IBS for all pairs of individuals in the study based on the reduced marker set. 
▲ critical step Because this step can take much time it is advised to prefix above command with the Unix command nohup to allow the command to continue running on the machine after user log out. Placing an ampersand (&) at the end of the command will free the Unix terminal for further use.
 Type ‘perl run-IBD-QC.pl raw-GWA-data’ at the unix prompt to identify all pairs of individuals with an IBD > 0.185. The code looks at the individual call rates stored in raw-GWA-data.imiss and output the ids of the individual with the lowest call-rate to ‘fail-IBD-QC.txt’ for subsequent removal


Outliers :

Je suis tout à fait d'accord avec toi Lilia pour les outliers la liste est la suivante
MC0044, MC0059, TC0133, MC0029, MC0112 et TC0198 
donc il faut éliminer ces individus dès le départ de data globale pour qu'on puisse completer l'analyse :) 

grep 'MC0044\|MC0059\|TC0133\|MC0029\|MC0112\|TC0198' raw-TN-data.fam |  awk '{print $1,$2}'  > list.indiv.outliers.txt

Eliminer les outliers :
plink --noweb --bfile TUN_autosomes --remove list.indiv.outliers.txt --make-bed --out TUN_autosomes.ss.outliers

Merge et contrôle qualité des datas : 

This step is conducted by merging study genotypes to North African brena henn data from seven ethnic populations. The genotypes from the two studies must match for strand so not to introduce error. Because not all SNPs are required for this analysis the more difficult to align A→T and C→G SNPs can be omitted. To create a new bed file excluding from the TUN data those SNPs which do not feature in the genotype data of the seven original North African populations (Brena henn data)

créer une liste des snps Nafrican data du fichier .bim de ce fait dans le dossier : /PUCE-Affy-Article/Majdi-data-analyse-01-09-2015/data/NAFR, on crée la liste des snps avec cette commande :  

`cut -f2 NAfrica_Bas.bim > list-snps-NAfrica.txt`


Puis sur le terminal dans le dossier TUN on fait :  
(i) ‘plink --noweb --bfile 3-TUN_autosomes.ss.outliers --extract ../NAFR/list-snps-NAfrica.txt --make-bed --out 4-TUN_autosomes.ss.outliers.NAf-snps’  at the unix prompt.

Merge the 4-TUN_autosomes.ss.outliers.NAf-snps files with the HapMap data and extract the pruned SNP set by typing 

(ii) ‘plink --noweb --bfile 4-TUN_autosomes.ss.outliers.NAf-snps --bmerge ../NAFR/NAfrica_Bas-new.bed  ../NAFR/NAfrica_Bas-new.bim ../NAFR/NAfrica_Bas-new.fam --extract TUN_autosomes.prune.in  --make-bed --out 5-TUN_autosomes.NAfrican.pop.pruned’. 
