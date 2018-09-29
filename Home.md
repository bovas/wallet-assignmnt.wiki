# **Welcome to the Wallet Service wiki!**

## **Introduction:**
Wallet service is a simple micro service which enables the external clients to maintain players account balance by doing credit and debit transactions. For any player who has been already registered with the application, clients can do either debit or credit transaction on their balance via a single rest end point provided with this service. Callers can also get the real time balance of player's account in the API response along with the transaction status (Success or Failure).

## **Criteria's to be satisfied:**
1. Player should have minimum balance which should be more than or equal to the amount he wants to be debited
2. Player must be registered with the application already.
3. External clients should provide a globally unique id for each transaction they are registering.

## **Functional and Non functional details:**
### **Application Design**
* Wallet Service is designed with 3 tier layers - Controller, Service and Repository are layers implemented for handling service request,  business implementations, data tiers. 
* Bounded context for the service is handling the transactions and maintaining the players balance. 
* Player account and transaction log entities are used for maintaining the players account details(player details, current balance) and transaction logging(transaction unique id, status).
* Repositories have been used to maintain the above entities states



