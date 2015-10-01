# Welcome to the demo wiki!


## Installing CKAN
In the simplest case, installing CKAN should be a matter of running three commands: to run PostgreSQL, Solr, and CKAN:

`$ docker run -d --name db ckan/postgresql`

`$ docker run -d --name solr ckan/solr` (This is broken :-1:  

NB: This one works https://registry.hub.docker.com/u/milafrerichs/ckan_solr/ :+1: )
as described here
https://github.com/ckan/ckan/issues/2255

`$ docker run -d -p 80:80 --link db:db --link solr:solr ckan/ckan`


## Add an Admin (You'll need this to add datasets)

Add an administrator account to your CKAN:

`docker run -i -t --link db:db --link solr:solr \`
    `ckan/ckan \`
    `/sbin/my_init -- \`
    `/bin/bash -c \`
    `'$CKAN_HOME/bin/paster --plugin=ckan sysadmin -c $CKAN_CONFIG/ckan.ini add administrator'`