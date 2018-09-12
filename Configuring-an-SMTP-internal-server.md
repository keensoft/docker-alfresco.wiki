Following instructions describe how to configure a new SMTP service inside the Docker Machine to provide **Outbound Email** features in Alfresco Repository.

>> Default configuration is an open relay that rely on docker networking for protection.

1. Add **SMTP** service to [docker-compose.yml](https://github.com/keensoft/docker-alfresco/blob/master/docker-compose.yml)

```
    smtp:
        image: mwader/postfix-relay
        networks:
          - internal
```

2. Add configuration properties for Alfresco Repository at [alfresco-global.properties](https://github.com/keensoft/docker-alfresco/blob/master/volumes/config/alfresco-global.properties)

```
mail.host=smtp
mail.port=25 
mail.username=anonymous 
mail.password=
mail.protocol=smtp 
mail.smtps.starttls.enable=false 
mail.smtps.auth=false
```
