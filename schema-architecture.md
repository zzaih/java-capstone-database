The Spring Boot project using both MVC and REST controllers. Themeleaf templates are used for Admin and Doctor dashboards, while REST API server all other moduls.
The application interacts with two databases: MySQL and Mongodb. MySQL is used to store structured data like patient, doctor, appointment and administrtion. 
MongoDB is used for unstructured data like prescriptions.
All controllers route requests through a common service layer, which in turn delegates to the appropriate repositories. 
MySQL uses JPA entities while MongoDB uses document models.

1. User accesses the Dashboard or appointment pages.
2. The request is forwarded to the appropreciated Thymeleaf or Rest controller.
3. The controller calls the service layer.
4. The service layer delivers to the reqest to the data base manegement to fetch information from the database.
5. The data is via JPA converted back to java, the response is returned to the dashboard.
6. The request of a patient is forwarded to a manager of MongoDB to fetch prescriptions.
7. The prescription is returned to the patient via REST API
