Note: This is assuming you have a fully functioning local app (in nodejs) working with frontend/backend. This process gets you from local to the cloud.

# Research
* App Engine is a great place to host your app since it is so automated. The main decision to make in the beginning is what kind of environment in App Engine you want. [This](https://cloud.google.com/appengine/docs/the-appengine-environments) documentation helped a lot in deciding that standard was right for what we needed.
* Once you have decided what environment you will use (standard or flexible), that will dictate what you list in the app.yaml file (the most critical file you create in this process)

# Building Locally
* For making gcloud changes from local machine, you need the gcloud sdk installed. Get it [here](https://cloud.google.com/sdk/docs/install)
* If you have not already, clone the repo from Github/Bitbucket onto your local machine, and cd into it or use vscode.
* Run "npm install" to get necessary packages installed first time.
* Run "npm run build" and this will create a "build" file inside your frontend file system for gcloud deployment later
* Create "app.yaml" in main folder alongside client and the readme.
* Edit "app.yaml" with at least your runtime variable (for us, we used nodejs14) and the instance_class (for us we used F1, which is the free frontend server to use in app engine)

![image](https://user-images.githubusercontent.com/88292917/187091725-c1de2af6-d3c2-4bad-9525-bd9c9f103baa.png)

# GCP APIs
* A quick note on this is that these APIs are not on by default, but need to be enabled to use App Engine
* Enable the Billing API
* Enable the Cloud Build API (this is that automation that builds the infrastructure written in the build file created after running "npm run build"

# Deployment
* Back inside terminal on main section of folder you run "gcloud app deploy" and confirm when it asks if that is the correct project and billing account.
* When successfully deployed, run "gcloud app browse" to open the instance and view your app running in the cloud!