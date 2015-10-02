# Welcome to the demo wiki!


## Installing CKAN
In the simplest case, installing CKAN should be a matter of running three commands: to run PostgreSQL, Solr, and CKAN (This first time you run these get downloaded/pulled):

`$ docker run -d --name db ckan/postgresql`

`$ docker run -d --name solr ckan/solr` (This is broken :-1:  

NB: This one works https://registry.hub.docker.com/u/milafrerichs/ckan_solr/ :+1: )
as described here
https://github.com/ckan/ckan/issues/2255

So instead run 

`$ docker run -d --name solr milafrerichs/ckan_solr` 

`$ docker run -d -p 80:80 --link db:db --link solr:solr ckan/ckan`


## Add an Admin (You'll need this to add datasets)

Add an administrator account to your CKAN:

NB:It will prompt to confirm user/password (open this command in edit mode and copy also see http://www.prado.it/2014/08/23/how-to-install-ckan-on-centos-7-using-docker-images/)

`docker run -i -t --link db:db --link solr:solr \`
    `ckan/ckan \`
    `/sbin/my_init -- \`
    `/bin/bash -c \`
    `'$CKAN_HOME/bin/paster --plugin=ckan sysadmin -c $CKAN_CONFIG/ckan.ini add administrator'`

## Health Check
`docker ps `should list all 3 containers started (postgres,solr,ckan). 

`docker logs -f <container id>` for each one to be sure it's clean

## Running

Open the browser to wherever docker is running on do an ip config from your docker prompt. This should be the main url of your CKAN Data Portal

:8ball: Should be good