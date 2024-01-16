After all datasets of interest have been `grievous realign`-ed ...

- Add and describe the flags...
- Briefly describe the reasoning and what it does (i.e., merge reports to a composite level summary, and for case of SSF merge into one composite SSF).
- Highlight a single file usage and then transition to a parallelizable script form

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

