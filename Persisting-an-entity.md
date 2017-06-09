Persisting an entity is the operation of taking a transient entity, or one that does not yet have any persistent representation in the database, and storing its state so that it can be retrieved later.   
Calling persist() method of entity manager is all that is required to initiate entity being persisted in the database. If the entity manager encounters problem doing this, it will throw (at the runtime) an unchecked PersistenceException, which will get propagated up to the caller.   
```java
em.persist(customer);
```   
If you aren't using Java EE server, you need to code database operations within a *transaction*. Then, if the transaction is successful, you can commit the changes to the database. If the transaction isn't successful, you can roll back any changes.   

