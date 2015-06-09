Welcome to the SchPark wiki! A Web Scheduler for Spark.

![](http://i.imgur.com/J6Z25cm.png)

![](http://i.imgur.com/w1Hsr9L.png)

#Installation example on Debian with apache:

### Requeriments
- Java 7 (Oracle)
- Spark
- Apache (and libapache2-mod-wsgi)
- Spark-Cassandra-Connector (https://github.com/datastax/spark-cassandra-connector)

###Install django (1.8)
    sudo apt-get install python-pip
    sudo pip install django
    sudo pip install django-cron

###Install SchPark
    git clone https://github.com/trencube/SchPark.git
    sudo mkdir /var/www/SchPark
    sudo cp -rf SchPark/* /var/www/SchPark/
    cd /var/www/SchPark/
    sudo python manage.py collectstatic
    sudo python manage.py syncdb
    sudo chown -R user:www-data /var/www/SchPark/
    sudo chmod -R 774 /var/www/SchPark/

    sudo apt-get install libapache2-mod-wsgi
    sudo a2enmod wsgi

    sudo nano /etc/apache2/sites-available/SchPark.conf
  

Add this content  

    <VirtualHost *:80>

        ServerName serverdomain.com
        WSGIScriptAlias / /var/www/SchPark/SchPark/wsgi.py

        Alias /static/ /var/www/SchPark/static/

        <Directory />
            Options FollowSymLinks
            AllowOverride None
            Order deny,allow
            Allow from all
        </Directory>

    </VirtualHost>


Enable site

    sudo a2ensite SchPark.conf
    sudo service apache2 restart

Add cron

    crontab -e  

Add line  

    * * * * * python /var/www/SchPark/manage.py runcrons > /dev/null 2>&1