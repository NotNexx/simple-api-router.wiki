# 🔗 Generating API Clients

**Simple API Router** allows you to automatically generate a frontend API client that connects to your backend. This makes it easier to consume your API without manually writing fetch calls.

## 🚀 Generate an API Client

To generate an API client for your backend, run the following command:

```sh
npx n-sar export-routes http://localhost:3000
```

This command:
- Scans all registered API routes.
- Generates an `apiClient.js` file.
- Provides ready-to-use functions for calling your API.

---

## 📂 API Client Structure

After running the export command, you'll find the `apiClient.js` file in your project:

```
my-project/
├── apiClient.js
├── api/
│   ├── user.js
│   ├── product.js
└── server.js
```

---

## 🛠️ Using the API Client in Your Frontend

Once the client is generated, you can import and use it in your frontend:

```javascript
import APIClient from './apiClient';

// Example: Fetch user data
APIClient.user_get().then(response => {
    console.log(response);
});

// Example: Create a new user
APIClient.user_post({ name: "John Doe" }).then(response => {
    console.log(response);
});
```

Each function is named based on the API route and method:
- `user_get()` → Calls `GET /user`
- `user_post(data)` → Calls `POST /user`
- `product_get()` → Calls `GET /product`
- And so on...

---

## ⚙️ Customizing the API Client

By default, the generated client assumes your API is hosted at `http://localhost:3000`.  
You can modify the base URL in `apiClient.js`:

```javascript
const BASE_URL = "https://api.yourdomain.com";
```

Alternatively, you can specify the base URL during export:

```sh
npx n-sar export-routes https://api.yourdomain.com
```

This ensures all requests go to the correct API endpoint.

---

## 📖 Next Steps

- Learn how to [[use the package](https://github.com/NotNexx/simple-api-router/wiki/Usage)](Usage).

- Want to contribute? Check out the [[Contributing](https://github.com/NotNexx/simple-api-router/wiki/Contributing)](Contributing) guide.

💡 **Need help?** Open an [[issue](https://github.com/NotNexx/simple-api-router/issues)](../issues) or join the [[discussions](https://github.com/NotNexx/simple-api-router/discussions)](../discussions).
