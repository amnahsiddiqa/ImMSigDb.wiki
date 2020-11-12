Welcome to the GCPFirebase_ImmuneData wiki!
## ImmuneData--Database
ImmuneData is a NoSQL document-oriented database created using Cloud Firestore [Intro to Firestore](https://firebase.google.com/docs/firestore) or [wiki of this git repo](https://github.com/amnahsiddiqa/GCPFirebase_ImmuneData/wiki) .



We have three lists 
- Served  (Up in Firestore - versioned )
- Staged (sitting there waiting to cleaned and go up in version)
- Enstage (waiting to be staged- might need extraction) 

Everything after enstage has a version and a model category (pathways, gene sets)

**Details on Added Data**

#### Served

* InnateDB models
* LI BTMs
* DC-Modules Gen1
* DC-Modules Gen2
* DC-Modules Gen3
* [CELL MARKER DB](https://github.com/amnahsiddiqa/GCPFirebase_ImmuneData/wiki/CellMarker_Data)
* Monaco et al 2019-- cell reports rna seq deconvolution data

#### Staged 
* Cell Pedia
#### Enstage 
* Human Cell Atlas
*  scRNA seq---Pipeline (GitHub--pipeline--working) ---prediction --data sets ---- using GRN inference algorithms 



**Ontologies to discuss**

* CellPedia
* Cell Ontology

***
