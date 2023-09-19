This page outlines the use cases of the given scenario.

Use Case: Undergoing a virtual triage  
Description : The patient will be registered and undergo a virtual triage on Mister ED to determine if they must go to the ER or go through another course of action  
Assumptions: Mister ED is responsive and bug free, patient has internet access  
Actors: Patient  
Steps:  
1. Register patient for the virtual triage  
1.1. Procure contact information form the patient and get them to create a profile on ED Mister  
2. Patient enters the symptoms of their case, along with relevant media like photos 
3. Mister ED processes the info  
4. Mister ED determines the result:  
  4.1. Send to ER, based on the urgency of the diagnosis  
  4.2. Otherwise, suggest another course of action  
    4.2.1. Send to a GP  
    4.2.2. Prescribe over the counter medication  
    4.2.3. In person triage  
Variations : #2. Patient could be given a set of options to pick from if they resemble their condition  
Non functional : Responsiveness : Mister ED should have a quick response time to diagnose (<2 mins)   
Issues : is Mister ED certified enough to handle edge cases or avoid any misdiagnosis?  

Use Case: Send to ER (for immediate medical attention)  
Description: Based on the patient’s symptoms they will be sent to the ER for immediate medical attention  
Assumption: Mister ED is responsive and bug-free, patient has internet access  
Actors: Patient, ER  
Steps:  
Mister ED determines symptoms to be severe enough for immediate medical treatment  
Mister ED instructs patient to go to the ER  
Patient requests availability statistics for nearby ERs  
Patient selects an ER that they are going to attend  
Mister ED updates availability statistics (reduces capacity at the selected ER)  

Use Case: Recommend user over-the-counter drug
Description: Based on the online triage and reported symptoms, the system recommends the patient take an over-the-counter drug.
Assumption: Mister ED is responsive and bug free, patient has internet access
Actors: Patient, Pharmacy / Drug Store
Steps:
Mister ED determines symptoms based on patient online triage and determines over-the-counter drug as a resolution
Mister ED instructs patient to purchase over-the-counter drug and provides possible dosage instructions
Mister ED updates patient online triage information accordingly
Variations: #2 Patient has an option to see all possible brands / versions of suitable over-the-counter drugs