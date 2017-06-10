CustomersServlet is mapped to url-pattern /customers (see web.xml).   

*index.jsp*   
Show all customers---> doGet(), /customers, action = null   
Add new customer---> doGet(), /customers?action=display_empty_customer   

*customer.jsp*   
Join Now (submit dugme)---> doPost(),  /customers, action=add_customer   

*action = display_customers*
Default action, if action = null action becomes display_customers.   
All customers are read from the database, set as request attribute customers. Request is forwarded to index.jsp.   

*action = display_empty_customer*   
Empty customer is created and set as session attribute customer. Request is forwarded to customer.jsp which shows empty form for entering data about new customer.   

*action = add_customer*   
Data from the form (customer.jsp) are read and new Customer object is filled with that data. Data from the object is inserted into the database if customer passes validation. Validation passes if new customer's email doesn't already exist in the database. If email exists message is sent and customer is not inserted into the database. Otherwise customer is inserted and thank you message is sent.  
All customers are read from the database, set as request attribute customers. Request is forwarded to index.jsp.   

*action = display_customer*   

*action = update_customer*    

*action = delete_customer*   


*customer_for_update.jsp*   
Update (submit dugme)---> doPost(),  /customers, action=update_customer   
   





