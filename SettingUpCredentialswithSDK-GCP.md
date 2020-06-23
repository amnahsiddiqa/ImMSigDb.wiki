#Have to add details of setting up Conda venn and installing sdk and using GCP download from it

# SO now that you have installed SDK https://cloud.google.com/sdk/docs/quickstart-macos
To list accounts whose credentials are stored on the local system:
gcloud auth list

/Users/momo/.config/gcloud


Cloud Client Libraries for the Google Cloud Storage API.

Conda activate gcpsdk

Installing the client library--python 3.7
pip install --upgrade google-cloud-storage


temporary setting for a session




in terminal run
export GOOGLE_APPLICATION_CREDENTIALS="/Users/momo/Desktop/GCPTest/immune-data-1e7cfe9be91b.json"







Gsutil downloading is not working for me 
gsutil cp -r gs://transfer2020 /Users/momo/Desktop/GCPTest

Error:
/storage_apitools/storage_v1_client.py", line 38, in StorageV1
    _USER_AGENT += gslib.USER_AGENT
AttributeError: module 'gslib' has no attribute 'USER_AGENT'