This simple tutorial will guide you through setting up Nginx subdomains and proxy pass. The examples here are used for the digitalslidearchive.emory.edu.

Uninstall Apache web server if installed so we can install Nginx. It is possible for both Apache and Nginx to co-exist but that is outside the scope of this tutorial.

    sudo apt-get remove apache2

Install Nginx

    sudo apt-get install nginx

The nginx configurations are located in `/etc/nginx/` under which you will find `sites-available` and `sites-enabled`. `sites-available` contains the configurations for the available sites and `sites-enabled` contains symbolic links to sites in `sites-available`. 

We will leave the default configuration for nginx (`sites-available/default`) as is which looks like the follow

    server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        root /usr/share/nginx/html;
        index index.html index.htm;

        # Make site accessible from http://localhost/
        server_name localhost;

        location / {
            # First attempt to serve request as file, then
            # as directory, then fall back to displaying a 404.
            try_files $uri $uri/ =404;
            # Uncomment to enable naxsi on this location
            # include /etc/nginx/naxsi.rules
        }
    }

To create a subdomain, let us say adrc.digitalslidearchive.emory.edu we will create a new configuration file in `sites-available` and we will call it `adrc`.

    server {
        listen 80;
        #listen [::]:80 default_server ipv6only=on;

        root /usr/share/nginx/html/adrc;
        index index.html index.htm;

        # Make site accessible from http://localhost/
        server_name adrc.digitalslidearchive.emory.edu;

        location / {
            # proxy_pass http://127.0.0.1:8000/;
        }
    }
 
The configurations above there are three lines we need to pay attention to:

`server_name adrc.digitalslidearchive.emory.edu;` this specifies the subdomain URL.

`proxy_pass http://127.0.0.1:8000/;` this is optional and uncomment it if you want to pass the requests to a specific domain or port. If you can to use port 8080, then change port 8000 to 8080, etc.

`root /usr/share/nginx/html/adrc;` if you do not specify a proxy pass, then you should specify a root directory for the subdomain. In here we created `adrc` directory that corresponds to the `adrc` subdomain.

When done creating the subdomain configuration file, we need to create a symbolic link to it in `sites-enabled`

    sudo ln -s /etc/nginx/sites-available/adrc /etc/nginx/sites-enabled/adrc

Restart Ngnix

    sudo service restart nginx 
