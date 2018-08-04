# Installation (for Debian-based systems)

## Dependencies to run Clio

* Python3
* MySQL or PostgreSQL or SQLite3

```
# To install Sqlite3
$ sudo apt-get install sqlite3

# To install MySQL
$ sudo apt-get install mysql-server

# To install PostgreSQL
$ sudo apt-get install postgresql postgresql-contrib
```
### Steps

Make sure you have the dependencies mentioned above before proceeding further.

* **Step 0** - Clone the Clio repository and `cd` into the directory
```
$ git clone https://github.com/eellak/clio.git
$ cd clio/src/
```

* **Step 1** - Install python3 requirements. You need to be present in the root of the project.
```
$ sudo -H pip3 install -r requirements.txt
```
Hint : You may need to upgrade your pip version and install the following packages if you encounter errors while installing the requirements.

* **Step 2** - Create the database. For this you might have to open the the database shell.
```
# Sqlite3
# SQLALCHEMY_DATABASE_URI = 'sqlite:///clio.sqlite3' 


# MySQL
$ sudo mysql -u username -p
mysql> CREATE DATABASE clio;
mysql> exit
# SQLALCHEMY_DATABASE_URI = 'mysql://username:password@localhost/clio'


# PostgreSQL
$ psql
user=> CREATE DATABASE clio;
user=> \q
# SQLALCHEMY_DATABASE_URI = 'postgresql://username:password@localhost/clio'
```
Update the `SQLALCHEMY_DATABASE_URI` in `config.py`

* **Step 3** - LDAP Installation and Configuration

Please follow [this](https://www.techrepublic.com/article/how-to-install-openldap-and-phpldapadmin-on-ubuntu-16-04/) guide to install OpenLDAP and phpLDAPadmin. On successful installation of LDAP, update the LDAP credentials (like `LDAP_BASE_DN`, `LDAP_USERNAME`, `LDAP_PASSWORD` and `GROUP_NAME`) in `config.py`.

* **Step 4** - Create the tables.
```
$ python3 manage.py db init
$ python3 manage.py db migrate
$ python3 manage.py db upgrade
```

* **Step 5** - Start the application along with the needed services.
```
# To run
$ python3 app.py
```

* **Step 6** - Go to `localhost:5000` in your web browser to see the application live.