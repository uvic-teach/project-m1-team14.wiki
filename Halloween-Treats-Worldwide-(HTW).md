|Use Case|Purchasing a product|
|-|-|
|Description|The patient will be registered and undergo a virtual triage on Mister ED to determine if they must go to the ER or go through another course of action|
|Assumptions|Mister ED is responsive and bug free, patient has internet access|
|Actors|Patient|
|Steps|1. Register patient for the virtual triage <br /> 1.1. Procure contact information form the patient and get them to create a profile on ED Mister <br/> 2. Patient enters the symptoms of their case, along with relevant media like photos <br/> 3. Mister ED processes the info <br/> 4. Mister ED determines the result: <br/> 4.1. Send to ER, based on the urgency of the diagnosis <br/> 4.2. Otherwise, suggest another course of action <br/> 4.2.1. Send to a GP <br/> 4.2.2. Prescribe over the counter medication <br/> 4.2.3. In person triage|
|Variations|#2. Patient could be given a set of options to pick from if they resemble their condition|
|Non functional | Responsiveness: Mister ED should have a quick response time to diagnose (<2 mins)|
|Issues|Is Mister ED certified enough to handle edge cases or avoid any misdiagnosis?|


Scenario:

User wants to buy a carved pumpkin. The user then searches an finds the product they want to buy. Then they add the item to cart and click "Checkout". The user is then prompted to enter their payment information in one of following ways, money transfer, credit card or money pal. The user selects their method of payment and enters their payment information. The user click "Next" and is prompted to enter shipping information then enters shipping information. The user clicks "Confirm Order" and the system charges the user and sends the order information to the seller to start the sending process.