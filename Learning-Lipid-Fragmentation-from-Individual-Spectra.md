# Learning Lipid Fragmentation from Individual Spectra (Library Forge)

## Overview

Library Forge accepts individual pairs of MS/MS spectra from a specific lipid class/adduct combination to learn lipid fragmentation and generate _in silico_ spectra with minimal user input.  Learned lipid fragmentation templates are seamlessly added to new spectral libraries which can be curated in Library Generator.

## Instructions

- Select the Starting Lipid Library

    - Select the Library Forge icon.

    - Select the pre-existing library which contains the lipid class, adduct, and fatty acid information for all potential lipid species in the sample and click "Choose Library".  To learn more about creating a new library, please reference the [Library Generator wiki article](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library).

---

![choosing_lf.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/choosing_lf.gif)

---

- Input Lipid Metadata

    - To annotate lipid fragmentation from individual sets of spectra, the user must have two spectra of different lipids from the same lipid class/adduct combination (e.g. PC 16:0_18:1 [M+Ac-H]- and PC 18:1_24:1 [M+Ac-H]-).

    - Select the "Spectrum Annotator Tab"
    
    - Select the desired lipid class/adduct combination from the "Lipid Class" dropdown menu.

    - Input the precursor m/z value and fatty acids for lipid 1 and lipid 2.

---

![sa_lipidclassinfo.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/sa_lipidclassinfo.gif)

---

- Paste in MS/MS Spectra

     - Paste the MS/MS spectra for each lipid into the Library Forge window.  MS/MS spectra can either be pasted in as a tab-separated table of m/z values and intensities or pasted directly from Xcalibur Qual Browser.


---

![copying_spectra.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/copying_spectra.gif)

---

- Analyze Spectra

    - Once the MS/MS spectra have been pasted into the correct tables, select "Analyze" to learn the lipid fragmentation patterns from the spectra.


---

![sa_pasting_spectra.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/sa_pasting_spectra.gif)

---

- Review Annotation Results

    - For each lipid spectrum, the experimental fragments are rendered in gray and the matched in-silico fragments are rendered in the color corresponding to their fragment type.

    - To save the learned fragmentation template to the spectral library selected earlier, click "Save to Library".


---

![sa_saving_results.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/sa_saving_results.gif)

---