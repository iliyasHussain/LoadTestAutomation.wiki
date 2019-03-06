
**Objective**: Being part of Alexa IN-managed Skills Certification Team, we have to load test a list marketing skills on a weekly basis. In order to do that we have to prepare an output file based on the raw data file provided by the pre-marketing teams. This is a redundant and time consuming task and to overcome this I came up with the idea to automate the entire process of creating the input file for the load test console.

**Scope for the version-1 of the script:**
* Fetch the list of skill IDs from the raw data file provided.
* Navigate to CIC page, add the 'packaging_Skills' badge to all the skills (if it is not added already).
* Filter all unmanaged skills and check if they were load tested earlier.
* If the skill wasn't load tested previously or had failed the load test, then write the corresponding skill ID to the output text file.
* To each entry in the output file, append the skill version i.e. 'live' and the skill locale that will be targeted for load test e.g. 'en-US'

**Note:**
This is currently under development and ETA for first roll-out is 14/03/2019.
