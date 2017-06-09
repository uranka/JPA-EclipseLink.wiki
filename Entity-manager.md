When you're using a full Java EE server, the server provides built-in entity managers for you.   
When you aren't using a full Java EE server, JPA provides a class named EntityManagerFactory that you can use to get entity managers.   
Entitity manager factories are thread safe.   
Entity managers are not thread safe, so you need to request a new entity manager for each method where you need to access one.   
Utility class to make it easy to get an EntityManagerFactory object for the specified persistence unit is DBUtil.    
```java
    public class DBUtil {
    private static final EntityManagerFactory emf =
            Persistence.createEntityManagerFactory("JPA-EclipseLink");
    
    public static EntityManagerFactory getEmFactory() {
        return emf;
    }
}   
```
To use it   
```java  
     EntityManager em = DBUtil.getEmFactory().createEntityManager();   
```  
Entity manager is used to create, read, or write an entity. When an entity manager obtains a reference to an entity, that object is said to be *managed* by the entity manager. The set of managed entity instances within an entity manager at any given time is called its *persistence context*.   
Entity managers are configured to be able to persist or manage specific types of objects, read and write to a given database, and be implemented by a particular *persistence provider*. It is the provider that supplies the backing implementation engine for the entire Java Persistence API.

    
 
