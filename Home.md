# **Welcome to the Wallet Service wiki!**

## **Introduction**
Wallet service is a simple micro service which enables the external clients to maintain players account balance by doing credit and debit transactions. For any player who has been already registered with the application, clients can do either debit or credit transaction on their balance via a single rest end point provided with this service. Callers can also get the real time balance of player's account in the API response along with the transaction status (Success or Failure).

## **Criteria's to be satisfied**
1. Player should have minimum balance which should be more than or equal to the amount he wants to be debited
2. Player must be registered with the application already.
3. External clients should provide a globally unique id for each transaction they are registering.

## **Functional and Non functional details**
### **Application Design**
* Wallet Service is designed with 3 tier layers - Controller, Service and Repository are layers implemented for handling service request,  business implementations, data tiers. 
* Bounded context for the service is handling the transactions and maintaining the players balance. 
* Player account and transaction log entities are used for maintaining the players account details(player details, current balance) and transaction logging(transaction unique id, status).
* Repositories have been used to maintain the above entities states

### **Idempotency**
* Each transaction must be unique in order to maintain this attribute. Idempotency is implemented in the application based on the transaction log that has been submitted earlier.
* If the transaction is already logged with the system with completion status, then the recently submitted transaction to the REST end point, will be rejected with the message `Duplicate transaction`.

### **Atomicity**
* To achieve the atomicity for the transactions happening in the application, spring transaction management is used in the application. For the data modification related operations, spring boot's data(CRUD Repository) is used along with the spring transactions. By default all the methods of the CRUD repository interface are @transactional wrapped, so transaction management is internally handled by the Spring library. Along with that, applications write functionality in the delegate class(WalletServiceImpl) are wrapped with transaction attributes. So the begin and end of the transaction, rollback are handled internally.

### **Concurrency**
* Concurrency is internally handled along with the atomicity of the application, Each transactions in the application is tightly coupled with the ThreadLocal variables, so the threads are not sharing any data among them, when performing critical operations such as write or modifying the existing state. Spring transaction provides default support for handling concurrency.

### **Scalability**
* As Scalability is most desired factor in the microservices design, it can handled be along with containerization or using Cloud foundries. i.e Docker, PCF
* Along with the replicas(instances) of wallet microservice, the containers can be also auto scaled based on the load by specifying configuration(CPU load percentage, min, max pods).
* Auto/Manual scaling can also be done by continuously monitoring the instance loads, traffics, time durations and can be increased in instances along with load balancer configuration using manual or automatic scripts.

### **Testability**
* The components in the application are loosely coupled and testable. 
* Controllers and Rest domain objects validation can be tested with mockMvc, Delegates(Business impl classes) can be tested with junit cases with appropriate data with scenarios. 
* Exceptions and exception handlers can be triggered and validated.

### **Documentation**
* Rest API documentation is integrated with Swagger UI, API first development is achieved with this implementation.
* Java doc can be added with the application regarding the business impl, constraints.

### **Production Ready features**(To be done)
* **Externalized Config** - Configurations, Dynamically changing attributes can be moved and added into a cloud config server, in order to achieve loosely coupling between app and config(i.e Spring Cloud config)
* **Service Registry** - Applications(instances) can self register themselves into a registry(i.e Spring cloud eureka) in order to expose them for the discovery, routing, load balancing.
* **API Gateway** - To do the reverse proxy for the services (Netflix Zuul)
* **Load Balancing** - Ribbon client can be used to route the incoming traffic to the appropriate service or instance end poits based on the load.
* **Scaling** - Scaling can be done by increasing the service instances based on the previous load monitored or increasing the containers dynamically based on the incoming traffic load.
* **Resilience and fault tolerance** - Hystrix circuit breaker pattern can be integrated with the application to mark the faulty instance and route the incoming traffic to the other instances.
* **Logging, Tracing** - Distributed logging and tracing functionality can be added to the application to avoid the boilerplate code, unnecessary load in the application.
* **Monitoring** - Application level metrics such as performance data, caching can be exposed to the other consumers such as prometheus to get some insights over applications data consumption, behavior, load, performance, Scalability decisions can be made based on those values in form of visualization.
* **Security** Spring security can be added to the application in order to maintain the role based access or fine grained access over the resources of the application.


