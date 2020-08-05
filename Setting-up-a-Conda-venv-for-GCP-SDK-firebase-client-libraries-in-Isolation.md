# Set up a VENV using conda 

My personal preference is to create a virtual environment (VENV) for each python project as to keep the dependencies for each of them cleanly separate. It often becomes a headache when two different projects would want to use different versions of python itself or libraries/packages. 

In this case I started with python 2.7 and later in the time I get to know that string handling in python 2.7 is causing trouble in GCP SDK Firebase client library by treating them as blobs - So I had to switch to python 3.7.x.

A helpful comprehensively described resource for conda venvs is [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#)  

A short summary of steps for getting started is below:

1. Check the conda version installed by typing in terminal client: 

        $conda -V 
        conda 4.8.3

2. Check for updates and upadate the packages if necessary by typing y to proceed.

        $conda update conda 


3. Create a separate venv for working with and activate it 

        $conda create -n yourenvname python=3.7 anaconda
        $source activate yourenvname

You have to activate your venv every time you start a new session explicitly by source activating your venv name.

4. For checking the packages already installed in your venv after source activating it type : 
        
         $conda list 

5. Install your required packages in your new venv by using first command below or directly activating your venv and then doing normal installations: 
        
         $conda install -n yourenvname [package]

   For installing required firebase clients I did:  

         $source activate yourenvname
         $sudo pip install firebase-admin

6. For deactivating a venv (no need of venv name): 

         $conda deactivate

7. Because I have already many venvs and I often have to check the full venvs list for activating one of them which can be done by typing in terminal:

        $conda env list 



