IDSL.UFA requires a library of calculated isotopic profiles (**IPDB**) to efficiently annotate chromatographic peaks with molecular formulas. **IPDB** libraries can be saved and re-used in similar workflows which is also necessary for consistency in population-size studies. Generally, **IPDB** objects are R lists consisting of eight primary objects including:

**logIPDB**: Parameters used to create the **IPDB** object

**AggregatedList**: A list of rounded mass and IDs

**MassMAIso**: A vector of mass of the most abundant isotopologues

**MolecularFormulaDB**: A list of two variables which include: 1) a vector elements used in the molecular ions and 2) a matrix of stacked vectorized molecular ions

**IsotopicProfile**: A list of theoretical isotopic profiles

**R<sup>13</sup>C**: A vector of theoretical R<sup>13</sup>C values

**IndexMAIso**: A vector of indices of the most abundant isotopologues in the isotopic profiles

**IPsize**: A vector of number of isotopologues in the isotopic profiles

There are two approaches embdded in the IDSL.UFA workflow to generate **IPDB**s:

## IPDBs from Enumerated Chemical Spaces
In many instances, a chemical space for an analysis can be predicted with sample preparation and instrumental methods. When boundaries of a chemical space is known, the chemical space can be generated using the `enumerated_chemical_space` tab in the [UFA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.UFA/main/UFA_parameters.xlsx) to detect unknown molecular formulas. The vast enumerated chemical space can be optimized with four intelligent molecular formula prioritization rules and additional user-defined conditional rules. An IPDB can cover up to 10<sup>8</sup> molecular formulas from a chemical space. Prior to performing a complete chemical space enumeration, IDSL.UFA attempts to measure required time for iteration loops to prevent memory overflow.


## IPDBs from Formula Sources

<!-- badges: start -->
[![DOI](https://zenodo.org/badge/140601694.svg)](https://zenodo.org/record/7065107#.YxvObaHMK70)
<!-- badges: end -->

IPDBs can be generated using the `formula_source` tab in the [UFA parameter spreadsheet](https://raw.githubusercontent.com/idslme/IDSL.UFA/main/UFA_parameters.xlsx) when a number of suspect molecular formulas are avialable. Additioanlly, we generated IPDBs consistent with IDSL.UFA >= 1.5 for [**blood exposome**](https://bloodexposome.org/#/dashboard), [**EPA CompTox chemicals dashboard**](https://comptox.epa.gov/dashboard/), [**FDA substance registry**](https://www.fda.gov/industry/fda-data-standards-advisory-board/structured-product-labeling-resources), [**IDSL.Exposome**](https://chemcor.idsl.site/exposomechemicals/), [**LIPID MAPS**](https://www.lipidmaps.org/), [**RefMet**](https://metabolomicsworkbench.org/databases/refmet/index.php) and [**PubChem**](https://pubchem.ncbi.nlm.nih.gov/) databases in positive and negative modes. These **IPDB** libraries can be accessed using this [**link**](https://zenodo.org/record/7065107/files/IPDB_v1.5.zip?download=1) and this link for [**PubChem IPDB**](https://zenodo.org/record/7065107/files/PubChem07092021.zip?download=1). These **IPDB** libraries were generated presuming occurance of c("**[M+H]<sup>+</sup>**", "**[M+Na]<sup>+</sup>**", "**[M-H<sub>2</sub>O+H]<sup>+</sup>**") and c("**[M-H]<sup>-</sup>**", "**[M-H<sub>2</sub>O-H]<sup>-</sup>**") ionization pathways in positive and negative modes, respectively. Therefore, numbers of molecular formula ions in IPDBs are roughly a factor of the number of ionization pathways multiplied by the number of intact molecular formulas. Non-carbon-containing compounds are excluded from IPDBs since IDSL.IPA cannot detect non-carbon-containing compounds in the first place.

##
**Tip:** In case, molecular formula ions used in an **IPDB** are needed the following command can be used:

	 Elements <- IPDB[["MolecularFormulaDB"]][["Elements"]]
	 MolVecMat <- IPDB[["MolecularFormulaDB"]][["MolecularFormulaMatrix"]]
	 Molecular_Formulas_IPDB <- IDSL.UFA::hill_molecular_formula_printer(Elements, MolVecMat, number_processing_threads = 1)

