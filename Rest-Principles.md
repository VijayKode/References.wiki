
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

***

## 2. Statelessness

The statelessness principle in REST means that each request from the client to the server must contain all the information needed for the server to understand and process the request. The server does not store any state between requests. In REST, there is no concept of session persistence on the server side.

**Key Points:**

**Every request is independent:**
Each HTTP request must contain enough information (headers, body, etc.) to be understood by the server, without the server needing to rely on any stored state from previous requests.

**No server-side session storage:**
The server should not store any information about the client's state (such as session information) between requests. This means that the server doesn't remember previous interactions, and each request should be self-contained.

**All client state is maintained by the client:**
If any state needs to be maintained (e.g., user authentication or data being worked on), it should be maintained on the client side, and sent with each request as necessary (e.g., through HTTP headers, cookies, or in the request body).

***

## 3. Cacheability
**Explanation:**

**Server Responses should specify whether they can be cached.**
**Caching improves performance by reducing redundant requests to the server.**

**How Cacheability Works in REST:**
**Cache-Control Headers:**
The server can specify caching rules using HTTP headers like Cache-Control, Expires, or ETag. These headers inform the client (browser) and intermediate caches (e.g., CDNs, proxy servers) whether the response can be cached and how long it should be stored.

**Cache-Control:** This header defines caching directives (e.g., public, private, max-age, etc.).
**Expires:** Specifies the date and time after which the response is considered stale.
**ETag and If-None-Match:** Used to implement conditional caching, allowing the client to only fetch the data if it has changed.

**Storing Cacheable Responses:**
If a response is marked as cacheable, the client (browser) can store the response and reuse it in subsequent requests without needing to hit the server again. This is especially useful for static resources (e.g., images, CSS, JavaScript files) or data that doesn't change frequently.

**Conditional Requests:**
If the data might have changed, the client can send a conditional request with headers like **If-Modified-Since** or **If-None-Match** to ask the server if the cached data is still valid. If the data hasn't changed, the server can return a **304** Not Modified response, saving bandwidth and reducing server load.

<img width="483" alt="image" src="https://github.com/user-attachments/assets/23690363-d5c9-4703-9a94-5fa3d073499a" />

***

## 4. The Uniform Interface -Game Changer

Ensures that the client-server interaction is simplified, standardized, and consistent, making it easier to understand and implement. It discuss about 5 important concepts.
* Resource Identification.
* Standardized Methods.
* Representation of Resources.
* Stateless Interaction.
* Hypermedia as the engine of Application State (HATEOS).

### 1️⃣ Resource Identification
Every resource (e.g., user data, product information) is identified by a unique URI (Uniform Resource Identifier). This means each resource is accessible by a fixed URL, and its identity is clearly defined. 

**What are do's and dont's acc to Resource Identification?**
**1️⃣ Using Meaningful and Stable URIs**

✅ Correct: Use clear and meaningful URIs that represent resources.
* Generally actual DB id sequences should not ne exposed by API, instead we can use some UUIDs.
* Ids should should be used as path variables not as query params.

❌ Incorrect: Use ambiguous or temporary URIs.

<img width="332" alt="image" src="https://github.com/user-attachments/assets/0fc96b67-e483-4cb4-932f-ed01611dd3b6" />

**2️⃣ Keeping Resource Names Nouns, Not Verbs**

✅ Correct: Use nouns to represent resources.
❌ Incorrect: Use verbs in the URI.

<img width="293" alt="image" src="https://github.com/user-attachments/assets/66893df3-b7ce-4f8b-a563-5113cba914d6" />

**3️⃣ Avoiding Endpoint Versioning in the Query String**

✅ Correct: Use versioning in the path if needed.
❌ Incorrect: Pass version as a query parameter.

<img width="285" alt="image" src="https://github.com/user-attachments/assets/097eaa8f-b588-4bf2-bc54-f3645e86d9db" />

**4️⃣ Avoiding IDs in Resource Names:**

✅ Correct: Use singular or plural nouns without IDs in the collection name.
❌ Incorrect: Include IDs in the resource name.

<img width="281" alt="image" src="https://github.com/user-attachments/assets/92ccd085-45fb-44fb-aace-d980b8fa1325" />

**5️⃣ Using Hierarchical Structure for Related Resources**

✅ Correct: Use nested resources for relationships but dont go too deep nesting, kerp endpoint as simple as possible
❌ Incorrect: Use query parameters for hierarchy.

<img width="269" alt="image" src="https://github.com/user-attachments/assets/32709bfe-f371-423e-b34c-27e3445b8cdf" />

**6️⃣ Using Plural for Collections**

✅ Correct: Use plural nouns for collections.
❌ Incorrect: Use singular nouns for collections.

<img width="334" alt="image" src="https://github.com/user-attachments/assets/6819da46-c998-4198-867c-9ed1f5304501" />

**7️⃣ Avoiding File Extensions in URLs**

✅ Correct: Use content negotiation (Accept header).
❌ Incorrect: Include file extensions in the URL.

<img width="295" alt="image" src="https://github.com/user-attachments/assets/7d2e977d-85da-40b3-9f00-a869985f94db" />

### 2️⃣ Standardized Methods

HTTP methods (GET, POST, PUT, DELETE, etc.) are used to perform operations on resources. These methods should be used consistently for actions like:
**GET:** Retrieve a resource.
**POST:** Create a new resource.
**PUT:** Update an existing resource.
**DELETE:** Remove a resource.

This uniformity makes it easier for clients and servers to understand/predict the interactions

### 3️⃣ Representation of Resources

Resources can have multiple representations (e.g., JSON, XML). When a client requests a resource, it receives a representation, which is a snapshot of the resource at a specific point in time.
The representation is not tied to the internal structure of the resource. The client may not know the server’s data structure but only the format provided in the response.

**1️⃣ Do Use Standardized Formats for Representation:**
Use standard formats such as JSON or XML for the resource representation to ensure interoperability across systems, avoid un-recognized formats.

**2️⃣ Do Use HTTP Headers for Content Negotiation:**
Use HTTP headers (like Accept and Content-Type) for content negotiation to allow the client and server to decide the format for the request and response.
Example: Accept: application/json and Content-Type: application/json. 
Avoid hardcoding the content type in the URL or response.
Example: /users.json, /products.xml.

**3️⃣ Do Include All Relevant Data in the Representation:**

Provide all the necessary fields in the representation so that the client can interact with the resource effectively.
Example: A full user profile response should include fields like id, name, email, and address.

Avoid providing incomplete or irrelevant data that leaves the client unsure of how to interact with the resource.
Example: Only returning id and omitting necessary data like name or email.

**4️⃣ Do Use Hypermedia Links for Navigation (HATEOAS)**

Provide hypermedia links in the response to guide the client on further actions or related resources (HATEOAS) this helps client not to hardcode urls.

**5️⃣ Do Ensure Consistency in Resource Representations:**

Keep your representations consistent **across similar resource types**. All user data should have the same structure across the system.
Example: Ensure that every response for a user always includes id, name, email, and _links.

Avoid inconsistency in the data structure or representation of resources.
Example: Returning different fields for id and name in one request, and returning them as userId and fullName in another.

**6️⃣ Do Use Proper Status Codes to Indicate Success or Failure**

### 4️⃣ Hypermedia as the engine of Application State (HATEOS).
* The API should include links inside responses to help the client navigate the system dynamically.
* Instead of hardcoding API paths, the client follows links provided by the server.

**Does hateos say every response should contain links all services a server expose?**

**No,** HATEOAS (Hypermedia as the Engine of Application State) does not say that every response must contain links to all services that a server exposes. Instead, it means that the API should provide relevant links within responses to guide the client **on what actions can be performed next.**

**What HATEOAS Actually Means:**
The client does not need to hardcode API URLs. Instead, it follows links provided by the server.
The server dynamically provides navigation links only for actions relevant to that resource.
Clients discover available operations through the response, instead of relying on fixed API documentation.

***
# 5. Layered System
The Layered System principle in REST refers to the idea that the architecture can be broken down into multiple layers, each responsible for different aspects of the system’s functionality. These layers can include intermediaries like load balancers, proxies, and security layers that perform tasks like routing, authentication, and caching. This separation into layers offers several benefits, such as flexibility, scalability, and security.

**How it works:**

**Client:** The client interacts with the API, but it doesn't need to know if it's communicating directly with the backend server or an intermediary. The client just sends a request to the API.

**Intermediary layers:** Between the client and the backend server, there can be one or more layers that process requests and responses. These could be load balancers, API gateways, firewalls, or caching servers.

**Backend server:** The backend server processes the request, interacts with the database or other services, and returns a response.

**Key Benefits:**

**Scalability:**
By using load balancers or proxies, the system can handle more clients or requests without changing the client interface. Each layer can be scaled independently (e.g., adding more servers in the backend layer).

**Security:**
Intermediary layers like API gateways or firewalls can enforce security policies (e.g., rate limiting, authentication) before the request reaches the backend server.

**Modularity:**
Changes or updates to one layer (e.g., database layer or caching layer) don't affect the client or other layers.

**Maintainability:**
Since responsibilities are split across different layers, the system is easier to maintain and troubleshoot. If one layer fails, the others may still work fine.

**Client -> Api Gateway -> Load Balancer -> Backend service -> DataBase**

***

# 6. Code-on-Demand (Optional)

**Explanation:**

* The server can send executable code to the client to extend functionality.
* Mostly used in web applications that load scripts dynamically.

**Example:**
A weather API provides a JavaScript snippet that displays the current temperature in a widget.

**Request :**
GET /weather-widget.js

**Response:**
document.getElementById("weather").innerText = "Temperature: 28°C";

***

#  Richardson Maturity Model (RMM) - Summary

1️⃣ Level 0 - Swamp of POX

Uses HTTP as a transport mechanism but behaves like RPC (Remote Procedure Call).
Only POST requests are used, and URLs act like function calls (e.g., POST /getUserData).
No concept of resources or proper HTTP methods.

2️⃣ Level 1 - Resources

Introduces resource-based URIs (e.g., /users/123).
Still relies on a single HTTP method (POST or GET) for all actions.
Example: POST /users/123/getOrders instead of using proper HTTP methods.

3️⃣ Level 2 - HTTP Methods & Status Codes

Proper use of HTTP verbs (GET, POST, PUT, DELETE) for CRUD operations.
Uses meaningful HTTP status codes (e.g., 200 OK, 404 Not Found).
Example: GET /orders/101 to fetch an order, DELETE /orders/101 to cancel it.

4️⃣ Level 3 - HATEOAS (Hypermedia As The Engine Of Application State)

API responses include hyperlinks guiding the client on possible next actions.
Clients discover API behavior dynamically, reducing dependency on hardcoded URLs.
Example: GET /orders/101 returns order details along with links to cancel or track the order.
At Level 3, the API is fully RESTful, self-descriptive, and easy to evolve without breaking clients. 🚀

# What are diff http status codes?

**1xx – Informational**

**100 Continue** – The server has received the request headers, and the client should proceed to send the request body.
**101 Switching Protocols** – The server is switching protocols as requested by the client.

**2xx – Success**

**200 OK** – The request was successful, and the server returned the requested data.

**201 Created** – The request was successful, and a new resource was created.

**202 Accepted** – The request has been received but is still being processed.

**204 No Content** – The request was successful, but there is no response body.

**3xx – Redirection**
**301 Moved Permanently **– The requested resource has been permanently moved to a new URL.

**302 Found** (Previously "Moved Temporarily") – The resource is temporarily at a different URL.

**304 Not Modified** – The client’s cached version is still valid; no need to re-download.

**4xx – Client Errors**

**400 Bad Request **– The request is malformed or contains invalid syntax.

**401 Unauthorized** – Authentication is required but not provided or is invalid.

**403 Forbidden** – The server understands the request but refuses to authorize it.

**404 Not Found** – The requested resource does not exist on the server.

**405 Method Not Allowed** – The HTTP method used is not allowed for the requested resource.

**409 Conflict **– The request conflicts with the current state of the resource (e.g., duplicate entries).

**429 Too Many Requests** – The client has sent too many requests in a short period (rate limiting).

**5xx – Server Errors**

**500 Internal Server Error** – A generic server error occurred.

**502 Bad Gateway **– The server received an invalid response from an upstream server.

**503 Service Unavailable** – The server is overloaded or under maintenance.

**504 Gateway Timeout** – The server didn’t get a response from an upstream server in time.





















 





