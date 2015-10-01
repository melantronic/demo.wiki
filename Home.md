# Welcome to the demo wiki!


## Installing CKAN
In the simplest case, installing CKAN should be a matter of running three commands: to run PostgreSQL, Solr, and CKAN (This first time you run these get downloaded/pulled):

`$ docker run -d --name db ckan/postgresql`

`$ docker run -d --name solr ckan/solr` (This is broken :-1:  

NB: This one works https://registry.hub.docker.com/u/milafrerichs/ckan_solr/ :+1: )
as described here
https://github.com/ckan/ckan/issues/2255

`$ docker run -d -p 80:80 --link db:db --link solr:solr ckan/ckan`


## Add an Admin (You'll need this to add datasets)

Add an administrator account to your CKAN:

NB:It will prompt to confirm user/password

`docker run -i -t --link db:db --link solr:solr \`
    `ckan/ckan \`
    `/sbin/my_init -- \`
    `/bin/bash -c \`
    `'$CKAN_HOME/bin/paster --plugin=ckan sysadmin -c $CKAN_CONFIG/ckan.ini add administrator'`

## Health Check
`docker ps `should list all 3 containers started (postgres,solr,ckan). 

e.g. 
CONTAINER ID        IMAGE                    COMMAND                 CREATED             STATUS              PORTS                NAMES
e3c770115418        ckan/ckan                "/sbin/my_init"         25 minutes ago      Up 25 minutes       0.0.0.0:80->80/tcp   furious_cori
fc5753c99f02        milafrerichs/ckan_solr   "java -jar start.jar"   28 minutes ago      Up 28 minutes       8983/tcp             solr
ef713c320712        ckan/postgresql          "/usr/local/bin/run"    26 hours ago        Up About an hour    5432/tcp             db


`docker logs -f <container id>` for each one to be sure it's clean

## Running

Open the browser to wherever docker is running on do an ip config from your docker prompt. This should be the main url of your CKAN Data Portal

:8ball: Should be good