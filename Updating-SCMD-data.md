**This is a work in progress.**

The NHS BSA releases new provisional SCMD data each month via the Open Data Portal. We use this data to inform and update our OpenPrescribing Hospitals tools and measures. The NHS BSA also releases finalised SCMD data in batches - this will be detailed in a separate page.

1) Lookout for new data on the [Open Data Portal](https://opendata.nhsbsa.net/dataset/secondary-care-medicines-data-indicative-price) - new data is normally added around the middle of each month. You can register to receive notifications when new data is uploaded, but this doesn't always seem to be reliable.  
_Look to automate this in future_  

2) Tag Louis in Slack on #openprescribing-hospital to notify him when the data is available and ask him to start importing it.  
_Look to expand who can do this_  

3) When data is imported post on Slack tagging Chris and Vicky to check that the new data looks sensible on OpenPrescribing Hospitals; there should be no extreme unexpected changes. Do this by looking at a few measures at ICB and region level for an area you are familiar with. If the data looks unusual, discuss with the wider team to consider whether there could be any bugs in the latest import.  
_Look to define which measures to look  at_  

4) Using the Bennett Mail Chimp account duplicate the `OpenPrescribing Hospitals - New Data Alert` campaign. Open the newly duplicated campaign and update placeholders {{MONTH YEAR}} with the month and year of the new data. This are in the subject line and in the main body of the email (2 places in total). Send the email to the OpenPrescribing Hospitals New Data Alert segment of users (this should be the one automatically chosen when duplicating).  
_Look to automate this_

