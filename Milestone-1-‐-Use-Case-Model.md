Description of the system:

Emergency departments (ED) frequently suffer from overcrowding due to a mix of high demand and lack of sufficient resources. Budget cuts in the health care sector have also contributed to this issue. This problem could be addressed if the demand was managed by only admitting people who truly require the ED services, therefore cutting down on the wait time. 

Mister ED is a cutting edge electronic health record (EHR) triage system that helps to tackle this problem by providing informed guidance to patients. Mister ED doles out a preliminary diagnosis to users and guides them to the most appropriate course of action, based on the information fed to it by the user. Mister ED runs on the internet, and does not have an offline mode yet.

The patient begins by registering themselves in the records or logging into an existing account. Once the credentials match with the database records, the user is prompted with the home screen, where they can start entering their symptoms. Mister ED helps in decision making by helping patients discern whether a visit to the emergency department is vital or if an alternative course of action should be taken. Mister ED might recommend an escalation to an ED (depending on appointment availability in your area), prescribe over-the-counter medication along with the appropriate dosage or recommend a visit to a regular primary care clinic (GP) for non-urgent matters. Based on the symptoms, Mister ED can also recommend you the contact the nearest clinic around you for more specialized advice. It provides users the details such as the clinic's contact hotline and website for more information.

If Mister ED is uncertain, it will ask the user to be triaged in person. The user needs to attend in person to get triaged, but can return home until it is time for their actual appointment. 

Use Case Diagram:

 ![use case diagram](https://github.com/uvic-teach/project-m1-team14/blob/main/images/usecasediagram.png)

This page outlines the use cases of the given scenario.

|Use Case|Undergoing a virtual triage|
|-|-|
|Description|The patient will be registered and undergo a virtual triage on Mister ED to determine if they must go to the ER or go through another course of action|
|Assumptions|Mister ED is responsive and bug free, patient has internet access|
|Actors|Patient|
|Steps|1. Register patient for the virtual triage <br /> 1.1. Procure contact information form the patient and get them to create a profile on ED Mister <br/> 2. Patient enters the symptoms of their case, along with relevant media like photos <br/> 3. Mister ED processes the info <br/> 4. Mister ED determines the result: <br/> 4.1. Send to ER, based on the urgency of the diagnosis <br/> 4.2. Otherwise, suggest another course of action <br/> 4.2.1. Send to a GP <br/> 4.2.2. Prescribe over the counter medication <br/> 4.2.3. In person triage|
|Variations|#2. Patient could be given a set of options to pick from if they resemble their condition|
|Non functional | Responsiveness: Mister ED should have a quick response time to diagnose (<2 mins)|
|Issues|Is Mister ED certified enough to handle edge cases or avoid any misdiagnosis?|

|Use Case|Send to ER (for immediate medical attention)|
|-|-|
|Description|Based on the patient’s symptoms they will be sent to the ER for immediate medical attention|
|Assumption|Mister ED is responsive and bug-free, patient has internet access, Mister ED has diagnosed the patient's conditions require them to go to the ER|
|Actors|Patient, ER|
|Steps|1. Mister ED determines symptoms to be severe enough for immediate medical treatment<br/>2. Mister ED instructs patient to go to the ER<br/>3. Patient requests availability statistics for nearby ERs<br/>4. Patient selects an ER that they are going to attend<br/>5. Mister ED updates availability statistics (reduces capacity at the selected ER)|
|Non-functional|Fault tolerance: if a patient needs to be sent to the ER, Mister Ed will not crash before notifying them that they need to seek immediate medical attention|
|Issues|Does Mister Ed notify patients that they must go to the ER in a way that is not going to make them afraid for their own safety?|

|Use Case Extension|Send to ER for in-person triage extends Send to ER (for immediate medical attention)|
|-|-|
|Description|Based on the patient’s symptoms Mister ED is unable to determine an accurate diagnosis and patient needs to be triaged in person.|
|Assumption|Mister ED is responsive and bug-free, patient has internet access, Mister ED failed to diagnosed the patient's conditions properly|
|Actors|Patient, ER|
|Steps| 1. If Mister ED is unable accurately diagnosis the patient then Mister ED informs patient they will need to visit ER for further triage|
|Issues| What is the lower bound of confidence in Mister ED's diagnosis such that the patient needs to be sent to the ER to be triaged?

|Use Case|Recommend user over-the-counter drug|
|-|-|
|Description|Based on the online triage and reported symptoms, the system recommends the patient take an over-the-counter drug|
|Assumption|Mister ED is responsive and bug free, patient has internet access|
|Actors|Patient, Pharmacy / Drug Store|
|Steps|1. Mister ED determines symptoms based on patient online triage and determines over-the-counter drug as a resolution<br/>2. Mister ED instructs patient to purchase over-the-counter drug and provides possible dosage instructions<br/>3. Mister ED updates patient online triage information accordingly|
|Variations|#2 Patient has an option to see all possible brands / versions of suitable over-the-counter drugs|

|Use Case|Send to a GP|
|-|-|
|Description|Based on the symptoms provided, the system recommends the patient go to a GP for medical attention|
|Assumption|Mister ED is responsive and bug-free, patient has internet access|
|Actors|Patient, GP|
|Steps|1. Mister ED determines that the symptoms should be assessed by a doctor, but are not severe enough to send the patient to the ED<br/>2. Mister ED instructs patients to go to a GP|  

|Use Case|Talk to a nurse|
|-|-|
|Description|Based on the patient’s symptoms, the system recommends the patient contact the nurse/clinician hotline over the phone or Internet.|
|Assumption|Mister ED is responsive and bug-free, patient has internet access|
|Actors|Patient, nurse|
|Steps|1. Mister ED determines the patient should contact a nurse to discuss the issue<br/>2. Mister ED provides a phone number and website to visit <br/>3.1 Patient calls the hotline OR<br/>3.2 Patient visits the website|

|Use Case|Login to Mister ED|
|-|-|
|Description|Based on credentials entered by patient, the patient is logged into their account|
|Assumption|Mister ED is responsive and bug-free, patient has internet access, Patient is already registered with Mister ED|
|Actors|Patient|
|Steps|1. User access the Mister ED webpage<br/>2. Patient correctly enters their password and username<br/>3. Mister ED queries user database to verify credentials<br/>4. Login successful message shown, patient brought to Mister ED home page|

|Use Case|Report symptoms|
|-|-|
|Description|After logging in, the user enters their symptoms on Mister ED using the digital interface.|
|Assumption|Mister ED is responsive and bug free, patient has internet access|
|Actors|Patient|
|Steps|1. The patient selects a symptom from a list of symptoms in Mister ED's database<br/>2. The symptom is added to the patient's assessment profile<br/>3. Repeat steps 1 and 2 until all symptoms are added<br/>4. The patient clicks "Done" to complete reporting symptoms|

|Use Case|Compare Symptoms with Common Ailments|
|-|-|
|Description|After reporting symptoms, Mister ED will present the user with ailments that could be affecting them.|
|Assumption|Mister ED is responsive and bug free, patient has internet access, patient has reported symptoms|
|Actors|Patient|
|Steps|1. The patient presses "Done" when finished reporting symptoms<br/>2. Mister ED queries a database of common ailments<br/>3. The patient is presented with ailments and likeliness and severity of the ailemnts.<br/>|


|Use Case|Check Availability|
|-|-|
|Description|After discerning a need for in person visit to the ED, Mister ED will check the availability status of the ED's in the vicinity.|
|Assumption|Mister ED is responsive and bug free, patient has internet access, patient has location services turned on their device|
|Actors| Mister ED, Patient|
|Steps|1. Mister ED uses patient's device's GPS service to determine their current location. <br/> 2. Mister ED runs a search for nearby ED locations based on the patient's location. <br/> 3. Mister ED compiles that list in ascending order by default and presents it to the patient. <br/>3. The patient selects an ED location depending on their preferences. <br/> 4. Mister ED procures the availability of that ED, including the wait time. <br/> 5. ED mister displays this information, well formatted, to the patient.<br/>|
