### Install & run mysql Docker container
```
docker run --restart=always -d --name oc-mysql -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=oc -e MYSQL_USER=oc -e MYSQL_PASSWORD=oc armv7/armhf-mysql:5.5
```

### Install & run OwnCloud Docker container
```
docker run --restart=always -d --link oc-mysql:mysql -p 80:80 --name oc armv7/armhf-owncloud:8.1
```
### Run OC in browser, set admin account name and pw then stop OwnCloud Container
```
docker stop oc
```

### switch to mysql database 

Start an volatile OwnCloud Container for maintenance
```
docker run -ti --volumes-from oc --link oc-mysql:mysql --rm armv7/armhf-owncloud:8.1 bash
<<<>>> apt-get update && apt-get -y install sudo
(https://doc.owncloud.org/server/8.1/admin_manual/configuration_database/db_conversion.html)
<<<>>> sudo -u www-data php occ db:convert-type --all-apps --password="oc" mysql "$MYSQL_ENV_MYSQL_USER" "oc-mysql" "$MYSQL_ENV_MYSQL_DATABASE"
<<<>>> exit
docker restart oc

### Run OC in browser, enable encryption and external storage apps, enable calendar and contacts apps,
### activate encryption in admin settings (https://doc.owncloud.org/server/8.1/admin_manual/configuration_files/encryption_configuration.html)
### Log off and log on again (takes some time until user encryption keys are generated)
### Set a recovery key in OC

# External storage via SMB/CIFS requires smbclient package (and SMBFS support in linux kernel) 
docker exec -ti oc bash -c "apt-get update && apt-get -y install smbclient && rm -rf /var/lib/apt/lists/*"

```
 