
# Rest Principles: Representational State Transfer

## 1. Client-Server Architecture
**Explanation:**

* The client and server are separate systems that communicate over a network.
* The client is responsible for the user interface and user experience.
* The server handles business logic, data storage, and processing.
* This separation allows each to evolve independently.

**Example:**
Imagine an online food delivery app.

The client (mobile app or web app) requests available restaurants.
The server (backend API) fetches restaurant data from the database and sends a response.

**Even though client-server separation might seem like an implicit rule, explicitly defining it ensures that systems are designed with scalability, maintainability, and interoperability in mind**. Many early architectures (e.g., monolithic applications) did not enforce this separation strictly, leading to tightly coupled systems that were harder to scale and maintain. Hence, REST principles emphasize it to prevent such issues.

**Example of tight coupling:**

If Apis are designed without contracts, both be and fe (just based on be model), any properties name change in BE model has to changed in FE, leading to tight coupling.If they are designed usings contract its Be responsibility to map properly to contract model, when a name change occurs.