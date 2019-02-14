# Creating and Editing a Lipid Library (Library Generator)

## Overview

Library Generator creates new in-silico MS/MS libraries based on user-supplied inputs for custom lipid classes, adducts, fatty acids, and fragmentation.  These inputs are then synthesized to create .msp files which contain in-silico spectra for all theoretical fatty acid combinations of the desired lipid class and are required for later spectral searching.

## Contents

- [Creating a Library](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#creating-a-library)

- [Creating a New Lipid Class](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#creating-a-new-lipid-class)

- [Creating a New Adduct](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#creating-a-new-adduct)

- [Creating a New Fatty Acid](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#creating-a-new-fatty-acid)

- [Creating a New Fragmentation Template](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#creating-a-new-fragmentation-template)

- [Editing a Fragmentation Rule](https://github.com/coongroup/LipiDex/Creating-and-Editing-a-Lipid-Library#editing-a-fragmentation-rule)

- [Deleting a Fragmentation Rule](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#deleting-a-fragmentation-rule)

- [Generating an in-silico Library .msp File](https://github.com/coongroup/LipiDex/wiki/Creating-and-Editing-a-Lipid-Library#generating-an-in-silico-library-msp-file)

## Instructions

### Creating a Library

- Open Library Generator using either the main menu, or the toolbar.

- In the Library Selector window, enter a unique library name in the “New Library Name” field and select “Create New 
Library”

- Select newly created library and select “Choose Library”

- Library will already be populated with a default list of adducts and fatty acids.

---

![open_library](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/Create_library.gif)

---

### Creating a New Lipid Class

- Under the “Lipid Classes” tab, select “New Row”

- Fill in all applicable fields for the new lipid class

    - The “Head Group” field requires a valid elemental formula as an input.  LipiDex supports the additional use of heavy isotopes shown in Table 1.  For example, a 13C-labelled methyl group would be denoted as (13C)1H3

    - The “Adducts” field requires adduct names which are already present in the “Adducts” tab separated by a semi-colon

    - The “Backbone” field must be either “Glycerol”, “Sterol”, or “Sphingoid”

    - The “Optimal Polarity” field must be either “+”, “-“, or “+/-“ and refers to the polarity in which the individual fatty acids chains can be identified.

    - The “sn1”, “sn2”, “sn3”, and “sn4” fields require a class of fatty acid which has already been defined in the “Fatty Acids” tab.

- Select “Save” to save all new additions to the Lipid Classes table

---

![new lipid class](https://uwmadison.box.com/shared/static/b5gt74hfir7a71yd33x1y3xs0xrcnzh3.gif)

---

### Creating a New Adduct

- Under the “Adducts” tab, select “Add Adduct”

- Fill in all applicable fields for the new adduct

    - The name of the adduct should follow the format [M+X]+

    - The “Formula” field requires a valid elemental formula

    - The “Loss” must either be true or false, depending on whether the adduct is a loss or an addition of elements to the compound.

- Select “Save” to save all new additions to the “Adduct” table

---

![new adduct](https://uwmadison.box.com/shared/static/yzjm5209a074iszsorkdhw3jdulyoj7o.gif)

---

### Creating a New Fatty Acid

- Under the “Fatty Acids” table, select “Add”

- Fill in all applicable fields

    - The name field should follow the format <x><# of Carbons><:><# of double bonds>

    - The “Type” field requires a name which identified the class of fatty acid (i.e. Plasmenyl).

    - The “Formula” field requires a valid elemental formula

    - Select “Enabled” if the fatty acid will be included in the generated spectral library

- Select "Save" to save the changes made to the fatty acid table

---

![new_fatty_acid](https://uwmadison.box.com/shared/static/k8wrahp1ce59x12yyus96c3akj4pxcpi.gif)

---

### Creating a new Fragmentation Template

- Under the “Fragmentation Rules” tab, select the lipid class and adduct combination of interest.  If it does not appear, verify the adduct appears in the “Adducts” field in the “Lipid Classes” table

- Fill in all applicable fields

    - The “Mass or Formula” field requires a valid mass or elemental formula

    - The “Transition Type” dropdown box lists all allowed fragment types for all of the fatty acid classes specified in the “Fatty Acids” tab.

    - The “Rel. Intensity” field requires a relative intensity value between 1 and 999.

    - The “Charge” field requires an integer which equals the charge of the fragment

- Select “Add New Rule” to add the new rule to the selected lipid class and adduct combination.

- Select “Save” to save all new additions to the “Fragmentation Rules” table

---

![new_frag.gif](https://uwmadison.box.com/shared/static/1ur0wli1ceskyzctoivfkvr9etfgnmtq.gif)

---

### Editing a Fragmentation Rule

- Select the fragmentation rule in the browser window and select “Edit Selected

- Update all applicable fields

- Select “Update Selected”

- Select “Save” to save all changes to the “Fragmentation Rules” table

---

![edit_frag.gif](https://uwmadison.box.com/shared/static/28uur7ri0y7e5jgrt73vet3cx18az7vs.gif)

---

### Deleting a Fragmentation Rule

- Select the fragmentation rule in the browser window and select “Delete Selected

- Select “Save” to save all changes to the “Fragmentation Rules” table

---

![delete_frag.gif](https://uwmadison.box.com/shared/static/lmde2fd3bbsh8qtixtzudr2sjvdu4zxc.gif)

---

### Generating an in-silico Library .msp File

- Select the “Library Generation” tab

- Select either “Combined .msp” or “Separate .msp files” to one .msp files for all lipid classes or to create a separate .msp file for each lipid class adduct combination

- Select “Browse” to choose the directory where the .msp files will be written.  If left blank, the .msp files will be written to the LipiDex default directory and will be available for use in the “Spectrum Searcher” window.

- Select all lipid class and adduct combinations to be exported

- Select “Generate Libraries”

- Note: Because of the combinatorial nature of lipids, libraries which contain many fatty acids take significantly longer to generate.

---

![generate_lib.gif](https://uwmadison.box.com/shared/static/8ihivb0c7wf7rt7vnxmbijdws7jy6mg9.gif)

---