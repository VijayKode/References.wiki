
1. Single Responsibility: Microservice should be given single responsibility, so future changes can happen, they are limited to that particular responsibility. Testing and deployment can be done on that responsibility unlike monolithic.

2. Autonomy: Microservice should be as independent as possible. so it is easy to maintain, scale, prevents cascade of failures.

3. Decentralized DB Architecture: Each microservice can use it own Db instead of sharing with another micro service, if any problem occurs with one DB it wont effect multiple services and also it is easy to scale acc to particular micro service requirements.

4. Scalability: Microservice should be designed such a way that it can scale acc to load unlike monolithic where scaling a particular service is not possible.

5. Communication: Microservices communicate with each other via APIs (often REST, gRPC, or messaging systems like Kafka), ensuring loose coupling. 

6.CI/CD: Microservices should support DevOps and should be integrated with tools like DevOps to support frequent deployments.

7.PolyGlot Technology: Microservices can be developed with different technologies.

8.Observalbility and Monitoring: Effective use of logs helps in debugging and helps to know the status of application.

9.Security: Effective authentication mechanism such as (JWT, OATH) should be there for microservices.

10. Resilience and fault tolerance: Include fall back mechanism, circuit breakers.
