## The Problem: Guaranteeing Cross Dataset Variant Orientation Consistency 

Orientation and recovery... these are the banes of anyone who works with variant-level data. The integrity of any multi-cohort GWAS and/or PRS formulation, validation, and deployment is fundamentally dependent upon the quality of data (i.e., variants) upon which it was conducted. For example, imagine the following scenario: You have performed a GWAS and formulated a novel PRS for your phenotype under investigation and observed remarkable stratification potential, outperforming current reported state-of-the-art on a held-out portion of your discovery set. However, come time to assess performance in an independent cohort, you observe horrid generalization (e.g., AUC = 0.5). What could be going wrong? Well either you markedly overfit to your training cohort's data, in which case you need to rethink your approach, or there is a divergence in the features between your training/validation dataset and test set. While population differences are expected between different datasets, a significant and systematic divergence in minor allele frequency (MAF) between cohorts is strongly suggestive of feature orientation divergences between your datasets. Let's dive deeper into this hypothetical and examine variant MAF frequency distributions between our two cohorts: 

<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/MAF_Divergence.png"></p>
 
Uh oh, the dreaded **V** phenomenon! MAF should generally be expected to follow Y = X relationship (i.e., fall around the dotted line), but observing a clear subset of variants exhibiting a Y = 1-X relationship is strongly suggestive that certain variants exist in opposing variant orientations across datasets your datasets. Why is this happening? Well let's take a look:

<img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/Opposite_Orientations.png">

Certain SNPs common to both cohort 1 and cohort 2 define their REF and ALT alleles backwards from one another, which directly affects the way allele counts are stored. For example, for the variant on CHR 8 at POS 3846976, a count of 0 **C**s in cohort 1 equates to a count of 2 **T**s in cohort 2 in terms of the underlying genotype **TT**. Thus to ensure feature consistency between our datasets, we must reorient all divergent orientation variants to the same REF ALT allele standard.

Okay so now (hopefully) you comprehend the importance of guaranteeing consistent variant orientation between your datasets. Orientation though is only half of the problem. We also need to worry about variant recovery.

Unsystematic variant indexing standards serve as another barrier, blocking our path to genomic enlightenment. In the above figure, note that cohort 1 and cohort 2 use different indices, or IDs for their variants. Specifically, cohort 1 utilizes a colon separated format (CHR:POS:REF:ALT) while cohort 2 utilizes rsIDs. Why is this a problem? Well 

However, perhaps you've also noticed the blue arrows in the above illustration with the message **DIVERGENT INDEXING**. 

Curious as to what is happening here and how it can obfuscate your  


(despite your best efforts to harmonize variant orientations)



Still lost? Perhaps I'll let Chris Tucker and Jackie Chan explain: https://www.youtube.com/watch?v=y9VNpjlZdrs

Tableau/Rosetta Stone 

## GRIEVOUS: Database

<img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/Grievous_Dictionary.png" width = 350>