# 📥 Installation & Setup

Follow these steps to install and set up **Simple API Router** in your project.

## 📌 Prerequisites
Before installing, make sure you have:
- [Node.js](https://nodejs.org/) (latest LTS version recommended)
- [npm](https://www.npmjs.com/) (comes with Node.js) or [yarn](https://yarnpkg.com/)

## 🚀 Installation

To install **Simple API Router**, run:

### Using npm:
```sh
npm install @notnexx/n-sar
```

### Using yarn:
```sh
yarn add @notnexx/n-sar
```

## 🛠️ Setup

### 1. Manual Setup in an Existing Project

If you already have an Express project, you can use `@notnexx/n-sar` to automatically load all routes from the `api/` directory.

#### Example:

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

### 2. Create a New API Project

To quickly generate a new API project with a predefined structure, use:

```sh
npx n-sar create my-api-project
```

This creates a new project folder `my-api-project` with the following structure:

```
my-api-project/
├── api/
│   ├── router.js
│   └── user.js
├── package.json
└── server.js
```

Then, install dependencies and start the server:

```sh
cd my-api-project
npm install
node server.js
```

Your API server will now run at `http://localhost:3000`.

## 🔎 Verify Installation
To check if **Simple API Router** is installed correctly, run:

```sh
npm list @notnexx/n-sar
```

or

```sh
yarn list @notnexx/n-sar
```

If the package appears in the list, the installation was successful.

## 📖 Next Steps
- Learn how to [[generate an API client](https://github.com/NotNexx/simple-api-router/wiki/API-Client)](../API-Client).

- Join our [[community discussions](https://github.com/NotNexx/simple-api-router/discussions)](../Discussions) for support and feedback.

---

💡 **Need help?** Feel free to [[open an issue](https://github.com/NotNexx/simple-api-router/issues)](../issues) or start a [[discussion](https://github.com/NotNexx/simple-api-router/discussions)](../discussions).
