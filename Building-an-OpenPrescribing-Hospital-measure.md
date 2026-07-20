# Building an OpenPrescribing Measure

# Create a new branch

* Load the [OpenPrescribing Hospitals repository](https://github.com/bennettoxford/openprescribing-hospitals).  
* Create a new branch titled as follows: new\_measure\_\_*{measurename}*

# Create a new folder

* Create a new file in [this folder](https://github.com/bennettoxford/openprescribing-hospitals/tree/main/viewer/measures) within the repository.  
* The new folder should be titled as follows: *{measurename}*  
* Within the folder create 2 files:  
`definition.yaml` - See [this page](https://github.com/bennettoxford/openprescribing-hospitals/blob/main/viewer/measures/README.md) for details on the format for this file  
`vmps.sql` - This holds the SQL definition for the measure - see below for more  

# 

# Build code for the measure

* The `vmps.sql` file holds the SQL definition for the measure.
* The SQL is used to select the VMPs to include in the measure and to define if each VMP belongs to numerator or denominator.
* Where possible, pick a similar measure to use as a template.  
* Copy and paste code from this template into your new measure.  
* Edit the code as needed to for your new measure.  
* Determine and check codes for the measure using BigQuery - see this page for how to [test in BigQuery](https://github.com/bennettoxford/openprescribing-hospitals/wiki/Testing-OPH-measures-in-BigQuery)

# 

# Preview the measure

* It is not currently possible to preview a measure from a branch. Once ready to preview the branch will need to be merged into main.
* **IMPORTANT** Ensure the status is set to either `in_development` or `preview` to prevent it being openly available on the site. `in_development` should be used for early iterations - this is only available to logged in (internal) users. `preview` can be used when seeking comments from external users - the measure is available to view by sharing a direct link.
* Once merged ask one of the OPH team (Chris/Louis/Vicky) to import the measure to create the preview.

# Updating an existing measure

* Find the existing measure in: openprescribing-hospitals/viewer/measures
* Create a new branch:  
  * amend\_measure\_\_*{measurename}*


* Edit the file containing the code as needed.  
* Commit your changes to your new branch.  
* Preview it as above.
