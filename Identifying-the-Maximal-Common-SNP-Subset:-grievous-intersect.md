So you want to find out which (biallelic) SNPs exist across all of your datasets? Well, you've come to the right place. The `grievous intersect` command is designed specifically for this task.

Upon completion of GRIEVOUS **realignment (to the same database)** and  **merging** for all your genomic datasets of interest, `grievous intersect` can be run to extract the set of biallelic SNPs common to all datasets. The `intersect` command comes equipped with specific filters users may wish to enact before extraction and proceeding to their downstream task of choice.  Let's take a gander at the command's usage to get a better sense of how we might use `grievous intersect` to identify all the biallelic SNPs that exist across our tutorial's "Outer Rim" of genomic datasets.  


## `grievous intersect`: Usage and Arguments 

```
grievous intersect --cohorts DATASET_1_PATH DATASET_2_PATH ... DATASET_N_PATH 
--write_path  PATH_TO_WHERE_TO_WRITE_INTERSECTING_SNPs 
[--exclude_biallelic_duplicates --exclude_palindromic --out_name FILE_NAME]
```
 - The `--cohorts, -c` flag specifies the paths to all the datasets of interest for which you wish to identify all biallelic SNPs common to all datasets. Dataset paths (e.g. DATASET_1_PATH) correspond to (completed) GRIEVOUS realigned and merged paths, **not** the original dataset paths. Users can provide any number of (valid) dataset paths to `grievous intersect` in a space separated manner.
   - This flag is mandatory when running `grievous intersect` (otherwise how would our esteemed general know where to look and which GRIEVOUS realigned files you would like intersected).
 - `--write_path, -w` specifies the directory to which GRIEVOUS will write the output file of dataset-intersecting biallelic SNPs. This is also mandatory when running `grievous intersect`.
 - `exclude_biallelic_duplicates, -xd` is an optional filter that can be employed when running `grievous intersect`. When employed, `grievous intersect` will omit any SNPs that were duplicated in any given cohort from the output file of dataset-intersecting biallelic SNPs.
 - `--exclude_palindromic, -xp` is another optional filter that can be passed in to `grievous intersect`. When employed, `grievous intersect` will omit any palindromic SNPs from the output file of dataset-intersecting biallelic SNPs. 
 - `--out_name, -n` 
