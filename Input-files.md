## Preparing genotype input files
### Automatic conversion from other formats
The software [PGDSpider](http://www.cmpg.unibe.ch/software/PGDSpider/) can be easily used to convert many different genotype file formats into the typical format required for the suite GESTE/BayeScan/BayeScEnv (see GESTE/Bayescan) in the website.

### Codominant data
An example for codominant data `data_codominantSNP.txt` is provided in the **test folder**. The input file for codominant data consists in a header defining the number of loci and populations. Then the count of the alleles is provided for population 1:

    [loci]=100
    
    [populations]=16
    
    [pop]=1
    1 40 2 29 11
    2 40 2 4 36
    3 40 2 11 29
    .
    .
    .

    [pop]=2
    1 40 2 14 26
    .
    .

Thus, here we have 100 loci and 16 populations. Then we indicate that we are starting for population 1, then locus by locus. Locus 1 had 40 haplotypes (this is twice the number of individuals, for diploid species), with 2 different alleles (i.e. a SNP). Over the 40 genotyped alleles, we had 29 of one sort (say 0) and 11 of the other sort (say 1). Alleles are symmetrical, thus it does not matter which allele is the ancestral one.

### Dominant data
For dominant data like AFLP, we get "phenotypes" rather than actual genotypes, thus the file is simpler:

    [pop]=1
    1 20 19
    2 20 16
    3 20 18

Thus, for locus 1 (e.g. first band), we tested 20 individuals among which 19 had the band. Here we omit to state that 1 individual had not the band. This can be deduced from the numbers above and allow the method to distinguish between dominant and codominant data.

### Intensity band data
BayeScEnv inherits BayeScan ability to handle band intensity data as yielded by AFLPs. More explanations and tools to handle such data can be find in [Bayescan's 2.1 package](http://cmpg.unibe.ch/software/BayeScan/download.html).

### SNP Genotype matrix
Again, just as in BayeScan, BayeScEnv can read SNP genotype matrices in which genotypes are coded 0, 1 or 2 respectively for the minor homozygous, heterozygous and major homozygous individuals. This option is triggered by the `-snp` tag when running BayeScEnv, or by checking the corresponding box in the GUI. As stated in BayeScan's manual, if one is not interested in the Fis estimation, one is better off with the codominant data specification above.