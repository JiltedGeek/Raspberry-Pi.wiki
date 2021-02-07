
`sudo apt update && sudo apt upgrade -y`

So now that all is updated, we can install Nginx.

### Nginx

`sudo apt install nginx -y`

To check if it is running after install do:

`systemctl status nginx`

And it should say READY in green in the text.

Now let's configure Nginx

`sudo nano /etc/nginx/sites-available/default`

Here you will find the root folder for your website. Default it should be _**root /var/www/html;**_

And the port the webserver is listening on for visitors (_**listen [::]:80 default_server;**_)

Feel free to change this.

Now that the webserver is running, we are going to install the database on the same server.

### MariaDB & WordPress

`sudo apt install mariadb-server -y`

Some PHP stuff too.

`sudo apt install php-fpm php-mysql -y`

Now we need Wordpress. We are installing that into the its own folder that will be created during install. So step into the root Nginx folder first.

`cd /var/www`

Download the zipped install files

`sudo wget https://wordpress.org/latest.tar.gz`

Unzip them.

`sudo tar -xzvf latest.tar.gz`

Delete the zipped file, because we don't need that anymore.

`sudo rm latest.tar.gz`

And let's make the Nginx user the owner of that new installed Wordpress folder called _**wordpress**_

`sudo chown -R www-data:www-data wordpress/`

Now that is done, we need to tell Nginx that new visitors need to be routed to the wordpress folder. We will make a wordpress configuration file.

`cd /etc/nginx/sites-available/`

`sudo nano wordpress.conf`

Paste the following into that empty file we just created and save is

    upstream wp-php-handler {
            server unix:/var/run/php/php7.4-fpm.sock;
    }
    server {
            listen 80;
            server_name _;
            root /var/www/wordpress/;
            index index.php;
            location / {
                    try_files $uri $uri/ /index.php?$args;
            }
            location ~ \.php$ {
                    include snippets/fastcgi-php.conf;
                    fastcgi_pass wp-php-handler;
            }
    }

Be sure the the line in the code has the right version number for php (server unix:/var/run/php/php7.4-fpm.sock). To check type: `ls /var/run/php/ `

And also we will delete the default file. We don't need that anymore now that we have the worpdpress.conf file.

`sudo rm default`

Now to link the available sites to the enabled sites in Nginx we do the following.

`sudo ln -s /etc/nginx/sites-available/wordpress.conf /etc/nginx/sites-enabled/`

Oh and we need to clean up that default file in here aswell.

`sudo rm /etc/nginx/sites-enabled/default`

To enable all we have done we reload Nginx.

`sudo systemctl reload nginx`

If you browse to the server IP in your favorite webbrowser, you should see Wordpress. It is asking for database stuff. We are going to prepare that now.

We installed mariaDB and that is a MySQL flavour. So we can use this:

`sudo mysql`

You now are presented with an SQL prompt. And can give the next set of commands.

    create database wordpress default character set utf8 collate utf8_unicode_ci;

    create user 'WPadmin'@'localhost' identified by 'password';

    grant all privileges on wordpress.* TO 'username'@'localhost';

    flush privileges;

    exit

Be sure to change username and password to your own liking. Because MariaDB is installed on the same server we can leave localhost be.

Now go into the website and fill out the database info on the screen. Use the username and so on, you used to create the database in mySQL.

Submit. And install. And enter the name you want to gove your website and so on.

Now log on to the Wordpress site using the user and password you just created in Wordpress.

Your Wordpress website is available and ready to receive plug ins, themes, content.





















