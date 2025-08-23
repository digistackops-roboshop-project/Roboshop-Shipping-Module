When you open our Website ==> when you click on "CART" ===> Select the "countries and Region" it will List the Countries  by Connecting Shipping Module"

So HERE in Frontend we need to Redirect our Traffic from "Frontend" to "SHIPPING" Micro service 

Create Nginx Reverse Proxy Configuration.
```
vim /etc/nginx/nginx.conf
```
Add the following content

```
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log notice;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile            on;
    tcp_nopush          on;
    keepalive_timeout   65;
    types_hash_max_size 4096;

    include             /etc/nginx/mime.types;
    default_type        application/octet-stream;

    include /etc/nginx/conf.d/*.conf;

    server {
        listen       80;
        listen       [::]:80;
        server_name  _;
        root         /usr/share/nginx/html;

        include /etc/nginx/default.d/*.conf;

        error_page 404 /404.html;
        location = /404.html {
        }

        error_page 500 502 503 504 /50x.html;
        location = /50x.html {
        }

        location /images/ {
          expires 5s;
          root   /usr/share/nginx/html;
          try_files $uri /images/placeholder.jpg;
        }
        location /api/catalogue/ { proxy_pass http://<catalogue-IP or DNS>:8080/; }
        location /api/user/ { proxy_pass http://localhost:8080/; }
        location /api/cart/ { proxy_pass http://localhost:8080/; }
        location /api/shipping/ { proxy_pass http://localhost:8080/; }
        location /health {
          stub_status on;
          access_log off;
        }

    }
}
```

Restart Your Nginx
```
sudo systemctl restart nginx
```


# Test our Application Showing Product List or Not

When you Select "Countries & Regions" in Frontend ===> The Traffic will redirect to SHIPPING using Above Configuration 		
			
SHIPPING will calculate the Value of the Product based on Country selected by USER

<img width="951" height="394" alt="image" src="https://github.com/user-attachments/assets/d8e4d436-7685-49fe-88a4-d1ecb32b07ad" />

