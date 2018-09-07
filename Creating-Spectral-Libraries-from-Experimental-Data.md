# Creating Spectral Libraries from Experimental Data (Library Forge)

## Overview

Library Forge accepts MS/MS files in the .mgf format and lipid identifications generated in LipiDex to learn lipid fragmentation and generate _in silico_ spectra with minimal user input.  Learned lipid fragmentation templates are seamlessly added to new spectral libraries which can be curated in Library Generator.

## Instructions

- Convert MS Files

    - Files must be centroided and be in the .mgf format.  The majority of vendor-specific file formats can be converted to these file formats using Proteowizard.  If original data was collected in profile mode, adding the Zero Samples Filter in MSConvert reduces the resulting centroided file size and greatly increases searching speed.

---

![conver_file.gif](https://uwmadison.box.com/shared/static/8jclp2to5cj56424kpm790ycanh4st5s.gif)

---

- Generate Putative MS/MS Identifications

    - To learn more about generating putative MS/MS identifications, please see the [Spectrum Searcher wiki article](https://github.com/coongroup/LipiDex/wiki/Searching-MS-MS-Spectra-for-Lipid-IDs).

- Select the Starting Lipid Library

    - Select the Library Forge icon.

    - Select the pre-existing library which contains the lipid class, adduct, and fatty acid information for all potential lipid species in the sample and click "Choose Library".  To learn more about creating a new library, please reference the [Library Generator wiki article](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library).

---

![choosing_lf.gif](https://uwmadison.box.com/shared/static/bt8nl5w3kpm0cawvgtxmk4nxf63rqph9.gif)

---

- Learning Lipid Fragmentation from Individual Sets of MS/MS Spectra

    - To annotate lipid fragmentation from individual sets of spectra, the user must have two spectra of different lipids from the same lipid class/adduct combination (e.g. PC 16:0_18:1 [M+Ac-H]- and PC 18:1_24:1 [M+Ac-H]-).

    - Select the "Spectrum Annotator Tab"
    
    - Select the desired lipid class/adduct combination from the "Lipid Class" dropdown menu.

    - Input the precursor m/z value and fatty acids for lipid 1 and lipid 2.

---

![sa_lipidclassinfo.gif](https://uwmadison.box.com/shared/static/q5qhbydkyj83qa87dilmp7xrry5yfjre.gif)

---


    - Paste the MS/MS spectra for each lipid into the Library Forge window.  MS/MS spectra can either be pasted in as a tab-separated table of m/z values and intensities or pasted directly from Xcalibur Qual Browser.


---

![copying_spectra.gif](https://uwmadison.box.com/shared/static/gvf7q66yhsfx117o9zdkefktzbwraihf.gif)

---


    - Once the MS/MS spectra have been pasted into the correct tables, select "Analyze" to learn the lipid fragmentation patterns from the spectra.


---

![sa_pasting_spectra.gif](https://uwmadison.box.com/shared/static/du2sl3fsud6bdasgo7rmrdw2b3k6vltn.gif)

---


    - For each lipid spectrum, the experimental fragments are rendered in gray and the matched in-silico fragments are rendered in the color corresponding to their fragment type.

    - To save the learned fragmentation template to the spectral library selected earlier, click "Save to Library".


---

![sa_saving_results.gif](https://uwmadison.box.com/shared/static/q5qhbydkyj83qa87dilmp7xrry5yfjre.gif)

---