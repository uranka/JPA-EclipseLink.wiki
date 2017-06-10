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



