# API Automation Testing – Ndosi APIs (Rest Assured)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Rest Assured](https://img.shields.io/badge/Rest%20Assured-43B02A?style=for-the-badge)
![TestNG](https://img.shields.io/badge/TestNG-FF6C37?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

## 📌 ABOUT THE PROJECT

This repository contains my practical **API Automation Testing project using Rest Assured and Java**, developed as part of my learning journey in Software Test Automation.

The project focuses on testing the Ndosi APIs by automating different API operations, from user registration and authentication to user approval and retrieving user profile information.

During the development of this project, I explored how API requests are structured, how JSON payloads are created, how test data can be generated dynamically, and how API responses can be extracted and validated.

I also explored test reporting using Allure Reports and configured a GitHub Actions workflow to gain practical exposure to automation pipelines and Continuous Integration (CI).

This project represents another step in applying the concepts learned through my Test Automation Bootcamp.

---

## 🎯 PROJECT OVERVIEW

The main objective of this project is to automate API testing scenarios using Rest Assured while implementing a structured approach to organizing requests, payloads and test execution.

**API endpoints covered:**

- **User Registration:** Testing the user registration endpoint by submitting user details through a JSON request payload.
- **User Login:** Testing user authentication using login credentials and retrieving the authentication token from the response.
- **Approve User:** Testing the user approval functionality.
- **Get User Profile:** Testing the retrieval of user profile information.

---

## ⚙️ FRAMEWORK & CONCEPTS IMPLEMENTED

### 1. Rest Assured API Testing

Used Rest Assured to construct and execute HTTP requests, interact with API endpoints and retrieve responses for validation.

### 2. Request & Payload Builders

Organized the API implementation into separate packages for payload construction and request execution.

- **PayloadBuilder:** Responsible for creating JSON request bodies using the required API parameters.
- **RequestBuilder:** Responsible for configuring and executing API requests using Rest Assured.

This separation helps improve code organization, reusability and maintainability.

### 3. Dynamic Test Data Generation (Java Faker)

Implemented the Java Faker library to generate dynamic test data, including:

- First names.
- Last names.
- Email addresses.
- Passwords.

This allows the registration tests to use dynamically generated user information instead of relying entirely on hardcoded test data.

### 4. JSON Payload Construction

Used `JSONObject` to construct JSON request bodies dynamically by passing the required parameters into reusable payload methods.

This approach allows different test data values to be supplied without manually creating JSON payloads for every request.

### 5. API Authentication & Token Handling

Worked with authentication tokens returned by API responses and explored how to extract and reuse tokens when making subsequent authenticated requests.

### 6. Response Extraction & Validation

Used Rest Assured response extraction and JSONPath to retrieve specific values from API responses, including registered user information and authentication tokens.

These extracted values can then be reused across different requests and test scenarios.

### 7. TestNG

Used TestNG to organize and execute API test cases, providing a structured approach to test execution.

### 8. Allure Reports

Used Allure Reports for API test reporting, providing a way to review test execution results and understand the outcome of automated test runs.

### 9. GitHub Actions (CI/CD)

Configured a GitHub Actions workflow to explore Continuous Integration and automated test execution.

The workflow uses GitHub Actions to check out the repository, configure the Java environment and execute the Maven test command.

This helped me gain practical exposure to how automated tests can be integrated into a CI pipeline.

---

## 📂 PROJECT STRUCTURE

The project follows a structured approach, separating common configurations, payload builders, request builders and test execution.

```text
Testing-Ndosi-APIs-Rest-Assured-Project/
│
├── .github/
│   └── workflows/
│       └── RestAssured.yml
│
├── .idea/
│
├── allure-results/
│
├── src/
│   ├── main/
│   │
│   └── test/
│       └── java/
│           │
│           ├── Common/
│           │   ├── BasePaths.java
│           │   └── TestData.java
│           │
│           ├── PayloadBuilder/
│           │   ├── RegisterUserPayload.java
│           │   └── UserLoginPayload.java
│           │
│           ├── RequestBuilder/
│           │   ├── RegisterUserRequest.java
│           │   └── UserLoginRequest.java
│           │
│           └── Tests/
│               └── APIs_TestSuite.java
│
├── .gitignore
└── pom.xml
```

---

## 💡 WHAT THIS PROJECT DEMONSTRATES

Through this project, I have gained practical exposure to:

- Understanding and automating REST API endpoints.
- Creating and executing HTTP requests using Rest Assured.
- Constructing JSON request payloads.
- Generating dynamic test data using Java Faker.
- Separating payload creation from request execution.
- Extracting data from API responses using JSONPath.
- Working with authentication tokens.
- Organizing API test cases using TestNG.
- Generating and reviewing test reports using Allure.
- Exploring CI/CD pipelines through GitHub Actions.
- Managing project dependencies using Maven.
- Using Git and GitHub for version control.

---

## 🛠️ TECHNOLOGIES AND TOOLS

| Technology | Purpose |
|:---|:---|
| **Java** | Programming language used to develop API automation scripts. |
| **Rest Assured** | Sending HTTP requests and testing REST APIs. |
| **TestNG** | Organizing and executing automated test cases. |
| **Maven** | Project and dependency management. |
| **Java Faker** | Generating dynamic test data. |
| **JSON Simple** | Constructing JSON request payloads. |
| **JSONPath** | Extracting information from API responses. |
| **Allure Reports** | Test execution reporting and result visualization. |
| **GitHub Actions** | Automating test execution through CI workflows. |
| **IntelliJ IDEA** | Development environment. |
| **Git & GitHub** | Version control and project management. |

---

## 🚀 FUTURE IMPROVEMENTS

As I continue developing my API automation testing skills, I intend to improve this project by:

- Expanding API test coverage with additional scenarios.
- Implementing more negative testing scenarios.
- Improving response validation and assertions.
- Exploring more advanced Rest Assured framework concepts.
- Improving the reporting and CI pipeline configuration.
- Exploring additional API automation techniques.

---

## 🙌 ACKNOWLEDGMENTS

This project was developed as part of my learning journey through the **Ndosi Test Automation Bootcamp**.

It represents my practical application of API automation concepts using Rest Assured and Java, as I continue building my skills and working towards becoming a Software Test Automation Engineer.

**One project at a time. One concept at a time. Always learning!**
