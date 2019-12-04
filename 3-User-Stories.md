1. <a href="#intro">Introduction</a>
1. <a href="#user">Users Epic</a>
1. <a href="#post">Posts Epic</a>
1. <a href="#comment">Comments Epic</a>
1. <a href="#exception">Exception Handling Epic</a>
1. <a href="#logging">Logging Epic</a>
1. <a href="#cicd">CI/CD Epic</a>
1. <a href="#rabbit">RabbitMQ Epic</a>


<a name="intro" />

## Introduction
We wrote and stored our user stories and epics in Pivotal Tracker. Our pivotal tracker project is at [here](https://www.pivotaltracker.com/n/projects/2416893).
<p />
We decided to separate stories into 7 epics. One epic for each microservice, one epic for each DevOps service, and one epic for any additional features (Exception Handling).

<a name="user" />

## Users Epic
| Title                                                                                                | URL                                                   |
|------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "Bonus: As a user, I want to view my profile so that I know it's accurate"                           | https://www.pivotaltracker.com/story/show/169656243 |
| "Bonus: As a user, I want to view all my comments so that I can review what I commented"             | https://www.pivotaltracker.com/story/show/169656228 |
| "Bonus: As a user, I want to view all my posts so that I can review what I posted"                   | https://www.pivotaltracker.com/story/show/169656222 |
| "As a user, I'd like to sign up so that I can create an account and make posts and comments"         | https://www.pivotaltracker.com/story/show/169656116 |
| "As a user, I'd like to login so that I can log in to my account and create more posts and comments" | https://www.pivotaltracker.com/story/show/169656148 |
| "As a user, I want to update my profile so that I can change my information"                         | https://www.pivotaltracker.com/story/show/169656186 |

<a name="post" />

## Posts Epic

| Title                                                                                                        | URL                                                   |
|--------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "As a user, I want to see all the posts so that I can read them"                                             | https://www.pivotaltracker.com/story/show/169656309 |
| "As a user, I want to be able to delete my post so that I can remove content that I no longer want to share" | https://www.pivotaltracker.com/story/show/169656302 |
| "As a user, I want to create a post so that I can share content"                                             | https://www.pivotaltracker.com/story/show/169656277 |
| "Bonus: As a user, I want to update my post so that I can fix any errors"                                    | https://www.pivotaltracker.com/story/show/169656330 |


<a name="comment" />

## Comments Epic

| Title                                                                                              | URL                                                   |
|----------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "Bonus: As a user, I want to be able to delete my comment that I no longer want to share"          | https://www.pivotaltracker.com/story/show/169656426 |
| "As a user, I want to be able to comment on a post so that I can share my thoughts on the subject" | https://www.pivotaltracker.com/story/show/169656406 |
| "As a user, I want to see all comments on a post so I can see others' thoughts on the subject"     | https://www.pivotaltracker.com/story/show/169656393 |

<a name="#exception" />

## Exception Handling Epic

| Title                                                                                                                                                                   | URL                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "As a developer, I want to receive uniform, easy to understand error messages when an invalid request is made in the posts microservice, so that I can debug issues"    | https://www.pivotaltracker.com/story/show/170087665 |
| "As a developer, I want to receive uniform, easy to understand error messages when an invalid request is made in the users microservice, so that I can debug issues"    | https://www.pivotaltracker.com/story/show/170087677 |
| "As a developer, I want to receive uniform, easy to understand error messages when an invalid request is made in the comments microservice, so that I can debug issues" | https://www.pivotaltracker.com/story/show/170087688 |

<a name="#logging" />

## Logging Epic

| Title                                                                                                                                       | URL                                                   |
|---------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "As a developer, I want to automatically produce logs when the application is built, so that I easily create a record of output"            | https://www.pivotaltracker.com/story/show/170087764 |
| "As a developer, I want to produce logs for each microservice using logstash, so that I can keep track of output for each build"            | https://www.pivotaltracker.com/story/show/170087798 |
| "As a developer, I want to view, search, and interact with logs via Kibana, so that I can look for error messages and keep track of output" | https://www.pivotaltracker.com/story/show/170087815 |


<a name="#cicd" />

## CI/CD Epic

| Title                                                                                                                                                | URL                                                   |
|------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "As a developer, I want to see test coverage for each microservice, so that I can confirm that new code has been tested"                             | https://www.pivotaltracker.com/story/show/170087732 |
| "As a developer, I want to automatically build my projects on Jenkins when changes are made, so that I can see if any services have issues"          | https://www.pivotaltracker.com/story/show/170087740 |
| "As a developer, I want to see how many tests have passed for each build and whether the build was successful, so that I can identify issues easily" | https://www.pivotaltracker.com/story/show/170087748 |


<a name="#rabbit" />

## RabbitMQ Epic

| Title                                                                                                                                                                                              | URL                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| "As a developer, I want to send the post id to the comments microservice via a messaging queue when a post is deleted, so that I can automatically delete comments associated with a deleted post" | https://www.pivotaltracker.com/story/show/170087718 |
