Following instructions describe how to configure MariaDB instead of PostgreSQL as Alfresco Repository Database.

1. Replace `postgres` service by `mariadb` service in [docker-compose.yml](https://github.com/keensoft/docker-alfresco/blob/master/docker-compose.yml)

```
    db:
      image: mariadb:latest
      container_name: mariadb
      volumes:
        - ./volumes/data/mariadb_data:/var/lib/mysql
        - ./volumes/logs/mariadb:/var/log/mysql
      environment:
        - MYSQL_ROOT_PASSWORD=alfresco
        - MYSQL_DATABASE=alfresco
        - MYSQL_USER=alfresco
        - MYSQL_PASSWORD=alfresco
      networks:
        - internal
      command: [mysqld, --character-set-server=utf8mb4, --collation-server=utf8mb4_unicode_ci, --wait_timeout=28800]
```

2. Modify database connection properties in `alfresco` service in [docker-compose.yml](https://github.com/keensoft/docker-alfresco/blob/master/docker-compose.yml) 

```
    alfresco:
        build: ./alfresco
        container_name: alfresco
        depends_on:
            - db
        environment:
            JAVA_OPTS : '
                -Ddb.driver=org.mariadb.jdbc.Driver
                -Ddb.username=alfresco
                -Ddb.password=alfresco
                -Ddb.url=jdbc:mariadb://db:3306/alfresco?useUnicode=true\&characterEncoding=UTF-8
...
                '
```

3. Download [MariaDB Connector/J](https://mariadb.com/kb/en/library/about-mariadb-connector-j/) and copy driver to a new folder `tomcat/lib` under [alfresco](https://github.com/keensoft/docker-alfresco/tree/master/alfresco) Dockerfile folder

Below a sample command is included:

```
$ mkdir docker-alfresco/alfresco/tomcat/lib
$ cp mariadb-java-client-2.2.3.jar docker-alfresco/tomcat/lib
```

4. Include these lines at the end of [Alfresco Dockerfile](https://github.com/keensoft/docker-alfresco/blob/master/alfresco/Dockerfile) to copy the driver inside Tomcat Lib

```
# Install MariaDB Driver
COPY tomcat/lib $TOMCAT_DIR/lib
```
