# Global irrigation modelling explores a small fraction of its possible structures

<!-- badges: start -->
<!-- badges: end -->

Seth N. Linga, Olivia Richards, Ana-Maria Creţu, Samuel Flinders, Carmen Aguiló-Rivera, Joshua Larsen, Michela Massimi, and Arnald Puy

This is the GitHub repository of the paper, whose abstract is the following:

Ensembles of global irrigation models (GIMs) project irrigation water withdrawal (IWW) and inform water scarcity and food security assessments. Because ensembles pool model outputs, and models differ in many assumptions, their spread cannot be traced to individual modelling choices. Here we treat assumptions, rather than models, as the unit of analysis. We decompose nine GIMs into 101 assumptions, map them as a decision tree of modelling choices and apply four rules that exclude combinations of choices that cannot coexist in one model structure, delimiting the space of admissible model recipes. We find that GIMs share a common core: about 55\% of asumptions recur in at least two models, two assumptions are universal and six more are each adopted by eight of the nine models, and all nine draw irrigated area from a single data lineage (GMIA and its derivative MIRCA2000). Internally consistent model recipes outnumber published model structures by over 20 orders of magnitude, and each published model leaves 33–67\% of its admissible alternatives untested. Current ensembles therefore sample a narrow, internally dependent region of model space. Their agreement may partly reflect shared choices and their spread may understate uncertainty in global IWW. By mapping the model space, we identify the choices that future ensembles and uncertainty analyses should vary, and reveal the extent of the space current estimates leave unexplored.

## Information
Here you can find the code and datasets needed to replicate our work. Contact Seth N. Linga (sxl1405@student.bham.ac.uk / snplinga@gmail.com) for further information.

### Code
* `space.Rmd` : R Markdown file containing the full analysis (run in RStudio)
* `space.pdf` : compiled output of `space.Rmd`
* `space.Rproj` : RStudio project file; open this first so relative paths resolve correctly

### Data (`data/`)
* `matrix.xlsx` : pairwise compatibility matrix between modelling assumptions
* `assumption_cooccurrence.xlsx` : co-occurrence of assumptions across the reviewed global irrigation modelling studies
* `dataset_variants_by_recipe.csv` : input dataset variants associated with each model structure ("recipe")
* `defensible_space.xlsx` : assumption combinations retained as defensible after applying the compatibility constraints
* `unexplored_defensible.xlsx` : defensible combinations not yet used in the published modelling literature

### Figures (`figures/`)
* Figures produced by `space.Rmd`

### Reproducibility
1. Clone or download this repository.
2. Open `space.Rproj` in RStudio.
3. Knit `space.Rmd` to reproduce the analysis and figures.
