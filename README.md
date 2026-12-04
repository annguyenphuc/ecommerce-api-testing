# E-Commerce API Testing

Manual test suite for the REST APIs of an online shopping (E-Commerce) system, designed from the API specification document (v1.0).

## Scope

| Module | Endpoint | Test cases |
|---|---|---|
| Register | POST /auth/register | 26 |
| Login | POST /auth/login | 16 |
| User profile | GET, PUT /users/profile | 23 |
| Categories | GET /categories | 14 |
| Product list | GET /products | 32 |
| Product detail | GET /products/{id} | 32 |
| Product management (Admin) | POST, PUT, DELETE /products | 32 |
| Shopping cart | GET /cart, POST, PUT, DELETE /cart/items | 29 |
| Orders | POST, GET /orders, PATCH /orders/{id}/cancel | 38 |
| Payment webhook | POST /payments/webhook | 15 |
| **Total** | | **257** |

## Approach

- Analyzed the API specification: endpoints, request/response structure, status codes, authentication (Bearer token) and business rules.
- Grouped test cases by scenario: positive, validation, duplicate data, authentication, authorization, security, boundary, and non-functional.
- Each test case defines the request (URL, headers, body), the expected HTTP status code, and the expected response body.

**Techniques:** Boundary Value Analysis, Equivalence Partitioning, Error Guessing.
**Security checks:** invalid/expired token, role-based access, privilege escalation, SQL injection, XSS.
**Business logic:** stock checking, order cancellation, payment webhook signature and duplicate callbacks, race conditions.

## Repository structure

```
├── TestCases_ECommerce_API.xlsx
└── README.md
```

The workbook has one sheet per module (see Scope).

## Test case format

ID, description, procedure, expected output, dependency, result, test date, note.

## Notes

- Test data (user, product and order IDs) and the base URL are sample values and must be replaced for a real test environment.
- Where the specification is unclear (for example field length limits or exact error codes), the assumption is written in the Note column for confirmation.
- Test execution status: not started. Results will be updated after execution.

## Author

Nguyen Phuc An
