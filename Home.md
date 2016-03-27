#Open parliament API wiki

[Project website](http://147.91.128.71:9090/parlament)  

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
 
You should have basic knowledge of Java programming language, REST technology, Relational databases.

###Downloading the data

You can download MySQL database HERE. It is a large database (over 400MB). Please, import this database, set your username and password.

For example, you can use [WAMP server](http://www.wampserver.com/en/)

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
Default template of config.json file is located at `src/main/resources/config/`.

In created config.json file you should insert:

 - url of the database
 - username of the database user
 - password of the database user
 - pool size (maximum number of pooled connections - 10 is considered enough)
 - query limit (default number of results to return in one API call)
 - uri prefix (usually the api domain name)

Elastic configuration can be as it is. 

Next time you start the project, previously created `config.json` file will be used as the configuration file for this project.

###Elasticsearch configuration

First follow this [link](https://www.elastic.co/downloads/elasticsearch) and download elasticsearch. Our version is 2.1.0. and you must use this version with our project. Follow installation steps and run elastic.bat on your machine.

Check config file, using elastic should be TRUE.

####Indexing

Elasticsearch is used for faster searching of data by using indexes.Set up config file: indexDataOnStartup: true and run project to index whole database in elasticsearch cluster. When we run project, program first try to delete indexes if they exist in cluster, and then start to index all data. In this project we set up indexing speech, member, session and party data: first we put data in List from database and then we put data that we want to index in JSON format (in Elasticsearch there is a several ways for putting data in JSON format, and we used XContentBuilder from org.elasticsearch.common.xcontent.XContentBuilder package). When you indexed records from database you are able to search them using elastic. Elasticseach is independent and you can use url of elastic: localhost:9200/index_name/index_type/type_id or you can install elasticsearch plugins (for example: ElasticHQ ) for getting indexed data. If you want to research about elastic, you should start from [elasticsearch start guide](https://www.elastic.co/guide/index.html).

##API documentation

You can find detailed API documentation [HERE](http://147.91.128.71:9090/parlament/docs.html).

##How to contribute

For questions, suggestions and support, please contact Nikola at `nikola.milikic@fon.bg.ac.rs`.

###Issues

Report issues and suggest features and improvements on the [GitHub issue tracker](https://github.com/faculty-of-organizational-sciences/open-parliament-api/issues). Don't ask questions on the issue tracker - the mailing list is the right place for questions.

If you want to file a bug, please clone this repo and provide sufficient details to reproduce the issue. By starting fresh, with the latest code, we can ensure that the problem at hand isn't already fixed.

###Patches

Patches in any form are always welcome!

Best way to contribute to this project is to make a [GitHub pull request](https://help.github.com/articles/creating-a-pull-request/).

**Before submitting a patch or a pull request make sure that you are using the latest code.**

##Licence

The API and the data it provides access to are licenced under the [Creative Commons (BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/) that allows anyone to copy and redistribute the data in any format and transform and build upon the data for any purpose, even commercially!