# Welcome to the JPA-EclipseLink wiki!   
JPA (Java Persistence API) is an object-relational mapping specification that makes it easier to convert between objects and relational tables in database.
JPA can automatically:
* create database tables based on relationship between business objects
* convert between objects and rows in rel. database
* perform joins to satisfy relationships between objects   
Full Java EE servers provide their own implementation of JPA (Glassfish uses TopLink, WildFly uses Hibernate).
When you use Tomcat, you choose the JPA implementation. This example uses EclipseLink.   
## Entities and the entity manager
Entities are business objects. They are managed by entity manager.   
In a full Java EE server, the server provides a built-in entity manager, automatic transaction rollbacks are provided.
Using JPA outside of a full Java EE server, such as Tomcat or a desktop applicaton, requires creation of your own entity managers.   
## JPA configuration
You need to add:   
* JDBC driver   
* JPA library   
* persistence unit
### Persistence unit configuration
*Persistence unit* tells JPA how to connect to a database. You use file named *persistence.xml* to configure a persistence unit.   
Elements   
* persistence-unit has attributes:   
name - use this name in the source code to get an entity manager for the persistence unit  
transaction-type: specifies how the application works with entity managers. RESOURCE_LOCAL specifies that you will create and manage the entity managers yourself.   
* provider: specifies the full class name of JPA PersistenceProvider class.   
* exclude-unlisted classes: a false value specifies that JPA uses all classes annotated as entities. Otherwise, you have to list each class you want JPA to use as an entity.   
* property elements which configure the various JDBC connection parameters   
javax.persistence.schema-generation.database.action tells JPA what to do when application starts and encounters entities that don't already have corresponding tables in the database. Value of create tells JPA to create tables for the entities, as well as any tables necessary to create relationships between tables.   

Read more:   
### [JPA entities](https://github.com/uranka/JPA-EclipseLink/wiki/JPA-entities)   
### [Entity manager](https://github.com/uranka/JPA-EclipseLink/wiki/Entity-manager)   
### [Finding an entity](https://github.com/uranka/JPA-EclipseLink/wiki/Finding-an-entity)   
### [Persisting an entity](https://github.com/uranka/JPA-EclipseLink/wiki/Persisting-an-entity)
### [How CustomersServlet works?](https://github.com/uranka/JPA-EclipseLink/wiki/How-CustomersServlet-works%3F)
