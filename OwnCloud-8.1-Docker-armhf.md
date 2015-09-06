```
docker run --restart=always -d -p 80:80 --name oc armv7/armhf-owncloud:8.1
### Run OC in browser, set admin account name and pw
docker stop oc
docker run -t -i --volumes-from oc --name oc-maint armv7/armhf-owncloud:8.1 bash
<<<oc-maint>>> apt-get update
<<<oc-maint>>> apt-get -y install sudo 
<<<oc-maint>>> sudo -u www-data php occ help
<<<oc-maint>>> rm -r /var/lib/apt/lists/*
<<<oc-maint>>> exit
docker restart oc
docker commit -m 'adding sudo' oc-maint oc-maint
docker rm oc-maint
docker run -t -i --volumes-from oc --name oc-maint oc-maint bash
<<<oc-maint>>> exit
```
 