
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

**Every request is independent:**
Each HTTP request must contain enough information (headers, body, etc.) to be understood by the server, without the server needing to rely on any stored state from previous requests.

**No server-side session storage:**
The server should not store any information about the client's state (such as session information) between requests. This means that the server doesn't remember previous interactions, and each request should be self-contained.

**All client state is maintained by the client:**
If any state needs to be maintained (e.g., user authentication or data being worked on), it should be maintained on the client side, and sent with each request as necessary (e.g., through HTTP headers, cookies, or in the request body).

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

## 4. The Uniform Interface -Game Changer

Ensures that the client-server interaction is simplified, standardized, and consistent, making it easier to understand and implement. It discuss about 5 important concepts.
* Resource Identification.
* Standardized Methods.
* Representation of Resources.
* Stateless Interaction.
* Hypermedia as the engine of Application State (HATEOS).

### Resource Identification:
Every resource (e.g., user data, product information) is identified by a unique URI (Uniform Resource Identifier). This means each resource is accessible by a fixed URL, and its identity is clearly defined.

**What should not ne done acc to Resource Identification?**

**1. Exposing Internal Database Structure in Response:** The response representation should be independent of the internal database schema. If your API exposes raw database tables or fields, it can cause issues when the database structure changes.

<img width="349" alt="image" src="https://github.com/user-attachments/assets/4e19934b-9c6a-4dfb-af37-16249cbf5099" />
<img width="335" alt="image" src="https://github.com/user-attachments/assets/79650800-a8e2-4b31-bc3a-f6af92deb256" />

**2. Returning All Fields by Default (Overfetching):**  The API should return only the necessary fields, not everything in the resource.

<img width="326" alt="image" src="https://github.com/user-attachments/assets/90fbd453-5562-4639-ac6b-427f8caa8975" />
<img width="318" alt="image" src="https://github.com/user-attachments/assets/9f124756-767a-47e1-abf2-35660bec1af1" />

**3. Not Supporting Multiple Representations (JSON, XML, etc.):** A good API should allow clients to request different representations (e.g., JSON, XML) using the Accept header.

<img width="289" alt="image" src="https://github.com/user-attachments/assets/7e6ace6b-37d4-4c0c-8aac-baab030e08a8" />
<img width="326" alt="image" src="https://github.com/user-attachments/assets/71cb5ff3-9768-4f45-a82e-bc170955456a" />
<img width="307" alt="image" src="https://github.com/user-attachments/assets/4027e3ad-f17e-44e1-a779-db2c5de547e8" />











 





