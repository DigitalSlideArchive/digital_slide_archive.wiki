This simple tutorial will guide you through setting up Nginx subdomains and proxy pass. The examples here are used for the digitalslidearchive.emory.edu.

Uninstall Apache web server if installed so we can install Nginx. It is possible for both Apache and Nginx to co-exist but that is outside the scope of this tutorial.

    sudo apt-get remove apache2

Install Nginx

    sudo apt-get install nginx

The nginx configurations are located in `/etc/nginx/` under which you will find `sites-available` and `sites-enabled`
