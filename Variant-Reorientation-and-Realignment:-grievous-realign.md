Before we jump into reorientation and realignment with `grievous realign`, let's revisit our genomic datasets of interest: 

 1) Summary Statistics (**MuSSFtafar**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/MuSSFtafar`
 2) Genotype Dataset 1 (**Tatooine**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Tatooine`
 3) Genotype Dataset 2 (**Utapau**): `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau`

Given that we have 3 genomic datasets of interest to orient and align, we must run `grievous realign` three times **with the same GRIEVOUS database**, one for each dataset. Before we actually run `grievous realign` though let's take a look at the command's general usage and break down the flags one by one:

```
grievous realign --file GenomicFile [--database DATABASE_ALIAS --file_type {pvar, ssf} --write_path DIRECTORY_TO_WRITE_FILES
--mapping MAPPING_FILE --comment_characters "##" ! --verbose --return_all
--shutoff_db_update]
```

 - At minimum a `--file` flag must be passed into `grievous realign`, corresponding to a chromosomal-level file for your dataset of interest. 
 - `--database` is the first optional flag, but is essential to the correctness of your `grievous realign` run for your dataset. `--database` takes in a user-specified string, and first assesses whether any GRIEVOUS databases exist with the same name (or alias). If so, then that that database will be utilized. If not, GRIEVOUS will create a new empty database (recall databases are initialized in an empty manner) and subsequently proceed with realignment. For our purposes, we want to ensure all our datasets are oriented and aligned with one another (i.e., you can conceptualize this as one "project") and thus all datasets should utilize the same `--database`.
   - In the event only one GRIEVOUS database exists and you fail to provide a `--database DATABASE_ALIAS`, GRIEVOUS will default to utilizing your single database. In all other instances, the user is required to provide a `--database DATABASE_ALIAS`.
     - If you ever forget what you defined your GRIEVOUS databases as grievous `grievous list_dbs` will be inordinately helpful.
     - To identify which datasets have been aligned to which GRIEVOUS database, `grievous records [--database DATABASE_ALIAS --chr CHR_SUBSET --out OUT_PATH]` is your remember-all (specific flag descriptions can be found with `grievous records --help`).
   - **NOTE:** GRIEVOUS allows you to create multiple databases within realign. This provides you with an organizational and parallelization advantage (if desired) of having a separate database for each project (or genome assembly) for which you are trying to homogenize datasets.
 - `--file_type` corresponds to the type of genomic file for which you are attempting to align. If passed in valid inputs are either **pvar** or **ssf**. In the absence of this flag, grievous will attempt to automagically resolve your file type for you.
 - `--write_path` corresponds to the directory to which to write the results of `grievous realign`. In its absence, GRIEVOUS will make a new folder in your `--file` input directory named **GrievousAlignedFiles**. It is critical that all chromosomal level files be written to the same `--write_path`, as `grievous merge` will look to merge chromosome level reports and GRIEVOUS_Formatted_Files to dataset-level files from a singular path. 
   - If your chromosomal-level files are all in their own unique directory and `--write_path` is not given, observe that this will create a new **GrievousAlignedFiles** directory for each file. In this case the user will be required to aggregate all `grievous realign` results to one location before calling `grievous merge`.




A comprehensive description of each flag can be found with `grievous realign --help`.


 - Add a note that other columns such as INFO or MAF will not be corrected with GRIEVOUS, and should be handled by the user afterwards.

Genotype realignment files with PLINK2