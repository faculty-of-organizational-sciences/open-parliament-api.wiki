#Open parliament API wiki

##Table of contents
 - [Overview](##Overview)
 - [Installation](##Installation)
     - [Prerequisites](###Prerequisites)
     - [Downloading the data](###Downloading the data)
     - [Starting the project](###Starting the project)

##Overview

**Open Parliament Data** is a project aiming at opening to the public data from the Parliament of the Republic of Serbia about its members, political parties, sessions and speeches.

In order to make the data from the Serbian Parliament available to the wider audience, we have created an API that can be utilized freely by everyone. This enables any programmer, data analyst, news reporter or any other interested party to easily access the data that was previously siloed in databases, documents and internal records of the Serbian Parliament.

##Installation

In this section, you will all of the information you need to install and use this project.

###Prerequisites

To be able to use this project, you will need to have installed:
 - [JAVA 1.8](http://www.java.com/en/)
 - [Apache Maven](https://maven.apache.org/)
 - [Apache Tomcat](http://tomcat.apache.org/) or any other Java application server.
 - [MySQL](https://www.mysql.com/)
 - [Elasticsearch](https://www.elastic.co/products/elasticsearch)
 
You should have basic knowledge ff Java programming language, REST technology, Relational databases.

###Downloading the data

You can download MySQL database HERE. It is a large database (over 400MB). Please, import this database, set your username and password.

For example, you can use [WAMP server](http://www.wampserver.com/en/).
[How to import database into WAMP server](http://stackoverflow.com/questions/26310424/importing-sql-file-into-a-database-using-wamp)

###Downloading the project

You can [clone](https://github.com/faculty-of-organizational-sciences/open-parliament-api.git) this project, or [download](https://github.com/faculty-of-organizational-sciences/open-parliament-api/archive/master.zip) the source code.

###Starting the project

Your MySQL server should be running and you should be able to access to database content.
Also, maven should download all dependencies for this project.

You should define *System variable* `OPEN_PARLIAMENT`. This location will be used to store configuration files. If `OPEN_PARLIAMENT` variable is not defined, `User home` variable will be used instead.

To start the project via command line, type:
    `mvn jetty:run`

Jetty server is configured in project's `pom.xml` file.

> You can use any other Java application server.

First starting of this project WILL FAIL. In this step, folder `.parlimanet` and `config.json` file in it are created at OPEN_PARLIAMENT location (if it's defined) or User home location.

In created config.json file you should insert:

 - url of the database
 - username of the database user
 - password of the database user
 - pool size (maximum number of pooled connections - 10 is considered enough)
 - query limit (default number of results to return in one API call)
 - uri prefix (usually the api domain name)

Elastic configuration can be as it is. 

Next time you start the project, previously created `config.json` file will be used as the configuration file for this project.


