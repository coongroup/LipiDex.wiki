# Peak Finding Using Compound Discoverer

## Overview

To generate feature tables from Compound Discoverer which are compatible with LipiDex, users must generate both a retention time aligned and unaligned feature table.  This allows LipiDex to access the actual feature retention times for accurate association of MS/MS identifications.

## Instructions

### Creating a New Study

- Open Compound Discoverer and select "New Study and Analysis" from the main menu and click "Next"

---

![new_study.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/new_study.gif)

---

- Fill in the appropriate study fields and select the directory where the new study will be created.  Once completed, click "Next"

---

![study_name.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/study_name.gif)

---

- Select "Add Files" and select all .raw files for the study.

     - Note: Because of the file identifiers used by Compound Discoverer, any subsequent changes to this file list will require a new study to be created.  If any changes are made to the file list, LipiDex will not be able to associate File ID numbers with the correct .raw file.

- Select "Next" and identify any blank matrix files as blanks.

- Select "Next" and "Finish".

    - Note: Because of the file identifiers used by Compound Discoverer, do not apply any sample groups to the study.

---

![add_files.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/add_files.gif)

---

### Creating the Aligned Workflow

- In the "Workflow" tab, add and connect the correct workflow nodes to re-create the workflow seen below.  Click [here](https://github.com/coongroup/LipiDex/blob/master/Example%20Data/Compound_Discoverer_Example_Parameters.pdf) for an example set of parameters for each node.

     - Note: Although optimized, the parameters represent a suitable starting point for lipid analysis for the QE HF and should be systematically optimized for users’ specific LC-MS/MS setup.  Additionally, the choice of [M+TFA-H]-1 ions in the "Detect Unknown Compounds" and "Group Unknown Compounds" nodes overrides Compound Discoverer attempting to merge features from different polarities.  As Compound Discoverer often does this incorrectly, choosing an impossible adduct removes this possibility.  LipiDex does not use any molecular weight information from Compound Discoverer so this does not negatively affect the final results. 

---

![aligned_workflow](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/aligned_workflkow.png)

---

- Select "Run" and "Ignore" to start the data analysis process.

---

![submit_aligned.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/submit_aligned.gif)

---

### Creating the Unaligned Workflow

- In the same study, create a new workflow.  Add and connect the correct workflow nodes to re-create the unaligned workflow seen below.

     - To ensure correct merging of the unaligned and aligned datasets, use the same parameters as those used in the aligned workflow.

---

![unaligned_workflkow](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/unaligned_workflow.png)

---

- Select "Run" to start the data analysis process.

---

![submit_unaligned](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/submit_unaligned.gif)

---

### Exporting Feature Tables

- From the job queue, select the aligned experiment and click "Open Results"

---

![open_from_queue.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/open_aligned.gif)

---

- Right click on the data matric and select "Export" and "Export to Excel..."

---

![open_export.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/export_menu.gif)

---

- To ensure all the necessary peak data is imported into LipiDex, select the following options: Level 1:Compounds, Level 2:Compounds per File, Level 3:Features.

- Select "Export" to generate the aligned .xlsx data table.

---

![export_aligned.gif](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/aligned_export.gif)

---

- Follow the same steps to open the unaligned workflow export menu.

- To ensure all the necessary peak data is imported into LipiDex, select the following options: Level 1:Features

- Select "Export" to generate the aligned .xlsx data table.

---

![export_unaligned](https://github.com/coongroup/LipiDex/raw/master/src/tutorial_gifs/export_unaligned.gif)

---

- Finally, save each .xlsx file as a comma separated value (CSV) sheet for use in Peak Finder.