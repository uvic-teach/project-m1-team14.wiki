|Use Case|Purchasing a product|
|-|-|
|Description|A buyer places an order on a product or products.|
|Assumptions|User has added at least one valid product to their cart and is ready for checkout, User is on check out page|
|Actors|Buyer, Database, Payment Service, Packer, Admin|
|Steps|1. User is ready to check out and clicks the check out option <br /> 2. User is re-directed to payment and shipping information page and HTW displays three different payment options : Money pal, Money Transfer, Creditcard  <br/> 3. User enters in valid payment credentials </br> 4. User enter their shipping information  <br/> 4. HTW displays a order successful page<br/> 5. HTW makes changes to database reflecting stock and user order information <br/> 6. The seller of that product is notified about the order so the seller can start preparing the order and shipping process <br/> 7. The user get their invoice of the transaction. <br/>
|Non functional | Real-time: HTW should reflect the items in stock in real time and not take orders if that seller is out of inventory|
|Issues|Can HTW verify the users and sellers to prevent any fraud.|


Scenario:

User wants to buy a carved pumpkin. The user then searches an finds the product they want to buy. Then they add the item to cart and click "Checkout". The user is then prompted to enter their payment information in one of following ways, money transfer, credit card or money pal. The user selects their method of payment and enters their payment information. The user click "Next" and is prompted to enter shipping information then enters shipping information. The user clicks "Confirm Order" and the system charges the user and sends the order information to the seller to start the sending process.