Before we jump into reorientation and realignment with `grievous realign`, let's revisit our genomic datasets of interest: 

 1) Summary Statistics (**MuSSFtafar**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/MuSSFtafar`
 2) Genotype Dataset 1 (**Tatooine**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Tatooine`
 3) Genotype Dataset 2 (**Utapau**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau`

Given that we have 3 genomic datasets of interest to orient and align, we must run `grievous realign` three times **with the same GRIEVOUS database**, one for each dataset. Before we actually run `grievous realign` though let's take a look at the command's general usage and break down the flags one by one: [grievous realign: Usage and Arguments Explained](https://github.com/jvtalwar/GRIEVOUS/wiki/grievous-realign:-Usage-and-Arguments-Explained).

## Summary Statistics:

Let's begin with our summary statistics file (SSF). By starting with our SSF, this will ensure that all variants common across all datasets will be oriented in the direction of our summary statistics. For those attempting to validate or verify a reported PRS, this provides the advantage of consistent PRS bounds (i.e., max and min). Note, it is not necessary to start with summary statistics as GREIVOUS will handle changing the effect size of all reverse dataset variants.

Okay, now with the reasoning for starting with our SSF out of the way, we need to verify that our SSFs align with [GRIEVOUS' columnar expectations](https://github.com/jvtalwar/GRIEVOUS/wiki/Data,-Preprocessing,-And-Formatting#formatting). Let's take a look at our SSF again:

<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/SSF_Grievous_Standard_Divergence.png" width = 690></p>

Hmmm, close but no cigar. We have all the necessary information in our chromosome-level SSFs, but one of our columns (SNP_ID) diverges from the GRIEVOUS formatting standard. There are two general solutions to the problem of discrepant column names: 1) We change column names from the current format to the GRIEVOUS format for all our chromosome-level SSFs (this seems inconvenient) or 2) we provide grievous a mapping file to translate divergent columns. Let's go with option 2.

A GRIEVOUS mapping file is a white-space delimited file with two elements per line: 1) The original column name that diverges from the GRIEVOUS expected format 2) the corresponding GRIEVOUS formatted column name. Let's create the following GRIEVOUS mapping file for our SSF at `~/GRIEVOUS_Tutorial/ssfMapping.txt`.   

```
SNP_ID   ID
```

Now with our mapping file in hand we can go ahead and realign our SSF with GRIEVOUS! 

```bash
#! /bin/bash
# ADD JOB SCHEDULER (e.g., Slurm, SGE) PARAMS HERE IF NEEDED

source activate ~/miniconda3/envs/GRIEVOUS_ENV # <-- activate the environment in which grievous is installed 

database=Tutorial_Sarcoidosis # <-- define our grievous database

start_time=$SECONDS # track script run time (optional)

#Parallelization (Slurm); Modify according to workflow of choice
chroms=(1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X)
currentChrom=${chroms[$SLURM_ARRAY_TASK_ID - 1]}

currentFile=~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/MuSSFtafar/chr$currentChrom.ssf # <-- define chromosomal-level SSF to be grievous realigned  
writePath=~/GRIEVOUS_Tutorial/grievousRealigned/SSF # <-- define write path directory (ensure this directory has been created first) 
mappingFile=~/GRIEVOUS_Tutorial/ssfMapping.txt # <-- define our mapping file that 'translates' current divergent columns to the grievous standard (if needed)

grievous realign --file $currentFile --database $database -w $writePath --mapping $mappingFile --verbose --return_all

elapsed=$(( SECONDS - start_time ))
eval "echo Total Run Time/Elapsed time for CHR $currentChrom\: $(date -ud "@$elapsed" +'$((%s/3600/24)) days %H hr %M min %S sec')"
```

Some key points to note:
1.  Observe that we didn't pass in `--file-type ssf` here (though we could have if we desired). As our file ended with a .ssf extension, GRIEVOUS was able to automatically proceed. However, if your SSF files do not have this extension, ensure then that you pass in `--file-type ssf` when running `grievous realign`
2.  We are running `grievous realign` in verbose mode. This is recommended as it will provide a detailed log of your `grievous realign` run.
3.  We are also employing the `--return_all` flag. This will ensure that the full SSF is returned, as opposed to the GRIEVOUS dataset standard subset. Note that any column information outside of the GRIEVOUS dataset standard subset (e.g., MAF) dependent on allele orientation may be incorrect upon realignment for flipped alleles and is on the user to correct upon completion of `grievous realign`.  
    * As this is the first dataset we are aligning though to a new GRIEVOUS database, we do not need to worry about this. All variants will be added in their dataset orientation.

## Genotype Datasets:

Upon completion of `grievous realign` for our SSFs, we can proceed to `grievous realign`-ing our genotype datasets. Similarly to our SSF, we need to ensure that our pvars align with [GRIEVOUS' columnar expectations](https://github.com/jvtalwar/GRIEVOUS/wiki/Data,-Preprocessing,-And-Formatting#formatting).

<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/Pvar_Grievous_Standard_Divergence.png" width = 690></p>

Like our SSF, we have all the necessary information in our chromosome-level pvars, but one of our columns (#CHROM) diverges from the GRIEVOUS formatting standard. Let's go ahead and create a GRIEVOUS mapping file for our pvars at `~/GRIEVOUS_Tutorial/pvarMapping.txt`. 

```
#CHROM  CHR
```

Great! Now with our pvar mapping file in hand we can go ahead and realign our genotype datasets with GRIEVOUS. However, before we do, notice the pesky header/leading lines. Classically, these can often cause issues upon file loading given their variability in length and format between files. Rather than manually strip these headers from all of our pvar files, we can pass in a set of `--comment_characters, -c` to GRIEVOUS. Given these characters GRIEVOUS will interpret all continuous leading lines starting with these characters as comments and proceed accordingly. Okay now with that critical piece of information in hand, now we can go ahead and `grievous realign` our genotype datasets! 

#### Genotype Dataset 1 (**Tatooine**)

```bash
#! /bin/bash
# ADD JOB SCHEDULER (e.g., Slurm, SGE) PARAMS HERE IF NEEDED

source activate ~/miniconda3/envs/GRIEVOUS_ENV # <-- activate the environment in which grievous is installed

database=Tutorial_Sarcoidosis # <-- specify our grievous database; note this matches the defined database used for SSF grievous realign-ment!

start_time=$SECONDS # track script run time (optional)

#Parallelization (Slurm); Modify according to workflow of choice
chroms=(1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X)
currentChrom=${chroms[$SLURM_ARRAY_TASK_ID - 1]}

currentFile=~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Tatooine/chr$currentChrom.pvar # <-- define chromosomal-level pvar to be grievous realigned 
writePath=~/GRIEVOUS_Tutorial/grievousRealigned/Tatooine # <-- define write path directory (ensure this directory has been created first) 
mappingFile=~/GRIEVOUS_Tutorial/pvarMapping.txt # <-- define a mapping file that 'translates' current divergent columns to the grievous standard (if needed)

grievous realign --file $currentFile --database $database -w $writePath --mapping $mappingFile --verbose --return_all -c "##"

elapsed=$(( SECONDS - start_time ))
eval "echo Total Run Time/Elapsed time for CHR $currentChrom\: $(date -ud "@$elapsed" +'$((%s/3600/24)) days %H hr %M min %S sec')"
```

Similar to our SSFs, observe that we didn't pass in `--file-type pvar` here (though we could have if we desired). As our file ended with a .pvar extension, GRIEVOUS was able to automatically proceed. However, if your pvar files do not have this extension, ensure then that you pass in `--file-type pvar` when running `grievous realign`.

#### Genotype Dataset 2 (**Utapau**)

Upon completion of `grievous realign` we can proceed with our final (genotype) dataset. Our sample/template script is more or less the same as it was for genotype dataset 1, but no one likes a quitter. Let's be comprehensive and peer one last time into GRIEVOUS' realignment galaxy:

```bash
#! /bin/bash
# ADD JOB SCHEDULER (e.g., Slurm, SGE) PARAMS HERE IF NEEDED

source activate ~/miniconda3/envs/GRIEVOUS_ENV # <-- activate the environment in which grievous is installed

database=Tutorial_Sarcoidosis # <-- specify our grievous database; note this matches the defined database used for both SSF and genotype dataset 1 (Tatooine) grievous realign-ment!

start_time=$SECONDS # track script run time (optional)

#Parallelization (Slurm); Modify according to workflow of choice
chroms=(1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 X)
currentChrom=${chroms[$SLURM_ARRAY_TASK_ID - 1]}

currentFile=~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau/chr$currentChrom.pvar # <-- define chromosomal-level pvar to be grievous realigned 
writePath=~/GRIEVOUS_Tutorial/grievousRealigned/Utapau # <-- define write path directory (ensure this directory has been created first) 
mappingFile=~/GRIEVOUS_Tutorial/pvarMapping.txt # <-- define a mapping file that 'translates' current divergent columns to the grievous standard (if needed)

grievous realign --file $currentFile --database $database -w $writePath --mapping $mappingFile --verbose --return_all -c "##" 

elapsed=$(( SECONDS - start_time ))
eval "echo Total Run Time/Elapsed time for CHR $currentChrom\: $(date -ud "@$elapsed" +'$((%s/3600/24)) days %H hr %M min %S sec')"
```

## Genotype realignment files with PLINK2

