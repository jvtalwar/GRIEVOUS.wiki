"*The world is full of obvious things which nobody by any chance ever observes...*" except you of course. If you made it here, you likely noticed there are a few other GRIEVOUS commands available that we did not touch on during the walkthrough.  If you find GRIEVOUS' help for these commands (e.g., `grievous records --help`) and their descriptions  on the [Usage and Tutorial](https://github.com/jvtalwar/GRIEVOUS/wiki/Usage-and-Tutorial) page insufficient to your comprehension, here I will aim to elucidate more on their usage and purpose.

<p align="center"><img src="https://github.com/jvtalwar/GRIEVOUS/blob/master/imgs/GRIEVOUS_Logos/Darth_Yoda.png" width = 350></p>

## Project Management:

### `grievous records`:

Lost track of which datasets have been `grievous realign`ed with a particular GRIEVOUS database? The `grievous records` command directly addresses this potential problem, providing you with comprehensive records of the paths of all datasets that have been `grievous realign`ed with a particular GRIEVOUS database. 

```
grievous records --database DATABASE_ALIAS [--chr N N+1 --out FILE_OUTPUT_PATH]
```
 - `--database, -d` takes in a user-specified string corresponding to an already created GRIEVOUS database. For example, in our tutorial we defined our database during `grievous realign` as `Tutorial_Sarcoidosis`, which if desired (i.e., this is the database for which you would like to access GRIEVOUS' records) can be passed in here with `--database Tutorial_Sarcoidosis`. 
   - Similar to `grievous realign`, if only one GRIEVOUS database exists and you fail to provide a --database DATABASE_ALIAS, GRIEVOUS will report records from your only existing GRIEVOUS database. In all other instances, the user is required to provide a --database DATABASE_ALIAS.
 - `--chr, -c` is an optional parameter to subset the record report to only specific desired chromosomes. It is passed in with any desired chromosomes in a space-delimited manner. Chromosomes should be passed in to `--chr, -c` in the GRIEVOUS standard for choromosomes: {1-22, X, Y, MT}. 
 - `--out, -o` is an optional flag that will write the specified records (as defined by you with the `--database` and `--chr` flags) to an output file at FILE_OUTPUT_PATH (replace this with a defined valid path...), as opposed to the console/terminal.

In the context of our tutorial, the following might serve as an example:

```
#Obtain our tutorial database records for certain prime numbered chromosomes and write them to a file:
grievous records -d Tutorial_Sarcoidosis --chr 3 5 7 11 13 17 19 --out ~/GRIEVOUS_Tutorial/Tutorial_Prime_Chromosome_Records.txt
```

### `grievous list_dbs`:

Shoot, what did I name my GRIEVOUS databases? If you find yourself confronting this confounding question, call on `grievous list_dbs` to ameliorate your confusion. For example, upon completion of the tutorial, you should observe the following if you enter `grievous list_dbs` into your terminal:

```
grievous list_dbs

Current grievous database aliases:
-------------------------------------
Tutorial_Sarcoidosis
```


### `grievous delete_database`:


## And Then There Was One: 

### `grievous general`:
Freed from the shackles of data quality