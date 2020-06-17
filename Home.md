ImmuneData--Database
ImmuneData is a NoSQL document-oriented database created using Cloud Firestore(Intro to Firestore on (https://firebase.google.com/docs/firestore or https://github.com/amnahsiddiqa/Lab01/wiki/Firestore ).





**To import mummichog models**
To download the data together with mummichog v1 src (v2 changed to JSON strings; this one is native Python):
https://pypi.org/project/mummichog1/#files

`shuzhao@N8:~/play/mummichog1$ ls`

`base.py          config.py               __init__.py  ng_modularity.py  reporting.py`
`command_line.py  functional_analysis.py  main.py      pydata            websnippets.py`


***
**Planning**

* Import existing metabolic models into Azimuth-proto-v1 

  Start with MFN in mummichog, then RECON3D.

* Import existing metabolite databases into Azimuth-proto-v1 

  Start with HMDB.

* Upload experimental data from U2C to Azimuth-proto-v1 

  Start with two experiments, including MS1 and MS^n.

  We'll try out models for a chemical feature. 

  Each feature can be defined by m/z, retention time, mas intensity, total ion count, FWHM and peak shape, and meta information from the experiment (instrument, experiment ID, etc).

* Experimenting UI for data presentation and visualization 

  This will be javasript based.

  Use Massbank of North America, http://adap.cloud/ and HMDB as starting examples.

## Future modeling

The metabolic models can become more elaborate. The COBRA project has a set of model definitions, which can be considered at next stage:

https://github.com/opencobra/cobrapy/tree/devel/cobra


***
