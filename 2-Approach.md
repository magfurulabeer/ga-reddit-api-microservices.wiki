1. <a href="#planning">Planning</a>
1. <a href="#timeline">Timeline</a>

<a name="planning" />

## Planning
For the bulk of the work for this project, we used pair programming. Due to hardware differences, some tools performed differently on our respective computers. Because of this, we divided implementing monitoring and documentation between the two of us.

A large portion of the beginning of the project was devoted to design because the app involves many components and tools and we needed to ensure that they would all work together. Once the design was finalized, we implemented the broad structure of the application and ensured that we could consistently build the project with Docker. After this we worked on specific features, such as security and inter-service communication. 

In the last half of the project, we added DevOps tools to make working on the project more efficient. This includes automatically building the services on Jenkins when changes are made and automatically generating logs for each build.

<a name="timeline" />

## Timeline
* Day One: Create microservices for each component of the app
* Day Two: Dockerize services and configure containers
* Day Three: Implement inter-service communication with Feign
* Day Four: Set up authorization and authentication in the API Gateway
* Day Five: Connect API to front-end
* Day Six: Implement inter-service communication with RabbitMQ
* Day Seven: Add exception handling and validation constraints
* Days Eight and Nine: Set up Jenkins and Swagger/JavaDocs
* Days Ten and Eleven: Set up monitoring with ELK stack
* Days Twelve and Thirteen: Write unit and integration tests
* Days Fourteen and Fifteen: Add documentation and finalize code
