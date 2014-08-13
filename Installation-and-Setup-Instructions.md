Following are step-wise installation instructions for setting up AdminUnit app.
**Note** : Applicable on linux distros (Tested on Ubuntu 13.04)

For all python package installation I've used pip. It can be installed by following command
```sudo apt-get install python-pip```

To Install Django:
```sudo pip install Django==1.6.5```

Also, there is a dependency for google-charts Django app for reporting feature. This can be installed by
```sudo pip install django-google-charts```

For Database, I've used PostgreSQL. To install postgreSQL perform the following steps. These have been adapted from [Irish Medina](https://github.com/Nerdylicious/)
```sudo apt-get install postgresql```
```sudo apt-get install python-psycopg2```
```sudo -u postgres psql```
```create role myuser with createrole createdb login password 'mypassword';```
```\q```
```sudo vim /etc/postgresql/x.x/main/pg_hba.conf```
7. Change the line `local all postgres peer` to `local all postgres md5`
8. Change the line `local all all peer` to `local all all md5`
9. sudo service postgresql restart
10. createdb -U myuser vms;

To setup AdminUnit 