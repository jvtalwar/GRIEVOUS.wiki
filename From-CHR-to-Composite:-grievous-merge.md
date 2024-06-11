With `grievous realign`ment complete, we can proceed to `grievous merge`. The `grievous merge` command efficiently consolidates chromosome-level reports into cohesive dataset-level summaries, specifically highlighting all identified biallelic and inverted/flipped SNPs resulting from the GRIEVOUS realignment process. `grievous merge` will also return a composite (i.e., full-dataset) set of GRIEVOUS identified multiallelic SNPs for the user to investigate, if desired. Finally, `grievous merge` consolidates all `grievous realign`ed chromosome-level SSFs into a single dataset-level file. Succinctly, `grievous merge` **merges** chromosome-level reports to composite reports (_ALL_BiallelicSNPs.tsv, ALL_FlippedSNPs.tsv, ALL_MultiallelicSNPs.tsv_), and **merges** GRIEVOUS realigned and formatted chromosome-level SSFs into a composite comprehensive SSF (MergedSSF.ssf). 

## `grievous merge`: Usage and Arguments 

```
grievous merge --aligned_files PATH_TO_COMPLETED_GRIEVOUS_REALIGN_DIRECTORY [--update_id]
```
 - The `--aligned_files, -a` flag in conjunction with a path to a (completed) GRIEVOUS realignment directory directs GRIEVOUS to the relevant directory to merge files. This flag must be passed in when running `grievous merge`. 
 - `--update_id, -u` is an optional flag pertaining to the replacement of the original IDs with GRIEVOUS' realignment IDs during merged SSF generation. Without this flag, the merged SSF will retain its original dataset IDs under the ID column, and will be indexed with the GRIEVOUS realigned IDs. This flag functions with SSF GRIEVOUS realigned directories. It has no effect on **pvar** GRIEVOUS realigned directories.

## Navigating the Nebula: `grievous merge` in Action 

Having now delved into the functionality and usage of `grievous merge`, we can now deploy it on our datasets of interest! 

```bash
#! /bin/bash
# ADD JOB SCHEDULER (e.g., Slurm, SGE) PARAMS HERE IF NEEDED

source activate ~/miniconda3/envs/GRIEVOUS_ENV # <-- activate the environment in which grievous is installed

start_time=$SECONDS # track script run time (optional)

basePath=~/GRIEVOUS_Tutorial/grievousRealigned  
grievousRealignedDirectories=($basePath/MuSSFtafar $basePath/Tatooine $basePath/Utapau) # <--- The paths to outputs of grievous realign for each dataset (in any order)

#Parallelization (Slurm); Modify according to workflow of choice
grievousRealignedDir=${grievousRealignedDirectories[$SLURM_ARRAY_TASK_ID - 1]}

#GRIEVOUS Merge:
grievous merge -a $grievousRealignedDir

elapsed=$(( SECONDS - start_time ))
eval "echo Total Run Time/Elapsed time for Merge $grievousRealignedDir\: $(date -ud "@$elapsed" +'$((%s/3600/24)) days %H hr %M min %S sec')"

``` 

 - Note that in the above sample script we chose not to employ the `--update_id` flag for our `grievous realign`ed SSF directory. If desired, feel free to add this flag for your `grievous merge` SSF run (recall this flag does not have any effect on pvar GRIEVOUS realigned directories).

Upon completion of `grievous merge`, all merged chromosome-level reports can  be found in your provided `$grievousRealignedDir/Reports` directory, and for summary statistics the GRIEVOUS realigned and formatted MergedSSF.ssf can be found in your provided `$grievousRealignedDir/GRIEVOUS_Formatted` directory.  



We have successfully navigated the `grievous merge` nebula and are now poised to make the hyperjump to the final step in our GRIEVOUS galactic quest: [`grievous intersect`](https://github.com/jvtalwar/GRIEVOUS/wiki/Identifying-the-Maximal-Common-SNP-Subset:-grievous-intersect).



