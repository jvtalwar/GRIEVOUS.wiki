With `grievous realign`-ment complete, we can proceed to `grievous merge`. GRIEVOUS' `merge` command efficiently consolidates chromosome-level reports into cohesive dataset-level summaries, specifically highlighting all identified biallelic and inverted/flipped SNPs resulting from the GRIEVOUS realignment process. `grievous merge` also consolidates all `grievous realign`-ed chromosome-level SSFs into a single dataset-level file. Succinctly, `grievous merge` **merges** chromosome-level reports to composite reports (ALL_BiallelicSNPs.tsv, ALL_FlippedSNPs.tsv), and **merges** GRIEVOUS realigned and formatted chromosome-level SSFs into a composite comprehensive SSF (MergedSSF.ssf).

## `grievous merge`: Usage and Arguments 

```
grievous merge --aligned_files PATH_TO_COMPLETED_GRIEVOUS_REALIGN_DIRECTORY [--update_id]
```
 - The `--aligned_files, -a` flag in conjunction with a path to a (completed) GRIEVOUS realignment directory directs GRIEVOUS to the relevant directory to merge files. This flag must be passed in when running `grievous merge`. 
 - `--update_id, -u` is an optional flag pertaining to the replacement of the original IDs with GRIEVOUS' realignment IDs during merged SSF generation. Without this flag, the merged SSF will retain its original dataset IDs under the ID column, and will be indexed with the GRIEVOUS realigned IDs. This flag functions with SSF GRIEVOUS realigned directories. It has no effect on pvar GRIEVOUS realigned directories.

## Navigating the Nebula: `grievous merge` in Action: 






Merge script
After all datasets of interest have been `grievous realign`-ed ...

- Add and describe the flags...
- Briefly describe the reasoning and what it does (i.e., merge reports to a composite level summary, and for case of SSF merge into one composite SSF).
- Highlight a single file usage and then transition to a parallelizable script form

Allows us to get a composite/comprehensive view...

```bash
#! /bin/bash
# ADD JOB SCHEDULER (e.g., Slurm, SGE) PARAMS HERE IF NEEDED

source activate /cellar/users/jtalwar/miniconda3/envs/Base # <-- activate the environment in which grievous is installed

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

