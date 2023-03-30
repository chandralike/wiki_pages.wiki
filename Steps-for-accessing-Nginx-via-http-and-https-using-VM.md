
***
## By using Virtual Machine 

## Prerequisites

* Create a ubuntu vm.

* Access it by using terminal or command line.
 
## Steps to Install Nginx in vm

* First update  sudo apt-get update

* Install Nginx using 

```
sudo apt-get install nginx
```

* Then go to 

``` 
cd /var/www/html/ 
```

* Go to index.html page you can edit Nginx home page 

```
sudo vi index.nginx-debian.html
```

* Restart Nginx 

```
sudo systemctl restart nginx
```

* Test it in browser with private ip and we able see Ngiinx home page.

## Creation A record in Dnszone

* First create a Dns zone in Azure Portal.

* Then add type "A" record in Dns zone with Public IP.

## Configure Nginx Configuration file

* Go to configuration file 

```
cd /etc/nginx/
```

* Go to conf file and add servername  and close it 

```
sudo vi nginx.conf
```

* Then merge file using 

```
sudo ln -s /etc/nginx/sites-available/default /etc/nginx/sites-enabled/default
```

* Test nginx 

```
sudo nginx -t
```

* Test dns record

```
dig nginx.gettruepower.net
```

* Access the Dns record on webpage.

* But it is not secured.

## Installing letsencrypt and config it with nginx to use ssl

* First check snap version 

```
snap version
```

* Install snap  

```
apt policy snapd
```

* Ensure snap is update 

```
sudo snap install core; sudo snap refresh core
```

* Delete previously installed certbot 

```
sudo apt-get remove certbot
```

* Now install latest Certbot 

```
sudo snap install --classic certbot
```

```sudo ln -s /snap/bin/certbot  /usr/b
in/certbot
```

* Check whether certbot is install or not 

```
sudo certbot --version
```

* Setup certbot and give email address  

```
sudo certbot --nginx
```

```
sudo certbot renew --dry-run
```

* Using Dns record you can able access securely.

## For reference use below link 


* https://www.youtube.com/watch?v=R5d-hN9UtpU

