# Welcome to the demo wiki!


## Installing CKAN
In the simplest case, installing CKAN should be a matter of running three commands: to run PostgreSQL, Solr, and CKAN:

`$ docker run -d --name db ckan/postgresql`

`$ docker run -d --name solr ckan/solr` (This is broken :-1:  

NB: This one works https://registry.hub.docker.com/u/milafrerichs/ckan_solr/ :+1: )

`$ docker run -d -p 80:80 --link db:db --link solr:solr ckan/ckan`


### Fixing CKAN SOLR Issue

`wget https://github.com/ckan/ckan/blob/master/ckan/config/solr/schema.xml`

`docker run -d --name solr -v pwd/schema.xml:/opt/solr/example/solr/ckan/conf/schema.xml ckan/solr`


as described here
https://github.com/ckan/ckan/issues/2255
