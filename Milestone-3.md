# Incremental Construction

Milestone 3 and Milestone 4 Goals for Microservices

### Login/Register Microservice
* Sprint for Milestone 3:

Focus on enhancing security during the registration process. Implement a method where passwords are not single-hashed by the user, but rather processed through a more secure, internally managed hashing mechanism. This step will significantly improve the security of user credentials.

* Sprint for Milestone 4:

The goal is to refine the user identification process. Require that the username is in an email format. This change will standardize the login process and potentially enhance the security and manageability of user accounts.

### Triage Microservice

Sprint for Milestone 3:

* The primary objective is to establish secure and seamless session continuity. Implement token validation received from the Login/Register microservice. This validation ensures that users can verify their identity and continue their session without interruption.

Sprint for Milestone 4:

* The focus will shift to personalizing user interaction. Based on the triage diagnosis, customize the ER message to make the communication more relevant and informative. This customization will enable more targeted and effective responses.

### Notification Microservice

* Sprint for Milestone 3:

Set up an SMTP server and enable the microservice to send email notifications to users. This step is foundational, ensuring that the basic functionality of sending out emails is in place and operational.

* Sprint for Milestone 4:

Enhance the email service to receive data from the Triage microservice. This integration will allow the email content to be tailored to specific user needs, making the notifications more personalized and relevant.

The triage microservice is on track as per the goals set by the end of milestone 3 and there are no adjustments for milestone 4. 

# Architectural Tactics
Graceful Degradation <br>
Exception Handling / Sanity Check / Exception Detection <br>
Logging / Retry : Notification Microservice<br>

### Login/Register Microservice
This microservice uses graceful degradation to maintain high availability. The microservice runs in three separate AWS Lambdas which allows for automatic scaling based on usage load. As a result, if the Login endpoint goes down, it will not bring down the Register or Validate endpoints with it. The two points of failure are the account database and token database. If those go down then the endpoints fundamentally cannot work.

### Notification Microservice
This tactic is manifested in our design through our dockerization of our microservice. In this dockerfile we added the ability to restart on failure. This allows for more resilience and availability for our microservice. Our quality attributes will have been met when we can intentionally stop the microservice and it will restart on its own.

### Triage Microservice
The Triage microservice attempts to implement two different availability tactics through exception detection and a heartbeat function. Exception detection is added through the a function that checks the validity of the form data to ensure all attributes are present. This prevents invalid form data from passing through the initial front end check and being passed onto the triage function. This can easily be tested by providing invalid form data with missing attributes and data to see if the exception is detected.

The heart beat function Azure lets us configure a function we can periodically ping in certain intervals to make sure our current instance is running correctly. If the ping does not pass the check, the instance is temporary removed from the load balancer until it can restart successfully. Below is an image of the basic set up and the code can be find within a repository.

![Healthy Instances](https://github.com/uvic-teach/project-m1-team14/blob/main/images/triaging/healthinstances.png)
![heart beat configuration](https://github.com/uvic-teach/project-m1-team14/blob/main/images/triaging/heartbeat.png)

## Checklist

### Allocation of Responsibility

The Login/Register and the Triage Microservices need to be available as much as possible as they are required for the user to be recommended to the ER or anywhere else. The notification system does not need to be as highly available. The Login/Register and Triage microservices are implemented using cloud service providers which allows for automatic error detection in some cases, otherwise for all microservices it is up to the assigned group members. Error prevention and repair is fully up to the group members to decide amongst themselves.

### Coordination Model
Who coordinates work under faulty conditions?

Who coordinates repairs / reintroductions?

The responsibility of repairs and work under faulty conditions depends on the microservice and their respective teams. While the issues may be isolated to a sigle microservice, the effected team will always relay any issues / bugs / repairs to the entire development team in case of any possible bugs it may cause for other microservices that have dependencies.

### Data Model
What data needs to be available (highly?) ?
What failures may be thrown from data unavailability / incorrectness?
Can faulty data be ignored, cached, recovered ... ?

User data, triage results, login credentials should be always available/or for the most time. High availability and accuracy are essential. Ignoring any faulty behaviour is not advisable and should be rectified on the earliest.

### Mapping among elements
Which artifacts may produce faults?
How can they be reconfigured? and how quickly?

Faulty behavior could be showcased by API's and microservices, database, or the user interface. These should be monitored on a regular basis to deal with any faults in the most efficient manner. Some reconfiguration strategies should be planned in advance for quick and flexible response and damage control. Regular training of team members on fault management and resolution would also be beneficial in the long term. 

### Resource Management
What resources need to be available(highly?)?
Can we predict unavailability?

The key resources would be server uptime, API's functionality, database integrity, and network connectivity. Our microservices are sort of inter dependent on each other, for example, the triage microservice depends on the login/register microservice to validate the user login and then produce the triage results. Similarly the email notification MS is also dependant on the login/register MS. 
Regular monitoring and historical data analysis could be implemented to best predict the unavailability/downtime of the system or one of the microservices. Predictive maintenance should be implemented where applicable and feasible. 

### Choice of Technology

The choice of technologies used was fully up to the implementing group members. In the case of the notification microservice the choice of docker and python for the microservice was for ease of implementation and ease of deployment. As the microservice is for notifications, the performance is not as important. The triage microservice decided to use Python for the ease of use with Azure as the cloud service as it came with many beneficial monitoring functions.

# Design Patterns

## Login/Register Microservice
The Login/Register microservice uses the proxy design pattern. This allows us to control and limit access to the database. This pattern was selected for its double-benefit of tight security and AWS' autoscaling features. The accounts database does not allow itself to be written to or read from by anything except the API request handler Lambda functions. Account records can only be added to the database if the pre-requisite requirements have been confirmed by the proxy.

## Triage Microservice
For the Triage Microservice, we decided it would be best to implement the **chain of responsibility** design pattern. This makes the most sense as we preform multiple validity checks on the form data as well as user token before preforming the actual triage. When the API receives a POST request, the primary handler is first called. This request is then passed onto a validate token and form function. If both checks are passed and the data meets the standard of the triaging function, the form input is triaged and the diagnosis is returned.

## Notification Microservice
Our microservice uses the Singleton design pattern. It allows us to not need to deal with priority or scheduling that comes with something like chain of responsibility. In a real world scenario with a larger user base singleton would not work very well, but with a small user base or our current scenario singleton can serve users just fine. An upside that we do have using singleton is we will never have to deal with multiple notifications being sent accidentally, and bad actors using this maliciously as we only have the one service able to process requests.

# State Models

The account-handling microservice controls the state of user accounts and their active authentication tokens. It has two databases: the accounts database and the tokens database. The accounts database is the authority on who is a registered user on the platform while the tokens database is the authority on existing session tokens, their associated username, and their expiration time. When a user registers, the microservice creates a record for them in the accounts database and a new token in the tokens database, returning the token to them. When the user logs in, the microservice verifies that their credentials are correct and if so creates a new token for them in the tokens database, again returning this new token to the user. The user can then pass this token to other microservices in the Triage system who can communicate directly with the validate endpoint to ensure that the token is valid and not expired.
![Login/register/validate state diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/galactis_state_diagram.png)

## Triage State Model

The notification stateful behavior shown in the diagram below is the process of the triage microservice. The user begins by entering the details in the input form. Then the system checks if the input is valid, if not, then the system throws an error message and asks the user to re-enter the form with valid details/format. After the form is validated, the systems checks for the validity of the user through a validation token. If the user is valid, then the system returns the triage result and terminates the process. Otherwise, the system throws an invalid user error and terminates the process. 

![Triage state diagram](https://github.com/uvic-teach/project-m1-team14/assets/73180294/fdcaa4d3-5af3-4325-8144-afd61ee76386)


## Notification State Model

The notification stateful behavior shown in the diagram below is the process of the user requesting an email notification. The diagram starts with the request for a notification being received after which we send a request to the login service's validate endpoint to check the user is who they say they are. If we received 200 the user gets sent the notification otherwise, they do not.

![notification state diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/notifstatediagram.png)

# Activity Model

The behavior that we are modeling here is the process of the user logging in / registering, then reporting their symptoms and following the next provided steps. Rather than model just one specific process of reporting symptoms and being send to the ER for instance, we instead decided to model all possible options based on the users symptoms. Our diagrams shows the user trying to login, with incorrect credentials they are sent back and prompted again or registering for the service. Then they can report their symptoms, at the same time the service is finding the wait time at the closest ER in case service is needed there. Then the users is told their next steps and can logout then proceed to follow the instructions.

![activity diagram / swim lane diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/milestone3activitydiagram.png)

# Contribution
Our team has also decided to use GitHub Issues to help allocate tasks and keep documentation of who is doing what. For example, each team has a sprint issue where their respective team members can comment about their progress.
| Name                 | V#         | Contribution                                                    |
|----------------------|------------|-----------------------------------------------------------------|
| Aman Palod           | V00968304  | Incremental Construction, Triage state model, availability tactics, wiki contributions and assistance where needed |
| Brennan McMicking    | V00939944  |  |
| Payne Jones          | V00941757  | Creation of notif state model, activity diagram, wiki contributions and assistance where needed|
| Andrew Hu            | V00966409  | Implementation of code and testing of Triage MS Sprint #1, implementation & full documentation of two availability tactics and design pattern |
| Kyle Stang           | V00935810  |  |