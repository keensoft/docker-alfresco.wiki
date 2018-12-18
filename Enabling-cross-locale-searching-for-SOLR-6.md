SOLR 6 is configured by default to search only using one locale (e. g. English). Following instructions describe how to configure SOLR 6 to provide cross locale searching, that is, a user with the browser in Spanish language will obtain the same searching results as a user with a browser in English language.

1. Comment `image` property in `solr6` service at [docker-compose.yml](https://github.com/keensoft/docker-alfresco/blob/master/docker-compose.yml) by a local image tag `build`

```
    solr6:
#        image: alfresco/alfresco-search-services:1.2.0
         build: ./solr6
```

2. Create a folder `solr6` with a `Dockerfile` inside having following contents

```
FROM alfresco/alfresco-search-services:1.2.0

# Uncomment properties to provide cross locale searching feature
RUN set -x \
    && sed -i '/alfresco.cross.locale.datatype/s/^#//g' $DIST_DIR/solrhome/conf/shared.properties
```

3. Remove `data/solr-data` contents

```
$ rm -rf data/solr-data/
```

4. Restart Docker Compose by building images

```
$ docker-compose up --build
```