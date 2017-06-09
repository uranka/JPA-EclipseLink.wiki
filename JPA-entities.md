A JPA entity is business class with annotations added to it.   

@Entity annotation before the class declaration tells JPA that this class is an entity that should be stored in a database.   
@Id annotation tells JPA that the following field is the primary key for the entity.   
@GeneratedValue tells JPA to generate values for primary keys. AUTO strategy allows JPA implementation to determine which strategy to use to generate primary keys.   

@Table(name="customers") overrides default table name which is the name of the class.   
@Column(name="first_name") overrides default column name which is the name of the field.   
