Once you have an entity manager, you can retrieve an object by its primary key. To do that you use entity manager's find method. The find method takes two parameters. The first parameter specifies the class of the entity you want to find. The second parameter specifies a value for the primary key.   
If the find method finds an entity, it returns the entity. Otherwise, it return null.
Here, JPA automatically converts the result set to the correct type of object.   
When you are done with entity manager you need to close it. If you don't, you may end up with a resource leak.   
Find method can  throw IllegalArgumentException at runtime if the first parameter is not an entity, or if the second parameter doesn't specify the correct type for the primary key.   
This code closes the entity mananger, even if the find method throws an exception:   
```java   
public class CustomerDB {
	public static Customer getCustomerById(long customerId) {
		EntityManager em = DBUtil.getEmFactory().createEntityManager();
		try {
			Customer customer = em.find(Customer.class, customerId);
			return customer;
		}
		finally{
			em.close();
		}
	}
}   
```


