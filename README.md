# The Metagenome of Black Band Disease

Final workshop of the Module 3 for MB5370. 

## Layout

The steps followed during this analyses are recorded in the .Rmd's

```
bbd-metagenome/
├── 01_assembly.Rmd                 Step 1: Genome assembly
├── 02_binning.Rmd                  Step 2: Metagenomic binning
├── 03_bin_quality.Rmd              Step 3: Bin quality assessment
├── 04_taxonomy.Rmd                 Step 4: Taxonomic classification
├── 05_gene_annotation.Rmd          Step 5: Gene annotation
├── 06_metabolic_pathways.Rmd       Step 6: Metabolic pathway analysis
├── README.md
├── index.Rmd
│
├── flye/                           Genome assembly
├── metabat/                        Metagenomic binning
├── checkm/                         Bin quality assessment
├── gtdbtk/                          Taxonomic classification
├── prokka/                         Gene annotation
└── minpath/                        Metabolic pathway analysis
```

`index.Rmd` joins all six steps into one web page. Knit it to make `index.html`.
