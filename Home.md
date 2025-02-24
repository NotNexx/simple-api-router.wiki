# Home

# Simple API Router Wiki

Welcome to the **Simple API Router** Wiki! This documentation provides an in-depth guide to installing, using, and extending the package.

## Table of Contents
- [Installation](Installation)
- [Usage](Usage)
- [API Documentation](API-Documentation)
- [Generating API Clients](Generating-API-Clients)
- [Contributing](Contributing)
- [License](License)

---

# Installation

## Prerequisites
Ensure you have **Node.js** and **npm** installed:
```bash
node -v
npm -v
```

## Installing the Package
To install the package, run:
```bash
npm install @notnexx/n-sar
```

---

# Usage

## 1. Setting Up an Express Server
Create an Express server and use `n-sar` to load routes from the `api/` folder:

```javascript
const express = require('express');
const loadRoutes = require('@notnexx/n-sar');

const app = express();
const PORT = 3000;

app.use(express.json());
loadRoutes(app);

app.listen(PORT, () => {
    console.log(`Server running at http://localhost:${PORT}`);
});
```

## 2. Automatically Generate a Sample Project

To create a sample project with predefined structure:
```bash
npx n-sar my-api-project
```
This creates a folder with:
```
my-api-project/
├── api/
│   ├── router.js
│   └── user.js
├── package.json
└── server.js
```
Start the project:
```bash
cd my-api-project
npm install
node server.js
```

---

# API Documentation

## Folder Structure
Each file in `api/` represents an endpoint. Example:
### `api/user.js`
```javascript
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
    res.json({ message: 'User endpoint' });
});

module.exports = router;
```
This automatically registers the route:
```
GET /user
```

---

# Generating API Clients

To generate a frontend API client that connects to your backend:
```bash
npx n-sar export-routes http://localhost:3000
```
This creates `apiClient.js`:
```javascript
import APIClient from './apiClient';

APIClient.user().then(response => console.log(response));
```

---

# Contributing

## How to Contribute
1. Fork the repository.
2. Create a new branch (`git checkout -b feature-xyz`).
3. Commit changes (`git commit -m 'Added feature xyz'`).
4. Push (`git push origin feature-xyz`).
5. Create a Pull Request.

---

# License

This project is licensed under the **MIT License**.
