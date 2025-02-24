# Simple API Router Wiki

## Welcome to the Simple API Router Wiki!  
This documentation provides a comprehensive guide to installing, using, and extending the package efficiently.

---
## 📖 Table of Contents
- [[🚀 Installation](https://github.com/NotNexx/simple-api-router/wiki/Installation)]

- [[⚡ Usage](https://github.com/NotNexx/simple-api-router/wiki/Usage)]
- [[🛠️ API-Clients](https://github.com/NotNexx/simple-api-router/wiki/Generating-API-Clients)]

- [[🤝 Contributing](https://github.com/NotNexx/simple-api-router/wiki/Contributing)]


---
## 🚀 Installation

### Prerequisites
Before installing, ensure you have **Node.js** and **npm** installed:
```sh
node -v
npm -v
```

### Installing the Package
To install the package, run the following command:
```sh
npm install @notnexx/n-sar
```

---
## ⚡ Usage

### Setting Up an Express Server
To quickly set up an Express server and use `n-sar` to load routes from the `api/` folder:
```javascript
const express = require('express');
const loadRoutes = require('@notnexx/n-sar');

const app = express();
const PORT = 3000;

app.use(express.json());
loadRoutes(app);

app.listen(PORT, () => {
    console.log(`🚀 Server running at http://localhost:${PORT}`);
});
```

### Automatically Generate a Sample Project
To create a sample project with a predefined structure:
```sh
npx n-sar my-api-project
```
This creates a folder structure like:
```
my-api-project/
├── api/
│   ├── router.js
│   └── user.js
├── package.json
└── server.js
```
Start the project by running:
```sh
cd my-api-project
npm install
node server.js
```

---
## 📜 API Documentation

### Folder Structure
Each file in `api/` represents an endpoint. Example:

#### `api/user.js`
```javascript
const express = require('express');
const router = express.Router();

router.get('/', (req, res) => {
    res.json({ message: 'User endpoint' });
});

module.exports = router;
```
This automatically registers the route:
```sh
GET /user
```

---
## 🔧 Generating API Clients
To generate a frontend API client that connects to your backend:
```sh
npx n-sar export-routes http://localhost:3000
```
This creates `apiClient.js`:
```javascript
import APIClient from './apiClient';

APIClient.user().then(response => console.log(response));
```

---
## 🤝 Contributing
### How to Contribute
1. **Fork** the repository.
2. **Create a new branch**:
   ```sh
   git checkout -b feature-xyz
   ```
3. **Commit your changes**:
   ```sh
   git commit -m 'Added feature xyz'
   ```
4. **Push to GitHub**:
   ```sh
   git push origin feature-xyz
   ```
5. **Create a Pull Request** and describe your changes.

---
## 📜 License
This project is licensed under the **MIT License**.