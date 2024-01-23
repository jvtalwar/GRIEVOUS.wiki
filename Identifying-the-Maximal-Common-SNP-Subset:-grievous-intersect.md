So you want to find out which (biallelic) SNPs exist across all of your datasets? Well, you've come to the right place. The `grievous intersect` command is designed specifically for this task.

Upon completion of GRIEVOUS **realignment (to the same database)** and  **merging** for all your genomic datasets of interest, `grievous intersect` can be run to extract the set of biallelic SNPs common to all datasets. The `intersect` command comes equipped with specific filters users may wish to enact before extraction and proceeding to their downstream task of choice.  Let's take a gander at the command's usage to get a better sense of how we might use `grievous intersect` to identify all the biallelic SNPs that exist across our tutorial's "Outer Rim" of genomic datasets.  


## `grievous intersect`: Usage and Arguments 

```
grievous intersect --cohorts DATASET_1_PATH DATASET_2_PATH ... DATASET_N_PATH 
--write_path  PATH_TO_WHERE_TO_WRITE_INTERSECTING_SNPs 
[--exclude_biallelic_duplicates --exclude_palindromic --out_name FILE_NAME]
```
