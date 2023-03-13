# PhenoDB Connection and Usage Instructions

## General
PhenoDB is a PostgreSQL relational database hosted on Amazon Web Services.

The URL of the database is:
`postgresql-cluster.cluster-cjghupwohy3q.eu-west-2.rds.amazonaws.com`
And the default port to connect to is
`5432`

To access the database you need to connect through the SSH server. The URL of the server is:
`vpn.bredcap.org.uk`
And the port to use on the SSH server is
`22`

To connect to the PhenoDB you need two accounts, a SSH tunnel account and a database account.

## SSH tunnel
You can set up an SSH tunnel (SSH port forwarding) using the command line utility. An SSH tunnel opens a connection between a local port and some remote server. When the tunnel is open, you can connect to the remote server using the tunneled local port, for example localhost:65432.

Setting up an SSH tunnel can be done as (here using my user2 and local port 65432):
```
#Linux version
# -f Go to background
# -L local connection - Specifies that connections to the given TCP port or Unix socket on the local (client) host are to be forwarded to the given host and port, or Unix socket, on the remote side.
# -N Do not execute a remote command, for forwarding port only
ssh -f -L 65432:postgresql-cluster.cluster-cjghupwohy3q.eu-west-2.rds.amazonaws.com:5432 user2@vpn.bredcap.org.uk -N

#Windows version
#seemingly working
ssh -fN -L 65432:postgresql-cluster.cluster-cjghupwohy3q.eu-west-2.rds.amazonaws.com:5432 user2@vpn.bredcap.org.uk
```


Alternatively you can specify the SSH tunnel details in your SQL GUI tool, such as pgAdmin or DBeaver. Then you don’t have to open the tunnel from the command line - see below for the full tool configuration.


## Connecting your SQL GUI tool
This is how you configure the connection settings on pgAdmin (here using my tng2101 database user and user2 SSH user):
<img width="625" alt="Screenshot 2022-09-30 at 11 56 54" src="https://user-images.githubusercontent.com/16742853/193255598-b504d510-ff88-4158-a394-1870f36606e5.png">

<img width="624" alt="Screenshot 2022-09-30 at 11 57 12" src="https://user-images.githubusercontent.com/16742853/193255675-66e16696-c3ab-48cb-8bf0-d3f9cb5fa4ae.png">

To not use the tool SSH settings but rather the command line SSH tunnel (using port 65432 as previously, and the postgresql user):

<img width="623" alt="Screenshot 2022-09-30 at 11 57 26" src="https://user-images.githubusercontent.com/16742853/193255695-cfb2022d-2217-429f-bc5d-53ff046ecb42.png">
<img width="626" alt="Screenshot 2022-09-30 at 11 57 40" src="https://user-images.githubusercontent.com/16742853/193255707-3c9d1f0e-7494-48d2-9d34-1ae7172d6032.png">

## List of tools
Here is a list of tools to use as graphical interfaces with the database.

* PgAdmin
  https://www.pgadmin.org/

* DBeaver
  https://dbeaver.io/
  Or use Eclipse (https://www.eclipse.org/downloads/) with the DBeaver plugin.

## SQL templates
### View the cohort inventory; an overview of the available variables
The view met.cohort_inventory is a view that brings together information about what metadata there is in the database related to stored cohort data in the tables under the coh schema. It shows all available variables with corresponding metadata.

Only selecting the inventory for the demographics questionnaire, and showing the codes for the items, original variable codes and database variable codes.
```
SELECT assessment_item_code, variable_original_descriptor, assessment_item_variable_code
FROM met.cohort_inventory ci
WHERE ci.assessment_code = 'covidcnsdem'
```

### Extracting cohort data
The function coh.create_current_assessment_item_variable_tview stores a selection of cohort data in the temporary view t_export_data.
Example: simple selection of specified items from the demographics questionnaire:
```
SELECT * FROM coh.create_current_assessment_item_variable_tview(
	cohort_code => 'covidcns',
	instance_code => '2023',
	assessment_code => 'covidcnsdem',
	assessment_version_code => '1',
	assessment_item_code => ARRAY['dateofbirth','dobage','ethnicorigin']
	);
SELECT * FROM t_export_data;
```

Example: select specified items from the demographics questionnaire into a temporary table named mydem (think of this as an object or variable in another programming language):
```
SELECT * FROM coh.create_current_assessment_item_variable_tview(
	cohort_code => 'covidcns',
	instance_code => '2023',
	assessment_code => 'covidcnsdem',
	assessment_version_code => '1',
	assessment_item_code => ARRAY['dateofbirth','dobage','ethnicorigin']
	);
CREATE TEMP TABLE mydem AS SELECT * FROM t_export_data;
```

Example: extract more data from the PHQ-9 questionnaire and store in the myphq9 temporary table:
```
SELECT * FROM coh.create_current_assessment_item_variable_tview(
	cohort_code => 'covidcns',
	instance_code => '2023',
	assessment_code => 'phq9',
	assessment_version_code => '1'
	);
CREATE TEMP TABLE myphq9 AS SELECT * FROM t_export_data;
```

Example: join both temporary tables to get a combined view (individuals part of both datasets):
```
SELECT * FROM mydem, myphq9
WHERE mydem._stage=myphq9._stage AND mydem._individual_identifier=myphq9._individual_identifier;
```

## Use the database from R
### Using the phenodbr R package
The phenodbr package works as a wrapper for most of the functions in the PhenoDB database. Get the package from:
https://github.com/tnggroup/phenodbr

A typical installation from R would include installing devtools and then using the install_github function to install the phenodbr package from GitHub.
```
install.packages("devtools")
devtools::install_github("tnggroup/phenodbr")
```

Making and cohort data extraction with the phenodbr package is done by setting up your connection by creating a phenodbr object (with the pgDatabaseUtilityClass function) and then using the selectExportData member function. Example below using my tng2101 user and an SSH tunnel connection activated from the command line on port 65432.
```
library(phenodbr)

cinfo<-c()
cinfo$pw <- rstudioapi::askForPassword(prompt = "Enter database password for specified user.") #Enter your password each time you run the script, not to have to store it in the code. Only works on rstudio with a graphical interface.
cinfo$host<-"localhost"
cinfo$dbname<-"phenodb"
cinfo$user<-"tng2101"
cinfo$port<-65432 

dbutil <- pgDatabaseUtilityClass(host=cinfo$host, dbname=cinfo$dbname, user=cinfo$user, port=cinfo$port, password= cinfo$pw)

dbutil$selectExportData(
  cohortCode = "covidcns",
  instanceCode = "2023",
  assessmentCode = "covidcnsdem",
  assessmentVersionCode = "1",
  assessmentItemCodeList = c("dateofbirth","dobage","ethnocorigin")
  )
View(dbutil$exportDataDf) #The extraction will be in dbutil$exportDataDf
```
