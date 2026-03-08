# API Security Risk Analysis

## Overview
This project presents an API Security Risk Analysis performed on a public test API. The goal of this task is to identify potential security risks in APIs such as insecure endpoints, data exposure, missing authentication, and lack of rate limiting. The analysis was conducted using API testing and browser developer tools.

## Objective
The main objective of this project is to understand common API security vulnerabilities and document them clearly with possible impacts and remediation strategies.

## Tools Used
- Postman
- Browser Developer Tools (Chrome DevTools)
- Public Test API (JSONPlaceholder)
- Google Docs / MS Word
- GitHub

## API Tested
Public Test API used for this analysis:

https://jsonplaceholder.typicode.com

Example endpoints tested:
- /users
- /posts
- /comments

## Methodology
The following steps were performed during the analysis:

1. Identified publicly accessible API endpoints.
2. Sent API requests using Postman.
3. Observed API responses and analyzed exposed data.
4. Checked for authentication and authorization mechanisms.
5. Tested input validation by sending invalid inputs.
6. Evaluated rate limiting by sending repeated requests.

## Identified Security Risks

### 1. Missing Authentication
The API endpoints allow access without requiring authentication tokens or API keys.

**Impact:**  
Unauthorized users may access sensitive information.

### 2. Data Exposure
The API responses expose user-related data such as email addresses.

**Impact:**  
Sensitive information exposure may lead to privacy issues.

### 3. No Rate Limiting
The API allows unlimited requests from users.

**Impact:**  
Attackers could perform abuse such as API flooding or denial-of-service attempts.

### 4. Weak Input Validation
Invalid inputs do not return strict validation errors.

**Impact:**  
Improper validation can sometimes lead to injection attacks in real systems.

## Remediation Suggestions
To improve API security, the following measures are recommended:

- Implement strong authentication mechanisms (API keys or tokens).
- Restrict access using proper authorization controls.
- Apply rate limiting to prevent abuse.
- Validate and sanitize user inputs.
- Limit exposure of sensitive data in API responses.

## Conclusion
API security is a critical component of modern web applications. This analysis demonstrates how basic testing can reveal potential risks in APIs and highlights the importance of implementing strong security practices.

## Author
Cybersecurity Learning Project# FUTURE_CS_03
