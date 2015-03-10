###Apache

enable vhost module

`LoadModule vhost_alias_module libexec/apache2/mod_vhost_alias.so`

```
<VirtualHost *:80>
    ServerName  simplewiki.dev # Your domain
    ServerAlias  www.simplewiki.dev
    DocumentRoot "/Users/jsxqf/sites/SimpleWiki" # Your folder
    <Directory "/Users/jsxqf/sites/SimpleWiki">
        Options Indexes FollowSymLinks Includes
        AllowOverride      All
        Order              allow,deny  
        Allow              from all
    </Directory>
</VirtualHost>
```

###Nginx

```
 server {
        listen 80;
        server_name simplewiki.dev www.simplewiki.dev;
        root /vagrant/web/simplewiki.dev;

        include /etc/nginx/default.d/*.conf;

        location / {
                index index.php index.html;
                try_files $uri $uri/ /index.php?$args;
        }

        location ~\.php$ {
                include /etc/nginx/fastcgi_params;
                fastcgi_index index.php;
                fastcgi_pass 127.0.0.1:9000;
                fastcgi_param SCRIPT_FILENAME /vagrant/web/simplewiki.dev$fastcgi_script_name;
        }
    }
```
