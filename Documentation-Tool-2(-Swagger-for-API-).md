<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Swagger API Documentation</h1><p><strong>Prepared By:</strong> Abid Hasan Plabon</p><hr><h1>Introduction</h1><p>Swagger is one of the most popular tools for documenting REST APIs. It is based on the <strong>OpenAPI Specification (OAS)</strong> and helps developers describe, test, and understand APIs in a standard format.</p><p>One of the biggest advantages of Swagger is that it provides an interactive documentation page where developers can try API endpoints directly from the browser without using external tools like Postman. This makes collaboration between frontend and backend developers much easier.</p><p>In our project, we are using Swagger to keep our API documentation organized and easy to access.</p><hr><h1>Installation</h1><p>For an Express.js project, install the required packages:</p><pre><code class="language-bash">npm install swagger-ui-express swagger-jsdoc
</code></pre><p>Then import them into your project:</p><pre><code class="language-javascript">const swaggerUi = require("swagger-ui-express");
const swaggerJsdoc = require("swagger-jsdoc");
</code></pre><p>Create a Swagger configuration:</p><pre><code class="language-javascript">const options = {
  definition: {
    openapi: "3.0.0",
    info: {
      title: "Project API",
      version: "1.0.0",
      description: "API Documentation"
    }
  },
  apis: ["./routes/*.js"]
};

const specs = swaggerJsdoc(options);
</code></pre><p>Finally, expose the documentation route:</p><pre><code class="language-javascript">app.use(
  "/api-docs",
  swaggerUi.serve,
  swaggerUi.setup(specs)
);
</code></pre><p>Now visit:</p><pre><code>http://localhost:3000/api-docs
</code></pre><p>to see the Swagger documentation.</p><hr><h1>Basic Syntax</h1><p>Swagger documentation is written using comments above the API routes.</p><p>Example:</p><pre><code class="language-javascript">/**
 * @swagger
 * /users:
 *   get:
 *     summary: Get all users
 *     responses:
 *       200:
 *         description: Users retrieved successfully.
 */
</code></pre><p>Swagger reads these comments and automatically generates the documentation page.</p><hr><h1>Common Swagger Tags</h1><p>Some commonly used Swagger tags are:</p>
Tag | Purpose
-- | --
@swagger | Starts a Swagger documentation block.
summary | Gives a short description of the endpoint.
description | Provides a detailed explanation of the API.
tags | Groups related APIs together.
parameters | Documents query or path parameters.
requestBody | Describes the request body for POST/PUT requests.
responses | Lists possible API responses.
security | Defines authentication requirements.

<hr><h1>Example</h1><p>Example API:</p><pre><code class="language-javascript">/**
 * @swagger
 * /login:
 *   post:
 *     summary: User Login
 *     tags:
 *       - Authentication
 *     requestBody:
 *       required: true
 *     responses:
 *       200:
 *         description: Login successful.
 *       401:
 *         description: Invalid credentials.
 */
</code></pre><p>This creates documentation for the <strong>POST /login</strong> endpoint with its request and response information.</p><hr><h1>Features</h1><ul><li><p>Automatically generates API documentation.</p></li><li><p>Interactive API testing using Swagger UI.</p></li><li><p>Supports the OpenAPI standard.</p></li><li><p>Organizes APIs into groups using tags.</p></li><li><p>Displays request and response formats.</p></li><li><p>Supports authentication methods such as JWT and Bearer Token.</p></li><li><p>Easy to integrate with Express.js applications.</p></li></ul><hr><h1>Advantages</h1><ul><li><p>Easy to learn and use.</p></li><li><p>Documentation stays close to the source code.</p></li><li><p>Reduces communication between frontend and backend developers.</p></li><li><p>Interactive testing without additional software.</p></li><li><p>Widely used in the software industry.</p></li><li><p>Makes API integration faster and easier.</p></li></ul><hr><h1>Disadvantages</h1><ul><li><p>Requires documentation comments to be maintained.</p></li><li><p>Can become lengthy for large projects.</p></li><li><p>Mainly designed for REST APIs.</p></li><li><p>Initial setup may be confusing for beginners.</p></li><li><p>Outdated comments can result in incorrect documentation.</p></li></ul><hr><h1>Conclusion</h1><p>Swagger is a simple and effective tool for documenting REST APIs. It helps developers understand API endpoints, test them directly from the browser, and keep documentation consistent with the project's source code. For team projects, it improves collaboration and makes API development much more organized.</p></body></html><!--EndFragment-->
</body>
</html>