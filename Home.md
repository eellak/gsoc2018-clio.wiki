# Welcome to the gsoc2018-clio wiki!

## Mission

GFOSS – Open Technologies Alliance is a platform for Open Standards, Free Software, Open Content, Open Data & Open Hardware in Greece. The major Greek Universities and Research Centers participate in GFOSS – Open Technologies Alliance, while leading members of the Greek community of developers play a key role in the implementation of our policies. Through our initiatives we aspire to contribute to coordinating the efforts of groups of volunteers, enabling them to form the backbone of Greek FOSS development and implementation.

## Clio Documentation

* **Overview** : clio is a for maintaining software component information. It is the backronym for the system of maintaining Components, Licenses, IP and Other information.

* **Task/Target**
1. The Flask application / server has to be setup with the associated database. Thus providing support to creation and modification of components, licenses and products.
2. The work should be modelled in such a way that the UI would be composed of tables and features such as filters could be applied on the data.
3. Setting up of LDAP authentication system for accounts and permissions.

* **Timeline**

[https://github.com/eellak/gsoc2018-clio/projects](https://github.com/eellak/gsoc2018-clio/projects)

1. *Solution Strategy to supplement the timeline :*
    * Our First Priority must be to discuss and work on the database schema.
    * Setup the flask server as the core backend and implement the finalized database schema.
    * Work upon the front end : UI will primarily be composed of tables and filters.
    * Setup LDAP authentication for accounts and permission.
2. *To summarize :*
    * **Phase 1 Evaluation** : Complete model creation, Complete create and update feature of components on the Flask server, Update the UI of the application.
    * **Phase 2 Evaluation** : Complete create and update feature of both licenses and products on the Flask server, Update the UI of the application.
    * **Final Submission** : Complete LDAP authentication, Document all work done, Submit final code.

* **Backend framework / Tools** : Python, Flask, Flask-SQLAlchemy (ORM), LDAP
* **Database** : MySQL
* **Front end tools** : HTML, CSS, JavaScript