## Data: Welcome to the Outer Rim

GRIEVOUS works on an arbitrary number of datasets (i.e., however many you need to align it will handle) **n**, but for the basis of the GRIEVOUS tutorial let's assume your **n = 3**. Specifically, let's assume you are attempting to consistently index and orient variants for one set of summary statistics and two different genotype datasets relating to the autoinflammatory condition sarcoidosis. GRIEVOUS can handle operating on a single modality (i.e., only on genotype datasets, or only summary statistics) if desired, but to highlight the full usage the tutorial will walk-through the mixed modality case.

Okay with the preamble out of the way let's define our datasets and their path's on our compute platform:

 - 1. Summary Statistics: `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/MuSSFtafar`
 - 2. Genotype File 1: `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Tatooine`
 - 3. Genotype File 2: `~/GRIEVOUS_Tutorial/Datasets/Sarcoidosis/Utapau`

Notice each dataset is defined by the parent directory here, not the individual files.

## Preprocessing:

### Partition Files to the Chromosomal-Level And Conversion to PLINK2 binaries.

Okay now with our datasets and paths defined we need to ensure 2 things. First, that our files are at the chromosomal resolution. Second, that our genotype files are in the correct format (i.e., PLINK2 binary format).

 - 1) Summary Statistics: 

 - 2) Genotype File 1:

 - 3) Genotype File 2:

- Ensure chromosome level
- ensure genome assembly consistency
- ensure strand orientation

## Formatting:

- what is expected as headers for each file