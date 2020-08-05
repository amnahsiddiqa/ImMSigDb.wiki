# Set up a VENV using conda 

My personal preference is to create a virtual environment (VENV) for each python project as to keep the dependencies for each of them cleanly separate. It often becomes a headache when two different projects would want to use different versions of python itself or libraries/packages. 

In this case I started with python 2.7 and later in the time I get to know that string handling in python 2.7 is causing trouble in GCP SDK Firebase client library by treating them as blobs - So I switched to python 3.7.x.


 
`conda -V `
`conda 4.8.3`








