# Practical Assignment – Cross-Application REST API Integration

**This assignment is mandatory for students aiming for final grades of 4.0, 4.5 or 5.0. It is optional for grades 3.0 and 3.5.**

## 1. Objective

The objective is to develop two independent applications that communicate with each other through REST APIs.

A real-world example is an online marketplace that offers both its own products and products provided by external suppliers.

## 2. Team collaboration

Work in teams of two.

Each student is responsible for developing, deploying and maintaining their own application. Both applications must communicate with each other.

You may reuse and extend applications developed during previous assignments. However, each student must create a new, separate GitHub repository.

## 3. Functional requirements

Each application must:

- Provide a working web interface.
- Implement CRUD operations for its own products or other domain entities.
- Store its own data in its own database.
- Expose its data through a REST API.
- Retrieve external data by calling the other student's REST API from its backend.
- Display both local and external data in the web interface, clearly distinguishing their sources.

For example, each application may display two sections:

**Our products** – products retrieved from its own database.

**External supplier products** – products retrieved through the partner application's REST API.

The integration must work in both directions. Application A must consume the API of Application B, and Application B must consume the API of Application A.

Direct access to the other application's database is not allowed. Communication between applications must take place through REST APIs.

The application must handle situations where the external API is temporarily unavailable. Local functionality should continue to work.

## 4. Technology

You may use any suitable programming language or framework.

Java is recommended, but Python, C#, Node.js and other technologies are also acceptable.

Both applications may use different technologies. You must agree on a common API contract and JSON data format.

## 5. Deployment

Both applications must be deployed independently and accessible from the public Internet through domains or subdomains.

Free hosting services and free subdomains are acceptable.

Both applications and their REST APIs must remain operational from the submission date until at least the final grade has been awarded.

Running the applications exclusively on localhost is not sufficient.

## 6. GitHub repository and documentation

Each student must create a separate repository on their own GitHub account.

The README.md must include:

- Student ID and partner's student ID.
- Description of the application.
- Link to the student's deployed application.
- Link to the partner's deployed application.
- Link to the partner's GitHub repository.
- REST API documentation with example requests and JSON responses.
- Architecture diagram showing both applications, their databases and API communication.
- Instructions for running the application locally.
- Screenshots demonstrating both local and external data.

## 7. Submission

Each student must individually submit the following links through Platon:

1. Their own GitHub repository.
2. Their own deployed application.
3. Their partner's deployed application.

Both applications must be operational and successfully communicate with each other.

Submitting source code or screenshots without a working integration is not sufficient.

## Expected architecture

![Expected architecture: two independently deployed applications with separate databases and bidirectional backend-to-backend REST integration](cross-application-rest-api-integration.svg)

Each frontend displays local products from its own backend and external products retrieved by that backend through its partner's REST API. The REST endpoint providing supplier products returns only the owning application's local data, so the two applications do not recursively call each other. Each student controls only their own database.

See the [Assessment Requirements](student-assessment-requirements.md). The submission deadline is published in Platon.
