## Data: Welcome to the Outer Rim

GRIEVOUS works on an arbitrary number of datasets **n** (i.e., GRIEVOUS handles dataset homogenization for however many datasets you require), but for the basis of the GRIEVOUS tutorial let's assume your **n = 3**. Specifically, let's assume you are attempting to consistently index and orient variants for one set of summary statistics and two different genotype datasets relating to the autoinflammatory condition sarcoidosis. GRIEVOUS can handle operating on a single modality (i.e., only on genotype datasets, or only summary statistics) if desired, but to highlight the full usage, the tutorial will walk-through the mixed modality case.

Okay with the preamble out of the way, let's define our datasets and their paths on our compute platform:

 1) Summary Statistics (**MuSSFtafar**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/MuSSFtafar`
 2) Genotype Dataset 1 (**Tatooine**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Tatooine`
 3) Genotype Dataset 2 (**Utapau**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau`

Notice each dataset is defined by the parent directory here, not the individual files. Curious as to where you can find these datasets to follow along with the tutorial? Jump on over to the [GRIEVOUS Tutorial: Datasets and Validation](https://github.com/jvtalwar/GRIEVOUS/tree/master/GRIEVOUS_Tutorial) page. 
 - **Note**: If you are following along with the provided tutorial data, you can skip the following preprocessing steps (as we have already performed them for you). However, we still strongly recommend going through this section so you are familiar with the necessary preprocessing steps before running `grievous` on your specific genomic dataset. 

## Preprocessing:

### Partition Files to the Chromosomal-Level and Conversion to PLINK2 binaries.

Okay now with our datasets and paths defined we need to ensure two things. First, that our files are defined at the chromosomal resolution. Second, that our **genotype** files are in the correct format (i.e., PLINK2 binary format). Let's take a look at what the files for each dataset should look like:

 1) Summary Statistics (**MuSSFtafar**): 

<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/SSF_Files.png"></p>


<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/UniqueSSFChrom.png" width = 390></p>

 - For summary statistics, the .ssf extension is not mandatory, it just allows for automatic file detection by `grievous realign`. The key takeaway is that summary statistics must be defined at the chromosomal resolution, and that the chromosomal index must be in the set of {1-22, X, Y, MT} as previously mentioned, with no more than one chromosome found per chromosomal file (**Note:** the above file is an example and not a full **ssf**, it is solely meant to illustrate that for any given **ssf** file the chromosomal level column is the same). Given the heterogeneity in which summary statistics are provided, we sadly cannot provide you with an automatic parser for **ssf** file splitting. When formatting and partitioning your summary statistic data, **ensure the effect allele is defined as the ALT allele**. This is needed to correctly orient effect sizes when variants exist in the reverse orientation in a database. If you are unsure of how to begin though, feel free to reach out, or perhaps ask your favorite LLM of choice (e.g., GPT-4, Gemini, etc.).


 2) Genotype Dataset 1 (**Tatooine**) and Genotype Dataset 2 (**Utapau**):
<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/GenoFilesOrganization.png"></p>

  - Both genotype datasets should be stored in the [PLINK2 binary file format](https://www.cog-genomics.org/plink/2.0/input#pgen) (i.e., pgen, pvar, and psam) and defined at a chromosome-level resolution, as shown above. Similar to **ssfs**, it is required that the chromosomal index must be in the set of {1-22, X, Y, MT}. You can usually check this in your **pvar** files by examining the `#CHROM` column. If your genotype files are not at the correct resolution or file format, we suggest you consult the [PLINK2 documentation](https://www.cog-genomics.org/plink/2.0/data#make_pgen), which covers almost any and all manners of file conversions and splits. 
    - Have a VCF and don't know how to convert it to the `grievous` expected PLINK2 binary file format above? There's a [page]() for that!
    - Don't know where to look? Well for chromosome-level resolution, you may find the `--chr` flag helpful.
    - Similarly for PLINK2 binary conversion you likely will find the `--make-pgen` flag suits your purpose.

### Ensure Genome Assembly Consistency:

Similar to GWAS and PRS data quality control, it is essential that you validate that the reference assembly used for all your datasets of interest is consistent. Different genome assemblies (e.g., GRCh37 vs. GRCh38) can return different positions for the same variants, which in turn would bypass the guarantee provided by the GRIEVOUS database. 

If after verification, you notice that one or more of your datasets of interest were aligned (or in the case of summary statistics defined) to different reference genomes, use [LiftOver](https://genome.ucsc.edu/cgi-bin/hgLiftOver) to bring these divergent datasets to the same reference build.
 - For example usage, you might find [this page](https://genome.sph.umich.edu/wiki/LiftOver) helpful  

### Ensure Strand Orientation Consistency:

Again, similar to GWAS and PRS data quality control, it is also necessary that all datasets of interest are oriented to the same strand. Most bioinformatics applications require variants to be on the reference strand. If different datasets are defined according to different strands, it will necessarily interfere with the allowable alleles at each position in a GRIEVOUS database. Moreover, it complicates the orientation of palindromic/ambiguous SNPs. To validate strand consistency, we recommend employing strand-flipping tools such as [snpflip](https://github.com/biocore-ntnu/snpflip).

### Reformat Genotype Dataset IDs (Optional, but Strongly Recommended):

To fully utilize the set of GRIEVOUS recovered variants across datasets, we strongly recommend investigating the nature of your genotype dataset IDs (this is not needed for SSFs). If your genotype dataset uses rsIDs at all, we advise converting to chromosome- and position-based IDs. While GRIEVOUS will handle any ID format seamlessly, plink2 may not be able to update the needed realignment for variants with unequal duplicate IDs. For example consider the following case: 

| CHR  | POS | ID | REF | ALT |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| 9 | 87531 | rs635987 | CT | CA |
| 9 | 87531 | rs635987 | T | A |

In such a case, the unequal duplicate ID will cause plink2 to raise issues come allele reorientation to the GRIEVOUS specified realignment standard even though this is a valid biallelic variant (the reasoning for this ties to how plink2 stores and allows users to remove duplicates). The following template script serves as one way to convert your IDs to chromosome- and position-based IDs (specifically, the GRIEVOUS standard) for a particular set of chromosome-level pfiles: 

 ```bash
currentChrom=3 
basePath=~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau
plink2 --pfile $basePath/chr$currentChrom --make-pgen --set-all-var-ids @:#:\$r:\$a --new-id-max-allele-len 1000 --out $basePath/chr$currentChrom.resetIDs
```

To better understand the mechanisms behind this reformatting command we refer you to the relevant [Plink2 documentation](https://www.cog-genomics.org/plink/2.0/data#set_all_var_ids). To better understand the nature of this problem, we refer you to the following discussions regarding handling variant duplication issues with responses by plink2's creator in accordance with this step: 1) [Duplicate Variant IDs Issue](https://www.biostars.org/p/392780/) 2) [Duplicate Variant IDs](https://groups.google.com/g/plink2-users/c/GVqKRvTiF4w).

## Formatting:

Okay now with preprocessing out of the way, we can discuss formatting. GRIEVOUS defines an internal standard for metadata stored by both **pvars** and **ssfs** (or in other words the columnar labels in your file). At minimum, any **pvar** file needs information relating to: 1) Chromosome (CHR) 2) Position (POS) 3) the dataset defined index (ID) 4) Reference Allele (REF) 5) Alternative Allele (ALT). Similarly, any **ssf** file requires the same 5 fields and also a 6th field: 6) Effect size (BETA).

The expectation of column fields for input data for GRIEVOUS are defined above in parentheses. For convenience we list them below as well. It is not essential that all files follow the exact GRIEVOUS standard. Users are allowed to provide a mapping file that informs GRIEVOUS how to translate file specific standards to GRIEVOUS standards during `grievous realign`. Speaking of `grievous realign` I think it's just about that time! 


| Column Information  | GRIEVOUS Standard |
| ------------- | ------------- |
| Chromosome  | CHR  |
| Position  | POS  |
| Dataset Index  | ID  |
| Reference Allele  | REF |
| Alternate Allele  | ALT |
| Effect Size*  | BETA  |

*= required for **ssf** files only
