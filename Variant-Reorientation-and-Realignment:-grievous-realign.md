Before we jump into reorientation and realignment with `grievous realign`, let's revisit our genomic datasets of interest: 

 1) Summary Statistics (**MuSSFtafar**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/MuSSFtafar`
 2) Genotype Dataset 1 (**Tatooine**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Tatooine`
 3) Genotype Dataset 2 (**Utapau**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau`

Given that we have 3 genomic datasets of interest to orient and align, we must run `grievous realign` three times **with the same GRIEVOUS database**, one for each dataset. Before we actually run `grievous realign` though let's take a look at the command's general usage and break down the flags one by one: [grievous realign: Usage and Arguments Explained](https://github.com/jvtalwar/GRIEVOUS/wiki/grievous-realign:-Usage-and-Arguments-Explained).

## Summary Statistics:

Let's begin with our summary statistics file (SSF). By starting with our SSF, this will ensure that all variants common across all datasets will be oriented in the direction of our summary statistics. For those attempting to validate or verify a reported PRS, this provides the advantage of consistent PRS bounds (i.e., max and min). Note, it is not necessary to start with summary statistics as GREIVOUS will handle changing the effect size of all reverse dataset variants.

Okay, now with the reasoning for starting with our SSF out of the way, we need to verify that our SSFs align with [GRIEVOUS' columnar expectations](https://github.com/jvtalwar/GRIEVOUS/wiki/Data,-Preprocessing,-And-Formatting#formatting). Let's take a look at our SSF again:

<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/SSF_Grievous_Standard_Divergence.png" width = 690></p>



- Mention starting here as ensures all intersected variants will be oriented in the direction of our summary statistics.
- First need to highlight that not all grievous standards are set - need a mapping file (or to rename our columns). Show the mapping file
- Mention that don't need file-type flag as automatic detection can resolve from extension. If extension is not in set {pvar, ssf} will need to use this flag.

## Genotype realignment files with PLINK2

Add separate page with note on instances of rsID duplication and discrepant alleles - the importance of --set-all-var-ids.