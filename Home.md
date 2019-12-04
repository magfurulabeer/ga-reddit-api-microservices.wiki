[[https://github.com/magfurulabeer/ga-reddit-api-microservices/blob/assets/header.png]]

1. <a href="#what">What Is GA Reddit API Microservices?</a>
1. <a href="#requirement">What Are the Requirements for the Application?</a>
1. <a href="#where">Where to Start with this Wiki?</a>

<a name="what" />

## What Is GA Reddit API Microservices?

GA Reddit API Microservices is the Capstone project by Grant Kopplin and Magfurul Abeer for Cognizant Java Academy. While it is a Reddit-like web application, this repository only contains the backend API for it. There is a focus on DevOps with Docker, PWS, Jenkins, and the ELK stack.

<a name="requirements" />

## What Are the Requirements for the Application?

Taken directly from the specifications:

### Student Goal 

Add more complexity to the full-stack application built in Projects 1 and 3 by integrating email notifications to a user when another user comments on their post. Have the application fully tested.

### Summary

This project builds on the work students completed in Projects 1 and 3. Through this project, students will demonstrate their ability to implement messaging queues, incorporate unit tests with mocking, work with different databases, configure the build, and deploy their app on Pivotal. As with the other projects in this course, this will require proficiency in pair programming.

### Technical Requirements

Students' app must:

- Use the SQL database we covered in class.
- Be a complete product with multiple relationships and CRUD functionality for all three models.
- Validate user input and handle exceptions gracefully
- Have a messaging queue using RabbitMQ to send email notifications to a user if another user comments on their post OR for inter-service communication OR both.
- Be bootstrapped with Spring Boot.
- Be monitored using tools covered in class.
- Have mocked unit tests and integration tests incorporated with the build process using Jenkins.
- Have test coverage (SonarQube) greater than 80 percent.
- Have Swagger documentation of all the RESTful routes in their app.
- Stick with the KISS (keep it simple, stupid) principle.
- Be deployed on Pivotal Cloud Foundry.

### Necessary Deliverables

- User stories, documented in [Pivotal Tracker](https://www.pivotaltracker.com/), to show the work breakdown and project deliverables.
- A Git repository hosted on GitHub with a link to your hosted app.
- A `README.md` file with:
    - Explanations of the technologies used.
    - A couple of paragraphs about the general approach you took.
    - A link to your user stories — who your users are, what do they want, and why.
    - A link to your wireframes — sketches of major views or interfaces in your application.
    - A link to your system architecture
    - Descriptions of any unsolved problems or major hurdles you had to overcome.
    - Installation instructions for any dependencies.

<a name="where" />

## Where to Start with this Wiki?

It depends on what you'd like to learn about first:
* Check out [[1 Getting Started]] if you're trying to run the project
* See [[4 Tech Stack]] if you're curious about the underlying technologies
* Take a look at [[5 Design Decisions]] if you'd like to know how we architected the application