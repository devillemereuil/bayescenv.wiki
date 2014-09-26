## Preparing genotype input files
### Automatic conversion from other formats
The software [PGDSpider](http://www.cmpg.unibe.ch/software/PGDSpider/) can be easily used to convert many different genotype file formats into the typical format required for the suite GESTE/Bayescan/BayeScEnv (see GESTE/Bayescan) in the website.

### Codominant data
An example for codominant data `data_codominantSNP.txt` is provided in the **test folder**. The input file for codominant data consists in a header defining the number of loci and populations. Then the count of the alleles is provided for population 1:

    [loci]=100
    
    [populations]=16
    
    [pop]=1
    1 40 2 29 11
    2 40 2 4 36
    3 40 2 11 29
Thus, here we have 100 loci and 16 populations. Then we indicate that we are starting for population 1, then locus by locus. Locus 1 had 40 haplotypes (this is twice the number of individuals, for diploid species), with 2 different alleles (i.e. a SNP). Over the 40 genotyped alleles, we had 29 of one sort (say 0) and 11 of the other sort (say 1). Alleles are symmetrical, thus it does not matter which allele is the ancestral one.

### Dominant data
For dominant data like AFLP, we get "phenotypes" rather than actual genotypes, thus the file is simpler:

    [pop]=1
    1 20 19
    2 20 16
    3 20 18

Here, for locus 1 (i.e. first band), we tested 20 individuals among which 19 had the band. Here we omit to state that 1 individual had not the band. This can be deduced from the numbers above and allow the method to distinguish between dominant and codominant data.