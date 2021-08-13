
## Local Development
### Laradock
_nginx/sites/\<Site\>.conf_
```
server {

    listen 80;
    listen [::]:80;

    #listen 443;
    #listen [::]:443;

    server_name <SiteDomain>;

    #ssl on;
    #ssl_certificate /var/certs/node.com.co/cert.pem;
    #ssl_certificate_key /var/certs/node.com.co/privkey.pem;
    #ssl_protocols       SSLv3 TLSv1 TLSv1.1 TLSv1.2;
    #ssl_ciphers         HIGH:!aNULL:!MD5;


    location / {
        proxy_pass http://workspace:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_cache_bypass $http_upgrade;
    }

    location ~ /\.ht {
        deny all;
    }

    location /.well-known/acme-challenge/ {
        root /var/www/letsencrypt/;
        log_not_found off;
    }
}

```
**Note:** Make sure to point \<SiteDomain\> to 127.0.0.1 in your host file

Run `npm run build && sls offline --stage staging --noTimeout --host 0.0.0.0` inside the workspace shell

## Windows
In Windows 10 you might run into an error where on `npm run deploy-*` it will stop because of too many files opened. At the moment, it is not yet fixed.