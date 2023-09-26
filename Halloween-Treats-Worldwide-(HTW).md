|Use Case|Purchasing a product|
|-|-|
|Description|A buyer places an order on a product or products.|
|Assumptions|User has added at least one valid product to their cart and is ready for checkout, User is on check out page|
|Actors|Buyer, Database, Payment Service, Packer, Admin|
|Steps|1. User is ready to check out and clicks the check out option <br /> 2. User is re-directed to payment and shipping information page and HTW displays three different payment options : Money pal, Money Transfer, Creditcard  <br/> 3. User enters in valid payment credentials and shipping information  <br/> 4. HTW displays a order successful page<br/> 5. HTW makes changes to database reflecting stock and user order information <br/> 4.1. Send to ER, based on the urgency of the diagnosis <br/> 4.2. Otherwise, suggest another course of action <br/> 4.2.1. Send to a GP <br/> 4.2.2. Prescribe over the counter medication <br/> 4.2.3. In person triage|
|Variations|#2. Patient could be given a set of options to pick from if they resemble their condition|
|Non functional | Responsiveness: Mister ED should have a quick response time to diagnose (<2 mins)|
|Issues|Is Mister ED certified enough to handle edge cases or avoid any misdiagnosis?|


Scenario:

User wants to buy a carved pumpkin. The user then searches an finds the product they want to buy. Then they add the item to cart and click "Checkout". The user is then prompted to enter their payment information in one of following ways, money transfer, credit card or money pal. The user selects their method of payment and enters their payment information. The user click "Next" and is prompted to enter shipping information then enters shipping information. The user clicks "Confirm Order" and the system charges the user and sends the order information to the seller to start the sending process.