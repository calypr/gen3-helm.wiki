# Secret Server Integrations

Added support for Secret Server in the Makefile on gen3-helm ohsu-develop branch:
https://github.com/ACED-IDP/gen3-helm/blob/ohsu-develop/Makefile#L94-L106
Commands docs

## Setup

To get this script to work you will need to have built the venv that the click script runs from:
```
python -m venv venv
source venv bin activate
pip install -r requirements.txt
deactivate
``` 

You will also have to request for access to the Secret Server account through ACC Service Ticket. Contact a member of the team to get the details for this

## Commands 

**fetch-secret** used for replacing your Secrets-[deployment] directory with the version that is on Secret Server. 
ex: `make fetch-secret ENV=local` where env can be local, development, production, cbds, etc. 

**make [deployment]** Added a feature to this command where every time you make a deployment 
your secrets directory is uploaded to secret server and overwrites the old deployment secrets.

**list-secret** This command lists all the secrets on secret server and gives secret ids. Secret ids can be used for uploading a file to a different secret that isn't one of the standard "Secrets-[env]" secrets. 
Note: The makefile is calling a click python script that uses token caching, saving the token to disk in the format like _.SSToken.2024-05-03 08/32/31.649924_ . If the token is less than 20 minutes old the script will not ask for credentials and use the token instead. 


The click script can be viewed here: 
https://github.com/ACED-IDP/gen3-helm/blob/ohsu-develop/SSClient.py

## Authentication
Username - your admin username for secret server

Password - your password for secret server

OTP - your one time password, generated from the DUO app