[[https://github.com/magfurulabeer/ga-reddit-api-microservices/blob/assets/retro.jpg]]

1. <a href="#success">Successes</a>
1. <a href="#challenge">Challenges</a>
1. <a href="#lesson">Lessons Learned</a>

<a name="success" />

## Successes

### Pair Programming
> Our decision to focus highly on pair programming paid off dividends. We hit the ground running and managed to knock out 5-6 days worth of work in the first 3 days.

### Easy Deployment
> Deployment was quick work for us. It took a few hours. We opted not to use Docker which removed a significant portion of the complexity. It also took out the middle man and allowed PCF to autoconfigure its services which had a lot of the code working right out of the box.

### Two Types of Interservice Communications
> We managed to get Interservice Communications working with both Feign and RabbitMQ.

### Surprising Development Speed
> Despite Flu Season and missing many opportunities to work, we managed to push out features quickly.

### Automatically Build Logs
<a name="challenge" />

## Challenges

### Docker Memory Issues
>One of the biggest blockers we've dealt with was the application working on one machine but not the other. On the problem machine, there would always be a missing microservice. We had originally misdiagnosed this error and assumed that there was something wrong with the Posts Microservice since on the first day, that was the one that wouldn't be up when we ran docker-compose up. We worked around this by exclusively pair programming as we had no other choice. We later found out that it was a docker configuration issue where 4GiB of memory wasn't enough. After increasing it to 8GiB, it worked as expected.

### Frontend Nuances
>During the frontend integration, we realized that the frontend was expecting the Post and Comment JSON response to include a user property and a nested username property. This didn't match up with our Post and Comment models which directly had a username property. We solved this issue by creating a custom serializer with Jackson which would return the JSON in the format the frontend expected.

### Docker Local Troubles
>Another issue we had on the last day was during our attempt at deployment. For some reason, we weren't able to build our applications with mvn clean package. We had checked with other groups and it seemed to be an issue specific to us. We eventually managed to build them by executing the commands directly in the docker container instances using docker exec instance_name mvn clean package which worked exactly as desired.

### More Docker Memory Issues
>The last issue we had during Project 3 had to do with not being able to deploy our backend to Pivotal Cloud Foundry using a root-level manifest file. After lots of troubleshooting, we realized that it was an OOM issue and increasing the memory in Docker fixed it. This is what helped us solve one of the issues above as well. The interesting thing is when we ran a command to inspect what was going on, it specifically said it was not an OOM exception.

### Messy Subrepos
>When we set up Jenkins, we set up additional repos for each microservice. This led to lots of janky behavior where one of us might have pushed the monorepo but not the child repo or vice versa. Cloning the monorepo doesn't guarantee having the latest code anymore.

### ELK Machine Specific
>ELK only worked on one of our machines so we had to divvy up the tasks accordingly.

### Integration Testing RabbitMQ
>We had a lot of trouble figuring out how to test RabbitMQ. Our first approach was to emulate how we tested our databases using the H2 Embedded Database. We found an EmbeddedRabbitMQ Maven dependency which seemed promising but it had many issues including inconsistent connections and just plain not working. We found another embedded dependency but it had no documentation and the closest thing to an example seemed extremely complex and superfluous for our task.
> 
> 
>We finally ended with using QPid to act as a dummy broker in place of RabbitMQ. It worked but it required us to add Logback as a dependency. Logback, however, prevented us from running our application. We had already spent over a day and a half attempting to get this integration test working but we prioritized our application running so we scrapped the test and its dependencies completely.

### Flu Season
> Having a sick member means less work done over the weekend, skipped days, and overall less productivity. 

<a name="lesson" />

## Lessons Learned

### The Importance of Using The Right Dependency
> We've had trouble with this multiple times where a dependency in our Pom.xml wasn't compatible with another or would break the app entirely. By the end of the project, we've become more cautious when adding new dependencies.