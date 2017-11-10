# Peak Finding Using Compound Discoverer

## Overview

To generate feature tables from Compound Discoverer which are compatible with LipiDex, users must generate both a retention time aligned and unaligned feature table.  This allows LipiDex to access the actual feature retention times for accurate association of MS/MS identifications.

## Instructions

### Creating a New Study

- Open Compound Discoverer and select "New Study and Analysis" from the main menu and click "Next"

---

![new_study.gif](https://uwmadison.box.com/shared/static/wtkdloj1hw4d6jqz0092vm1t0m7revjl.gif)

---

- Fill in the appropriate study fields and select the directory where the new study will be created.  Once completed, click "Next"

---

![study_name.gif](https://uwmadison.box.com/shared/static/1375dzn9op8qknxbfv0iddw5slmqdb3r.gif)

---

- Select "Add Files" and select all .raw files for the study.

     - Note: Because of the file identifiers used by Compound Discoverer, any subsequent changes to this file list will require a new study to be created.  If any changes are made to the file list, LipiDex will not be able to associate File ID numbers with the correct .raw file.

- Select "Next" and identify any blank matrix files as blanks.

- Select "Next" and "Finish".

    - Note: Because of the file identifiers used by Compound Discoverer, do not apply any sample groups to the study.

---

![add_files.gif](https://uwmadison.box.com/shared/static/yb99j8mrjt5rulv9ye4s34smfkzn70ma.gif)

---

### Creating the Aligned Workflow

- In the "Workflow" tab, add and connect the correct workflow nodes to re-create the workflow seen below.  Click [here](https://github.com/coongroup/LipiDex/blob/master/Example%20Data/Compound_Discoverer_Example_Parameters.pdf) for an example set of parameters for each node.

     - Note: Although optimized, the parameters represent a suitable starting point for lipid analysis for the QE HF and should be systematically optimized for users’ specific LC-MS/MS setup.

---

![aligned_workflow](https://uwmadison.box.com/shared/static/c2g7a66fo9w03r1d8rb94sp0zpg30wn7.png)

---

- Select "Run" and "Ignore" to start the data analysis process.

---

![submit_aligned.gif](https://uwmadison.box.com/shared/static/wqkhu6ku6apg87paxwfzwv2m1yxsz7ao.gif)

---

### Creating the Unaligned Workflow

- In the same study, create a new workflow.  Add and connect the correct workflow nodes to re-create the unaligned workflow seen below.

     - To ensure correct merging of the unaligned and aligned datasets, use the same parameters as those used in the aligned workflow.

---

![unaligned_workflkow](https://uwmadison.box.com/shared/static/5tlnfcup87m3x13bsw1ztlvxlhswefzw.png)

---

- Select "Run" to start the data analysis process.

---

![submit_unaligned](https://uwmadison.box.com/shared/static/v518zkdmremwljomwqx8kmrumzryhd66.gif)

---

### Exporting Feature Tables

- From the job queue, select the aligned experiment and click "Open Results"

---

![open_from_queue.gif](https://uwmadison.box.com/shared/static/pv83y8aqncin84hefueg5nwilwpunnhz.gif)

---

- Right click on the data matric and select "Export" and "Export to Excel..."

---

![open_export.gif](https://uwmadison.box.com/shared/static/v0ixjr0fp81mye3dsp0qmvra2n2ukzzo.gif)

---

- To ensure all the necessary peak data is imported into LipiDex, select the following options: Level 1:Compounds, Level 2:Compounds per File, Level 3:Features.

- Select "Export" to generate the aligned .xlsx data table.

---

![export_aligned.gif](https://uwmadison.box.com/shared/static/fidsmdypf42w882cvb6inj1g1c8dalj3.gif)

---

- Follow the same steps to open the unaligned workflow export menu.

- To ensure all the necessary peak data is imported into LipiDex, select the following options: Level 1:Features

- Select "Export" to generate the aligned .xlsx data table.

---

![export_unaligned](https://uwmadison.box.com/shared/static/dblsy2gi9fae60qldnqdaewk7zazrv59.gif)

---

- Finally, save each .xlsx file as a comma separated value (CSV) sheet for use in Peak Finder.