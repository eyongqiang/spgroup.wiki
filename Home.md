# Welcome to the spgroup wiki!

This project is to demo how to use spring boot, mvc to build RESTful API which exchange message via JSON.

**Quick Start**
`mvn spring-boot:run` or
`mvn package`
`java -jar target/spgroup.jar`

**Entry Point Path**

* /api/people/befriend - POST
* /api/people/{email} - GET
* /api/people/common/friend/{email1}/{email2}	- GET
* /api/subscribe - POST
* /api/block - POST
* /api/send - POST

E.g.
http://localhost:8080/api/people/befriend

{\"friends\":[\"andy@example.com\",\"john@example.com\"]}