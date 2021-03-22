


## Data Description:

Four Downloaded Files From Source:
 
   1. All cell markers	All cell markers of different cell types from different tissues in human and mouse.
       (This is a superset of three files below--Have some confusion on its integration like how they did it --- will get back later to                  check)--local filename **(AllCellMarkers08062020.tsv)**

   2. Human cell markers	Cell markers of different cell types from different tissues in human.	--local filename  **(HumanCellMarkers_08062020.tsv)**

   3. Mouse cell markers	Cell markers of different cell types from different tissues in mouse.	--local filename **(MouseCellMarkers_08062020.tsv)** 

   4. Single cell markers	Cell markers derived from single-cell sequencing researches in human and mouse.	 --local filename **(SingleCellMarkers08062020.tsv)**

##Data Collection strategy

- publications only 
three types of searches based on 
- single cell data (published signatures for different cell types from supplementary files)
- immunophenotyping, flow cytometry, immunostaining etc type of published articles
- by handbooks or instruc- tion of website from 8 companies (BIO-Rad, Labome, BD biosciences, R&D Systems, BioLegend, abcam, Miltenyi Biotec and Thermo Fisher Scientific).

***
## Updates on GCP:

Cleaning Done Things:

* Just added ids for each file row for now -- Have not made sure how they overlap among super set and subset 
   
   1. All cell markers	-- 4126 sets/rows

   2. Human cell markers -- 2871 sets/rows

   3. Mouse cell markers -- 1054 sets/rows	

   4. Single cell markers -- 538 sets/rows (both human/mouse)	


Cleaning To dos: 

* DTS: Ids thingie --- how they overlap among super set and subset 
* how many genes present in each set could be added 
* we want members genes as in Li_BTMS? Lets discuss it once for all for all project DBs--to follow unified standard 

 
Note: All of these files with full content are up.

***
## Directory Tree on Synapse
Data is up in Synapse:

        ├── CellMarker
        │   ├── CleanData
        │   ├── ExtraThingies
        │   ├── HumanBloodAnalysisData
        │   ├── JsonFilesUploaded
        │   ├── RawData
        │   └── Scripts

***

## Scripts to Run -- 
Note : Will combine in next flow script later -- Thats easy job

![](https://github.com/amnahsiddiqa/GCPFirebase_ImmuneCellSignaturesDatabase/blob/master/Workflow_CellMarker_20200807-v2.png)
***



## Weblink:

Access CellMarker database here:  http://biocc.hrbmu.edu.cn/CellMarker/


## License Type and Database Release Version Information:

* No other Info on website than:
  Copyright © College of Bioinformatics Science and Technology, Harbin Medical University. 

* The reference Paper says though
"The CellMarker resource will be updated four times per year, depending on the number of newly published literature, especially those with single-cell RNA sequencing experiments."

* Paper Published in January 2019--So far looks like just one release.


## Reference for Citation:

Zhang, X., Lan, Y., Xu, J., Quan, F., Zhao, E., Deng, C., ... & Ping, Y. (2019). CellMarker: a manually curated resource of cell markers in human and mouse. Nucleic acids research, 47(D1), D721-D728.

This is an Open Access article distributed under the terms of the Creative Commons Attribution Non-Commercial License (http://creativecommons.org/licenses/by-nc/4.0/), which permits non-commercial re-use, distribution, and reproduction in any medium, provided the original work is properly cited. 

