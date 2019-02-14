# Creating and Editing a Lipid Library (Library Generator)

## Overview

Library Forge accepts  MS/MS spectra in the .mgf format and putative identifications generated in LipiDex to learn lipid fragmentation and generate in silico spectra with minimal user input. Learned lipid fragmentation templates are seamlessly added to new spectral libraries which can be curated in Library Generator.

## Contents

- [Analyzing LC-MS/MS Analysis of Whole Lipid Extracts](https://github.com/coongroup/LipiDex/wiki/Learning-Lipid-Fragmentation-from-Whole-LC-MS-MS-Experiments#analyzing-lc-msms-analyses-of-whole-lipid-extracts)

- [Analyzing LC-MS/MS Analysis of Lipid Reference Standard Mixes](https://github.com/coongroup/LipiDex/wiki/Learning-Lipid-Fragmentation-from-Whole-LC-MS-MS-Experiments#analyzing-lc-msms-analyses-of-lipid-reference-standard-mixes)

## Instructions

- Convert MS Files

    - Files must be centroided and be in the .mgf format.  The majority of vendor-specific file formats can be converted to these file formats using Proteowizard.  If original data was collected in profile mode, adding the Zero Samples Filter in MSConvert reduces the resulting centroided file size and greatly increases searching speed.

---

![conver_file.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/converting_msms.gif)

---

### Analyzing LC-MS/MS Analyses of Whole Lipid Extracts

- Generate Putative MS/MS Identifications

    - To learn more about generating putative MS/MS identifications, please see the [Spectrum Searcher wiki article](https://github.com/coongroup/LipiDex/wiki/Searching-MS-MS-Spectra-for-Lipid-IDs).

- Select the Starting Lipid Library

    - Select the Library Forge icon.

    - Select the pre-existing library which contains the lipid class, adduct, and fatty acid information for all potential lipid species in the sample and click "Choose Library".  To learn more about creating a new library, please reference the [Library Generator wiki article](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library).

---

![choosing_lf.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/choosing_lf.gif)

---

- Load MS/MS files

    - Select the "Browse" button and select the folder which contains the MS/MS files and the putative identifications.  Note: putative identifications are not necessary if the user is performing an analysis on reference standards.

- Update Result Generation Parameters as Needed

    - Select whether to create a new spectral library with the resulting mapped fragmentation or overwrite the library selected previously.

    - Select whether tracking files will be generated.  These tracking files allow for easy troubleshooting of potential missed or incorrectly annotated fragments.

- Update Library Forge Parameters as Needed

    - The “Minimum ID Dot Product” field denotes the minimum dot product score for a putative identification to allow the associate MS/MS spectra to be processed.

    - The “Minimum Cluster Dot Product” field denotes the minimum dot product score between two spectra to be linked together for spectral clustering.

    - The “Minimum Unique IDs” field denotes the minimum number of unique lipid identifications for a lipid class/adduct combination to be considered for fragmentation mapping.

    - The “Fragment m/z Tolerance (Th)” field denotes the maximum m/z difference between two fragments for these fragments to be considered the same.

    - The “Min. Consensus Spectra %” field denotes the minimum number of times a fragment must be observed for it to be included in the consensus spectra for a give lipid identification.

    - The “Minimum Relative Intensity” field denotes the minimum relative intensity (out of 1000) for a fragment to be retained for fragmentation mapping.

    - The “Min. Annotation Spectra %” field denotes the minimum percent of all annotation spectra in which a given fragmentation pathway has been observed for a given lipid class/adduct combination to be added to the fragmentation template.

    - The “Min. MS/MS Signal-to-Noise” field denotes the minimum spectral signal-to-noise ratio for a spectra to be used for fragmentation mapping.  Here, S/N is calculated by taking the ratio of the intensitied of the most intense fragment ion to the least intense fragment ion.

- Analyze the Spectra

    - Select "Generate Library" to analyze the spectra.

---

![running_lf.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/running_lf.gif)

---

- Browsing Results

    - Select an entry in the "Fragmentation Template" dropdown menu to select a given lipid class/adduct combination

    - Select an entry in the "Lipid" dropdown menu to select a given lipid.  The grey MS/MS spectra on the top is the original experimental spectrum and the colored MS/MS spectrum on the bottom is the created in silico spectrum with peaks colored according to their mapped fragment type.  The actual fragmentation template created from the analysis is viewable in the top panel.

---

![browsing_results.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/browsing_results.gif)

---

- Adding Results to Spectral Library

    - To add the currently displayed lipid class/adduct combination to the spectral library, select "Add Class".

    - To add all of the lipid class/adduct combination to the spectral library, select "Add All Classes".

### Analyzing LC-MS/MS Analyses of Lipid Reference Standard Mixes

- Adding Individual Lipid Targets

    - As the identity of lipid constituents is already known when analyzing lipid reference standards, putative MS/MS identifications are not needed.

    - To individually add the lipid reference standards to be analyzed, select the "Create Lipid Standard Target List" button.

    - For each lipid reference standard, select the appopriate lipid class and fatty acids from the dropdown menus, and add the retention time of the standard.

    - Select "Add Target."
    
    - Once all lipids have been added, select "Done".

---

![adding_targets.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/adding_targets.gif)

---

- Creating a Lipid Target List

    - To add multiple lipids at once, create a comma-separated .csv file which contains the lipid name in the LipiDex format and the retention time in the format picture below.

---

![excel_template.png](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/excel_template.png)

---

- Uploading Lipid Target List

    - To upload the lipid target list, select "Create Lipid Standard Target List" and select "Browse"

    - Navigate to and select the lipid list .csv file.

    - Select "Done".

---

![loading_targets.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/loading_targets.gif)

---

- Load MS/MS files

    - Select the "Browse" button and select the folder which contains the MS/MS files.

- Run Library Forge

    - To run library forge, view results, and add fragmentation templates to the libraries, see the steps listed above.





