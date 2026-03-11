# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
Express “wraps” `node:http` because it is built on top of Node’s HTTP module and makes it easier to handle requests and responses. If you used `node:http` to handle `GET /api/users`, you would have to manually create the server, check the request method and URL, and then send the response yourself with conditionals. In Express, you can just write `app.get('/api/users', ...)` and Express automatically routes the request to that endpoint. Express also handles a lot of the setup for you, like routing, parsing request data, and sending responses. This means you write much less boilerplate code compared to using `node:http` directly.

---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:
In Express, controllers are functions that contain the main logic for handling a request and sending a response back to the client. They usually process the data or perform the main task for that endpoint. Middleware are functions that run before the controller during the request‑response cycle. Middleware can modify the request or response objects and are often used for things like logging, authentication, or parsing JSON. Basically, middleware prepares or checks the request, and the controller finishes the job and returns the final response.

---

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:
Query strings and route parameters are both ways to pass extra information to an API endpoint. Route parameters are part of the URL path itself, like `/api/users/:id`, and are usually used to identify a specific resource. Query strings come after a `?` in the URL, like `/api/users?role=admin`, and are often used for filtering or searching. For example, a route parameter could get a specific user by ID, while a query string could return users with a certain role. Both allow the server to receive dynamic values from the client.

---

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
Fetching from a relative path like `/api/quotes` means the request goes to the same origin as the client application. The origin includes the same protocol, domain, and port that served the webpage. A full URL like `https://dog.ceo/api/breeds/image/random` sends the request to a completely different origin, which is an external API. We usually don’t write `http://localhost:8080/api/quotes` because it hardcodes the origin and can break if the port or environment changes. Using relative paths keeps the request flexible and works automatically with the same-origin server.
