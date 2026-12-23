The Spring Boot project using both MVC and REST controllers. Themeleaf templates are used for Admin and Doctor dashboards, while REST API server all other moduls.
The application interacts with two databases: MySQL and Mongodb. MySQL is used to store structured data like patient, doctor, appointment and administrtion. 
MongoDB is used for unstructured data like prescriptions.
All controllers route requests through a common service layer, which in turn delegates to the appropriate repositories. 
MySQL uses JPA entities while MongoDB uses document models.

1. User accesses the Dashboard or appointment pages.
2. The request is forwarded to the appropreciated Thymeleaf or Rest controller.
3. The controller calls the service layer.
