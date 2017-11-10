# Peak Finding Using Compound Discoverer

## Overview

To generate feature tables from Compound Discoverer which are compatible with LipiDex, users must generate both a retention time aligned and unaligned feature table.  This allows LipiDex to access the actual feature retention times for accurate association of MS/MS identifications.

## Instructions

### Creating a New Study

- Open Compound Discoverer and select "New Study and Analysis" from the main menu and click "Next"

---

![open_library](https://uwmadison.box.com/shared/static/x1j88ff70xktly1qp8a2homq9nawlecj.gif)

---

- Fill in the appropriate study fields and select the directory where the new study will be created.  Once completed, click "Next"

---

![open_library](https://uwmadison.box.com/shared/static/x1j88ff70xktly1qp8a2homq9nawlecj.gif)

---

- Select "Add Files" and select all .raw files for the study.

     - Note: Because of the file identifiers used by Compound Discoverer, any subsequent changes to this file list will require a new study to be created.  If any changes are made to the file list, LipiDex will not be able to associate File ID numbers with the correct .raw file.

- Select "Next" and identify any blank matrix files as blanks.

- Select "Next" and "Finish".

    - Note: Because of the file identifiers used by Compound Discoverer, do not apply any sample groups to the study.

---

![open_library](https://uwmadison.box.com/shared/static/x1j88ff70xktly1qp8a2homq9nawlecj.gif)

---

### Creating the Aligned Workflow

- In the "Workflow" tab, add and connect the correct workflow nodes to re-create the workflow seen below.  Click [here](https://github.com/coongroup/LipiDex/blob/master/Example%20Data/Compound_Discoverer_Example_Parameters.pdf) for an example set of parameters for each node.

     - Note: Although optimized, the parameters represent a suitable starting point for lipid analysis for the QE HF and should be systematically optimized for users’ specific LC-MS/MS setup.

---

![new lipid class](https://uwmadison.box.com/shared/static/b5gt74hfir7a71yd33x1y3xs0xrcnzh3.gif)

---

- Select "Run" and "Ignore" to start the data analysis process.

### Creating the Unaligned Workflow

- In the same study, create a new workflow.  Add and connect the correct workflow nodes to re-create the unaligned workflow seen below.

      - To ensure correct merging of the unaligned and aligned datasets, use the same parameters as those used in the aligned workflow.

- Select "Run" to start the data analysis process.

---

![new adduct](https://uwmadison.box.com/shared/static/yzjm5209a074iszsorkdhw3jdulyoj7o.gif)

---

### Exporting Feature Tables