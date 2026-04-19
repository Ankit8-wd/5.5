# 5.5 REST APIs

A comprehensive Node.js API project demonstrating all REST HTTP methods: GET, POST, PUT, PATCH, and DELETE.

## Description

This project implements a REST API client using Express.js and Axios that demonstrates:
- **GET**: Retrieve secrets from the API
- **POST**: Create new secrets via POST request
- **PUT**: Update secrets completely via PUT request
- **PATCH**: Partially update secrets via PATCH request
- **DELETE**: Remove secrets via DELETE request

## Features

- Express.js web server running on port 3000
- Axios HTTP client for making requests to external APIs
- Body-parser middleware for handling form data
- EJS templating for dynamic responses
- Bearer token authentication support

## Installation

```bash
npm install
```

## Usage

1. Add your bearer token to the `index.js` file:
   ```javascript
   const yourBearerToken = "YOUR_TOKEN_HERE";
   ```

2. Start the server:
   ```bash
   npm start
   ```

3. Visit `http://localhost:3000` in your browser

## API Endpoints

- `GET /` - Main page
- `POST /get-secret` - GET a secret by ID
- `POST /post-secret` - POST (create) a new secret
- `POST /put-secret` - PUT (update) a secret
- `POST /patch-secret` - PATCH (partial update) a secret
- `POST /delete-secret` - DELETE a secret

## Technologies

- Node.js
- Express.js
- Axios
- EJS
- Body-parser

## Author

Developer

## License

ISC
