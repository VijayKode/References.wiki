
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

## 2. Statelessness

The statelessness principle in REST means that each request from the client to the server must contain all the information needed for the server to understand and process the request. The server does not store any state between requests. In REST, there is no concept of session persistence on the server side.

**Key Points:**
*** Every request is independent:**
Each HTTP request must contain enough information (headers, body, etc.) to be understood by the server, without the server needing to rely on any stored state from previous requests.

*** No server-side session storage:**
The server should not store any information about the client's state (such as session information) between requests. This means that the server doesn't remember previous interactions, and each request should be self-contained.

*** All client state is maintained by the client:**
If any state needs to be maintained (e.g., user authentication or data being worked on), it should be maintained on the client side, and sent with each request as necessary (e.g., through HTTP headers, cookies, or in the request body).