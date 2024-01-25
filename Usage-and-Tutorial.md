With installation out of the way, we can proceed to usage! Here we provide an overview of how `grievous` works (at a high-level) and a comprehensive tutorial on how one might use it. This extensive walkthrough can be broken down into the following sections: 

 - [The Problem: Standardizing Variant Indices and Orientation](https://github.com/jvtalwar/GRIEVOUS/wiki/The-Problem:-Standardizing-Variant-Indices-and-Orientation) 
 - [GRIEVOUS: The Method Behind The Madness](https://github.com/jvtalwar/GRIEVOUS/wiki/GRIEVOUS:-The-Method-Behind-The-Madness)
 - [Tutorial Overview: SNP Lords Are Our Speciality](https://github.com/jvtalwar/GRIEVOUS/wiki/Tutorial-Overview:-SNP-Lords-Are-Our-Speciality)
 - [Data, Preprocessing, And Formatting](https://github.com/jvtalwar/GRIEVOUS/wiki/Data,-Preprocessing,-And-Formatting)
 - [Variant Reorientation and Realignment: **grievous realign**](https://github.com/jvtalwar/GRIEVOUS/wiki/Variant-Reorientation-and-Realignment:-grievous-realign) 
 - [From CHR to Composite: **grievous merge**](https://github.com/jvtalwar/GRIEVOUS/wiki/From-CHR-to-Composite:-grievous-merge)
 - [Identifying the Maximal Common SNP Subset: **grievous intersect**](https://github.com/jvtalwar/GRIEVOUS/wiki/Identifying-the-Maximal-Common-SNP-Subset:-grievous-intersect)
 - [There Are Others: Exploring The Remaining GRIEVOUS Commands](https://github.com/jvtalwar/GRIEVOUS/wiki/There-Are-Others:-Exploring-The-Remaining-GRIEVOUS-Commands)

Eager to get started and/or don't have time to peruse the documentation? A summary of all `grievous` commands can be found in your terminal with `grievous -h`. Specifically this will display all available command line options and their functions in the GRIEVOUS framework:

```
usage: grievous [-h]
                {realign,merge,intersect,records,list_dbs,delete_database,general}
                ...

      _____ _____  _____ ________      ______  _    _  _____ 
     / ____|  __ \|_   _|  ____\ \    / / __ \| |  | |/ ____|
    | |  __| |__) | | | | |__   \ \  / / |  | | |  | | (___  
    | | |_ |  _  /  | | |  __|   \ \/ /| |  | | |  | |\___ \ 
    | |__| | | \ \ _| |_| |____   \  / | |__| | |__| |____) |
     \_____|_|  \_\_____|______|   \/   \____/ \____/|_____/

    Generalized Realignment of Innocuous and Essential Variants Otherwise Utilized as Skewed

    GRIEVOUS is a command-line tool for ensuring cross-cohort variant consistency. Specifically,
    for any given cohort, GRIEVOUS will identify, orient, and realign all valid biallelic variants
    from a chromosomal-level plink2 variant information file (i.e., .pvar) or summary statistic file to
    a user-specific variant database. Upon database alignment completion for all datasets of interest,
    GRIEVOUS returns a comprehensive, consistently oriented and indexed feature set (across all
    datasets), which can be used for the user's task of choice (e.g., ML training, validation, and
    testing; PRS construction and validation, etc.).

    Succinctly, GRIEVOUS organizes the variant galaxy to the standards of the trade federation.


positional arguments:
  {realign,merge,intersect,records,list_dbs,delete_database,general}
                        Must be either: 'realign', 'merge', 'intersect',
                        'list_dbs', 'records', delete_database (or of course
                        'general')
    realign             Generate realignment files for genomic (i.e., .pvar)
                        or summary statistic (.ssf) files.
    merge               Merge CHR level reports to composite reports. For ssf
                        files, will also merge all CHR level grievous
                        formatted ssfs to a composite ssf. Called after
                        realign.
    intersect           Given n grievous realigned cohorts, generates an
                        intersected feature set (i.e., all biallelic SNPs that
                        are common to all n cohorts). Called after merge for
                        each cohort.
    records             Identify all cohorts aligned and updated to a given
                        grievous database/dictionary. Returns whole database
                        records or a chromosomal subset of the database
                        records when --chr parameter is employed.
    list_dbs            List all user-specified databases/dictionaries in your
                        grievous library.
    delete_database     Permanently delete an existing grievous database,
                        including all variant orientations and records.
    general             Summon the general... if you dare.
```