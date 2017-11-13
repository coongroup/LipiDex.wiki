# Peak Finding Using MZMine 2

## Overview

To generate feature tables from MZMine 2 which are compatible with LipiDex, users must generate separate positive and negative polarity feature tables.  The parameters and filtering steps shown below represent a suitable starting point for lipid analysis for the QE HF and should be systematically optimized for users’ specific LC-MS/MS setup.  Different filtering steps and algorithms may be used provided that the final exported peak table is correctly formatted.

Click [here](https://github.com/coongroup/LipiDex/blob/master/Example%20Data/MZmine2_Example_Parameters.pdf) for a full list of all parameters used below.

For additional information and support for MZmine 2, please see the [MZmine 2 GitHub page](http://mzmine.github.io/).

Note: If you use MZmine 2, please cite the following:

---

Pluskal, Tomáš, Sandra Castillo, Alejandro Villar-Briones, and Matej Orešič. "MZmine 2: modular framework for processing, visualizing, and analyzing mass spectrometry-based molecular profile data." BMC bioinformatics 11, no. 1 (2010): 395.

---

## Instructions

### Generate Positive Mode Feature Table

- Open MZmine 2 and select "Raw Data Import" from the "Raw data methods" menu.

- If the LC-MS/MS files were collected using separate polarities, select all positive mode files.  Otherwise, select all files and select "Open".

---

![import_raw.gif](https://uwmadison.box.com/shared/static/g2q0jvkr1zb8e9clla94igig5m0bsb0h.gif)

---

- Select all of the raw files in the "Raw data files" pane and select "Mass Detection" under the "Raw data methods >> Peak detection" menu.  

    - Note: if LC-MS/MS files were acquired using fast polarity switching, extract only the positive polarity masses using the "Set Filters" menu of the "Mass Detection" pane.

- Once all parameters are updated, select "OK" to extract mass traces from the raw files.
---

![mass_detection.gif](https://uwmadison.box.com/shared/static/cwpnxb9qgydpc47ajkepagyrz9c7047d.gif)

---

- Select all of the raw files in the "Raw data files" pane and select "Chromatogram Builder" under the "Raw data methods >> Peak Detection" menu.

- Once all parameters are updated, select "Ok" to extract chromatographic features.

---

![peak_detection.gif](https://uwmadison.box.com/shared/static/8xhehv9mtqwllj6tg53i9x1k98bqupl1.gif)

---

- In the "Peak lists" pane, select all of the generated peak lists.

- Select "Chromatogram deconvolution" under the "Peak list methods >> Peak detection menu".

- Once all parameters are updated, select "OK".

---

![chrom_deconvolution.gif](https://uwmadison.box.com/shared/static/69ilxgknnm4u9czfgr8hch6bqkmify1d.gif)

---

- In the "Peak lists" pane, select all of the deconvoluted peak lists.

- Select "Isotopic peaks grouper" from the "Peak Lists >> Isotopes" menu.

- Once all parameters are updated, select "OK" to merge isotopes from the same isotopic cluster.

---

![merge_isotopes.gif](https://uwmadison.box.com/shared/static/ilp4zwgzjltsjrriqotdas4w853vuv80.gif)

---


- If multiple files were analyzed, they must be aligned to remove retention time drift.  Select all of the de-isotoped peak lists and select one of the two alignment algorithms from the "Peak list methods >> Alignment" menu.

- Once all parameters are updated, select "OK" to align feature retention times.

---

![align_rt.gif](https://uwmadison.box.com/shared/static/rkyggpuomovxe8r585zfn3gkj3ptnij5.gif)

---

- At this point, all of the peak lists will be merged into a single, aligned peak list.  If multiple LC-MS/MS experiments are being analyzed, it is beneficial to re-search for features detected in only a fraction of the files.  To do this, select the aligned peak table and select one of the two gap filling algorithms from the "Peak list methods >> Gap filling" menu.

- Once all parameters are updated, select "OK" to attempt to fill gaps.

---

![fill_gaps.gif](https://uwmadison.box.com/shared/static/d0p8w7z43kexqv573qrorlj8i0m536s5.gif)

---

- If multiple LC-MS/MS experiments are being analyzed, it is often beneficial to remove features which were only detected in a fraction of the files to remove spurious peak detections.  To do this, select the gap-filled peak list.

- Select "Peak list rows filter" from the "Peak list methods >> Filtering" menu.

- Once all parameters are updated, select "OK" to filter features.

---

![filter_features.gif](https://uwmadison.box.com/shared/static/tujfxu3ul4ej1gxzyauazu6halp5ff1g.gif)

---

- To export the final feature table, select the filtered peak table in the "Peak lists" pane and select "Export to CSV" from the "Peak list methods >> Export/Import" menu.

- Update all parameters and select "OK" to export the feature table.

     - Note: to ensure LipiDex can access all of the necessary feature data, make sure all of the parameters match those found [here](https://github.com/coongroup/LipiDex/blob/master/Example%20Data/MZmine2_Example_Parameters.pdf).

---

![export.gif](https://uwmadison.box.com/shared/static/k9fgj1h8vgb6ojyadlsl2d1us8ksy9ba.gif)

---

### Generate Negative Mode Feature Table

- To generate the negative mode feature table, follow all of the previously listed instructions.  Make sure to change all of the required polarity filters to negative polarity.