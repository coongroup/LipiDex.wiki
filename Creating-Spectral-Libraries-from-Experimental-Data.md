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

- Select the starting lipid library

    - Select the Library Forge icon.

    - Select the pre-existing library which contains the lipid class, adduct, and fatty acid information for all potential lipid species in the sample and click "Choose Library".  To learn more about creating a new library, please reference the [Library Generator wiki article](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library).

---

![choosing_lf.gif](https://uwmadison.box.com/shared/static/bt8nl5w3kpm0cawvgtxmk4nxf63rqph9.gif)

---
