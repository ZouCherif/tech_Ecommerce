# Tech E-commerce

Historical full-stack e-commerce development project built with React, Express, Node.js and MongoDB.

## Project structure

- `backend/` — Express API, MongoDB models, authentication-related routes and business logic for products, categories, carts, orders and user profiles.
- `frontend/` — React interface, Redux state management and administration dashboard.

The backend uses environment-based database configuration. Both components have npm scripts for local development; see their package manifests.

## Status

This is an earlier learning project, not a maintained production shop. The existing source has not been fully audited or integration-tested in this documentation revision. Authentication, authorization, dependency security, configuration and handling of user data require review before deployment.

Use synthetic data and separate development credentials in an isolated environment. Never commit production secrets or customer data.

For my more recent software-engineering work, see [QuizArena](https://github.com/ZouCherif/QuizArena).
