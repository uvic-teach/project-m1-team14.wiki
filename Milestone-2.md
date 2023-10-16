## Description of the system

Emergency departments (ED) frequently suffer from overcrowding due to a mix of high demand and lack of sufficient resources. Budget cuts in the health care sector have also contributed to this issue. This problem could be addressed if the demand was managed by only admitting people who truly require the ED services, therefore cutting down on the wait time. 

Mister ED is a cutting edge electronic health record (EHR) triage system that helps to tackle this problem by providing informed guidance to patients. Mister ED doles out a preliminary diagnosis to users and guides them to the most appropriate course of action, based on the information fed to it by the user. Mister ED runs on the internet, and does not have an offline mode yet.

The patient begins by registering themselves in the records or logging into an existing account. Once the credentials match with the database records, the user is prompted with the home screen, where they can start entering their symptoms. Mister ED helps in decision making by helping patients discern whether a visit to the emergency department is vital or if an alternative course of action should be taken. Mister ED might recommend an escalation to an ED (depending on appointment availability in your area), prescribe over-the-counter medication along with the appropriate dosage or recommend a visit to a regular primary care clinic (GP) for non-urgent matters. Based on the symptoms, Mister ED can also recommend you the contact the nearest clinic around you for more specialized advice. It provides users the details such as the clinic's contact hotline and website for more information.

If Mister ED is uncertain, it will ask the user to be triaged in person. The user needs to attend in person to get triaged, but can return home until it is time for their actual appointment. 

## Use Case Diagram

 ![use case diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/usecasediagram.png)

This page outlines the use cases of the given scenario.

|Use Case|Undergoing a virtual triage|
|-|-|
|Description|The patient will be registered and undergo a virtual triage on Mister ED to determine if they must go to the ER or go through another course of action|
|Assumptions|Mister ED is responsive and bug free, patient has internet access|
|Actors|Patient|
|Steps|1. Register patient for the virtual triage <br /> 1.1. Procure contact information form the patient and get them to create a profile on ED Mister <br/> 2. Patient enters the symptoms via the available check boxes. <br/> 3. Mister ED processes the info <br/> 4. Mister ED determines the result: <br/> 4.1. Send to ER, based on the urgency of the diagnosis <br/> 4.2. Otherwise, suggest another course of action <br/> 4.2.1. Send to a GP <br/> 4.2.2. Prescribe over the counter medication <br/> 4.2.3. In person triage|
|Variations|#2. Patient could be given a set of options to pick from if they resemble their condition|
|Non functional | Responsiveness: Mister ED should have a quick response time to diagnose (<2 mins)|
|Issues|Is Mister ED certified enough to handle edge cases or avoid any misdiagnosis?|


|Use Case|Login to Mister ED|
|-|-|
|Description|Based on credentials entered by patient, the patient is logged into their account|
|Assumption|Mister ED is responsive and bug-free, patient has internet access, Patient is already registered with Mister ED|
|Actors|Patient|
|Steps|1. User access the Mister ED webpage<br/>2. Patient correctly enters their password and username<br/>3. Mister ED queries user database to verify credentials<br/>4. Login successful message shown, patient brought to Mister ED home page|

|Use Case|Check Availability|
|-|-|
|Description|After discerning a need for in person visit to the ED, Mister ED will check the availability status of the ED's in the vicinity.|
|Assumption|Mister ED is responsive and bug free, patient has internet access, patient has location services turned on their device|
|Actors| ER, Patient|
|Steps|1. Mister ED uses patient's device's GPS service to determine their current location. <br/> 2. Mister ED runs a search for nearby ED locations based on the patient's location. <br/> 3. Mister ED compiles that list in ascending order by default and presents it to the patient. <br/>4. The patient selects an ED location depending on their preferences. <br/> 5. Mister ED procures the availability of that ED, including the wait time. <br/> 6. ED mister displays this information, well formatted, to the patient.<br/>|

|Use Case|Send Notification|
|-|-|
|Description|A patient who needs an in-person visit to the ER can stay at home until prompted by a notification 30 minutes before their appointment.|
|Assumption|Mister ED is responsive and bug free, patient has internet access, patient needs an in-person visit to ER, ER is busy|
|Actors| ER, Patient|
|Steps|1. After patient has been declared in need of in-person visit and chooses their location the patient is added to a queue. <br/> 2. Based on Mister ED and the ER's calculated wait times the patient is given their appointment time. <br/> 3. The patient is prompted 30 minutes before their appointment as a reminder to arrive on time. <br/>4. The patient selects an ER location depending on their preferences. <br/> 5. The patient arrives at their appointment. <br/>|
|Variations| 2. In case of emergency patient could be prompted to call 911 or get to ER as soon as possible. <br/>3. Patients could set notification times base don their appointments or average travel time. <br/>|
|Non-functional|Scalability: Mister ED must be able to send notifications to thousands of devices at the same time.|
|Issues|Is Mister ED able to calculate wait times in an ever-changing environment like an ER?|

|Use Case|Recommend Further Action|
|-|-|
|Description|The patient has completed the virtual and now must be given the correct treatment.|
|Assumption|Mister ED is responsive and bug free, patient has internet access|
|Actors| Patient|
|Steps|1. After the patient has completed the virtual triage, Mister ED decides further treatment is necessary. <br/> 2.1. The patient is advised to visit the ER and is prompted to go in now or create an appointment. <br/>2.2. The patient is in need of medication Mister ED connects them to a doctor to write a prescription, which is sent to their pharmacy of choice. <br/> 2.3. The patient is needing to see a GP and is given a list of options and prompted to book an appointment. <br/> 2.4. The patient is recommended to contact the nurse/clinician hotline to advise further treatment. <br/>|
|Non-functional|Perfomance: Mister ED must have minimum 3 nines of availability.|
|Issues|Is Mister ED fully capable of recommending the best course of action in every scenario? |

## Design

### Component diagram

![component connector diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/cncdiagram.jpg)

- **Login/Register**: The service will accept a username and password, check them against the user database, and return a token. Also receives requests from other services and validates the tokens.
- **Report symptoms & triage**: The user input their symptoms through the available check boxes. After validating the input, the interface makes a call to the backend and sends in the symptoms via a POST request. The backend processes the data and returns the triage result back to the interface which is then revealed to the user. Validates request tokens with the login microservice.
- **Check availability & send notification**: Checks the availability of care providers and sends notifications to the user. Validates requests with the login microservice.

### Sequence diagram
**Login Sequence Diagram**

![login sequence diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/loginsequencediagram.jpg)

The user enters login data to the page which is then sent to confirm validity by comparison with username and with password hash from the database. If correct the user is granted a token to access all other services. Otherwise they are given an invalid username or password error and prompted to enter again.

***
**Register Sequence Diagram**

![register sequence diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/registersequencediagram.jpg)

The user will enter their user registration information on the register page which gets tried to enter into the database. If username already exists or password does not meet required length or complexity parameters they are reject and prompted to register again.

***
**Notification Sequence Diagram**

![notif sequence diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/notifsequencediagram.jpg)

The user requests a notification when the ER is able to see them. When soon to be ready the system ER will send the email service a prompt for the request which will be scheduled to send 30 mins before the time. The email service will send the a reminder to the email provided and the user will arrive at the ER.

***
**Triage Sequence Diagram**

![triage sequence diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/triage-seq-diagram.png)

The user after logging in / register starts the triage process. The user must first enter in their symptoms through the client-facing form and submit it. The triaging system then checks to see if all fields have been filled / answers and returns a validation check before the diagnosis can begin. If the validation is complete, the triaging system compares the user input with possible combinations and provides a response with the result (ER, Further Triage, OTC Medicine). If the input is invalid, a message is displayed to the user and missing fields are highlighted.

## Allocation view

## Deployment diagram

*Identity Microservice*

For the login and register endpoints, the user is prompted for 
a username/password pair and the result is sent to the API
gateway url for validation in the form of a POST request.
The microservice updates the account and token databases
accordingly if validation is successful and provides an 
error message if not. The artifact files register.py and login.py
contain the code of the system.

![login deployment diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/login-deployemnt-diagram.png)
![register deployment diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/register-deployment-diagram.png)

For the validate endpoint, other internal services can ask if 
a given token and username pair is valid using an HTTPS GET
request. The validate endpoint either returns success or failure
depending on whether the token-username pair is valid. The
artifact file validate.py contains the code for the system.

![validate deployment diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/validate-deployment-diagram.png)

The entire system is deployed to Amazon Web Services (AWS) and 
leverages API Gateway, Lambda, and DynamoDB.

The technology stack is Python running on AWS Lambda 
deployed using the AWS Cloud Development Kit (CDK). The 
microservice is fully-implemented with working register, login,
and validate endpoints. The following three screenshots 
demonstrate a successful register, login, and verification
of a user account using the microservice.

![login screenshot](https://github.com/uvic-teach/project-m1-team14/blob/main/images/login_screenshot.PNG)

![register screenshot](https://github.com/uvic-teach/project-m1-team14/blob/main/images/register_screenshot.PNG)

![validate screenshot](https://github.com/uvic-teach/project-m1-team14/blob/main/images/validate_screenshot.PNG)

**Triage Microservice**

The application renders an index.html form on the client side browser which asks a bunch of triage related questions to determine the course of action for the patient. Once the client submits the form, the json data is sent to the flask server in the form of a POST request which then processes the data and returns the result in the form of another http request. 
The artifact files main.py and requirement.txt (containing information about the configuration files) are the backend of the system which reside on the Flask server node and are deployed to the Microsoft Azure execution environment node.

![image](https://github.com/uvic-teach/project-m1-team14/assets/73180294/63e06080-924b-40ff-853d-d84d4e70b117)

 

For the triaging microservice, we decided to use Python and Flask as our technology stack and deploy the service through Microsoft Azure. Currently, the microservice implements the triage function which takes user input through a POST request and based on the answers returns a response with the diagnosis and additional information. In the example below, using POSTMAN we send a POST request with some dummy data simulates possible user input. The microservice then returns a response with the following diagnosis information.

![triage stub demonstration](https://github.com/uvic-teach/project-m1-team14/blob/main/images/triaging/triage-stub-demo.png)


*Email Notification Microservice*

This service is for sending email notifications to inform patients when ER space is available. It has no need for a front end as it gets contacted when a patient is non urgently sent to the ER. Their data is sent to the flask server which then schedules the email for sending with flask mail. Our /register endpoint can be used for a register confirmation email in the future as well. The artifacts of \__main__.py and requirements.txt are used by the docker container on setup with docker compose.

![notification deployment diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/notifdeploymentdiagram.jpg)

The microservices is deployed on a personal server hosted by one of our group members. The example below is of the /register endpoint sending an email to the user.

![notification stub](https://github.com/uvic-teach/project-m1-team14/blob/main/images/omega-star-register.png)

### Responsibility table

| Microservice | Team members |
|-|-|
| Login/Register | Brennan |
| Report symptoms & triage | Andrew, Aman |
| Check availability & send notification | Kyle, Payne |

## Contribution summary