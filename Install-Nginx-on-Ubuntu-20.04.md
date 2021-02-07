
`sudo apt update && sudo apt upgrade -y`

So now that all is updated, we can install Nginx.

`sudo apt install nginx -y`

To check if it is running after install do:

`systemctl status nginx`

And it should say READY in green in the text.

Now let's configure Nginx

`sudo nano /etc/nginx/sites-available/default`

Here you will find the root folder for your website. Default it should be **root /var/www/html;**

And the port the webserver is listening on for visitors (**listen [::]:80 default_server;**)

Feel free to change this.






