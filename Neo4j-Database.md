
***
**What is Neo4j**

Neo4j is a NoSQL database. 

It is highly scalable and schema-free.

It's world most popular graph database management system.

Neo4j was developed by Neo technology and called an ACID-compliant transactional database with native graph storage and processing.

Neo4j is implemented in Java language and it can be accessed by other language using Cypher Query Language (CQL) through a transactional HTTP endpoint.

**What is Graph database**

A graph database is a database which is used to model the data in the form of graph. It store any kind of data using:

_Nodes_

_Relationships_

_Properties_

In order to start with Neo4j, first we must download it. 
You can download it from the link below:

> **https://neo4j.com/download/**

You can download Neo4j from the url above and it is worked on all the operating systems.

**If you are particularly working UBUNTU operating system then these are the steps you need to follow:**

1. Before we install neo4j you have to firstly check java is installed in your system using below command.
> _java -showversion_

2.If java is not installed in your system then install java using below command.

> _sudo add-apt-repository ppa:webupd8team /java // we need to run this command for install java._

> _sudo apt-get update // using this command all dependency will be updated_

> _sudo apt-get install oracle-java8-installer // now using this command java will be installed_

3. After installing java please update all packages using below command.

> _sudo apt-get update // using this command all dependency will be updated_

4. After installing java now we will start the installation process for neo4j. 

5. To get started with Installation of neo4j follow this commands.

> _1) wget -O - https://debian.neo4j.org/neotechnology.gpg.key | sudo apt-key add -_

> _2) echo 'deb http://debian.neo4j.org/repo stable/' >/tmp/neo4j.list_

> _3) sudo mv /tmp/neo4j.list /etc/apt/sources.list.d_

> _4) sudo apt-get update // using this command all dependency will be updated_

**Now we install neo4j using**

1. To install community edition: 

> _sudo apt-get install neo4j=3.1.4_

2. To install enterprise edition:

> _ sudo apt-get install neo4j-enterprise_

6. After completing installation process restart your neo4j service using below command.

> _sudo service neo4j restart_

7. Now access neo4j using below URL

> **http://localhost:7474/browser/**


 