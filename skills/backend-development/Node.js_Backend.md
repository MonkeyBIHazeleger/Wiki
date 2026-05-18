---
topic: "Node.js and Express for Backend Development"
created: "2026-05-05"
tags: ["nodejs", "express", "backend", "javascript", "framework"]
---

# Node.js Backend Development

Node.js is a JavaScript runtime built on Chrome's V8 engine that enables building fast, scalable server-side applications using JavaScript.

## Why Node.js?

- **JavaScript Everywhere**: Use one language for frontend and backend
- **Non-blocking I/O**: Handle thousands of concurrent connections
- **Event-Driven Architecture**: Efficient handling of asynchronous operations
- **Rich Ecosystem**: Massive npm package manager with millions of packages
- **High Performance**: V8 compilation provides excellent performance
- **Lightweight**: Ideal for microservices and containerization

## Key Features

- **Non-blocking**: Asynchronous operations don't block the event loop
- **Event-Driven**: Code responds to events rather than polling
- **Scalable**: Efficiently handles I/O-intensive tasks
- **Real-time**: Perfect for real-time applications (chat, gaming)
- **Microservices**: Small, focused applications that work together

## Core Modules

### HTTP Module
```javascript
const http = require('http');

const server = http.createServer((req, res) => {
  if (req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello World');
  }
});

server.listen(3000, () => {
  console.log('Server running on http://localhost:3000');
});
```

### File System
```javascript
const fs = require('fs');

// Read file
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) console.error(err);
  console.log(data);
});

// Write file
fs.writeFile('output.txt', 'content', (err) => {
  if (err) console.error(err);
});
```

### Path Module
```javascript
const path = require('path');

const filePath = path.join(__dirname, 'data', 'file.txt');
const fileName = path.basename(filePath); // 'file.txt'
const dirName = path.dirname(filePath);   // '/path/to/data'
```

## NPM (Node Package Manager)

### Initialize Project
```bash
npm init -y
```

### Install Packages
```bash
npm install express        # Install locally
npm install -g nodemon     # Install globally
```

### Package.json
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js"
  },
  "dependencies": {
    "express": "^4.18.0",
    "cors": "^2.8.5"
  }
}
```

## Express.js Framework

Express is the most popular Node.js framework for building web applications and APIs.

### Basic Setup
```javascript
const express = require('express');
const app = express();

// Middleware
app.use(express.json());

// Routes
app.get('/', (req, res) => {
  res.json({ message: 'Hello World' });
});

app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

### Routing
```javascript
// GET
app.get('/users/:id', (req, res) => {
  const userId = req.params.id;
  res.json({ id: userId });
});

// POST
app.post('/users', (req, res) => {
  const user = req.body;
  res.status(201).json(user);
});

// PUT
app.put('/users/:id', (req, res) => {
  const userId = req.params.id;
  const updatedData = req.body;
  res.json({ id: userId, ...updatedData });
});

// DELETE
app.delete('/users/:id', (req, res) => {
  res.status(204).send();
});
```

### Middleware
```javascript
// Logger middleware
app.use((req, res, next) => {
  console.log(`${req.method} ${req.path}`);
  next();
});

// Authentication middleware
const authenticate = (req, res, next) => {
  const token = req.headers.authorization;
  if (!token) return res.status(401).json({ error: 'No token' });
  next();
};

app.get('/protected', authenticate, (req, res) => {
  res.json({ data: 'Secret data' });
});
```

### Error Handling
```javascript
app.use((err, req, res, next) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Something went wrong' });
});
```

## Asynchronous Programming

### Callbacks
```javascript
fs.readFile('file.txt', (err, data) => {
  if (err) console.error(err);
  console.log(data);
});
```

### Promises
```javascript
const readFilePromise = () => {
  return new Promise((resolve, reject) => {
    fs.readFile('file.txt', (err, data) => {
      if (err) reject(err);
      resolve(data);
    });
  });
};

readFilePromise()
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

### Async/Await
```javascript
const readFile = async () => {
  try {
    const data = await fs.promises.readFile('file.txt', 'utf8');
    console.log(data);
  } catch (err) {
    console.error(err);
  }
};

readFile();
```

## Building a REST API with Express

```javascript
const express = require('express');
const app = express();

app.use(express.json());

let users = [
  { id: 1, name: 'John', email: 'john@example.com' },
  { id: 2, name: 'Jane', email: 'jane@example.com' }
];

// GET all users
app.get('/users', (req, res) => {
  res.json(users);
});

// GET single user
app.get('/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ error: 'User not found' });
  res.json(user);
});

// POST create user
app.post('/users', (req, res) => {
  const user = {
    id: users.length + 1,
    name: req.body.name,
    email: req.body.email
  };
  users.push(user);
  res.status(201).json(user);
});

// PUT update user
app.put('/users/:id', (req, res) => {
  const user = users.find(u => u.id === parseInt(req.params.id));
  if (!user) return res.status(404).json({ error: 'User not found' });
  
  user.name = req.body.name || user.name;
  user.email = req.body.email || user.email;
  res.json(user);
});

// DELETE user
app.delete('/users/:id', (req, res) => {
  users = users.filter(u => u.id !== parseInt(req.params.id));
  res.status(204).send();
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

## Popular Packages

- **express**: Web framework
- **cors**: Cross-origin resource sharing
- **morgan**: HTTP request logger
- **bcryptjs**: Password hashing
- **jsonwebtoken**: JWT authentication
- **dotenv**: Environment variables
- **mongoose**: MongoDB driver
- **sequelize**: ORM for SQL databases
- **socket.io**: Real-time communication
- **nodemon**: Auto-restart server during development

## Best Practices

1. **Use Environment Variables**: Protect sensitive data with `.env` files
2. **Error Handling**: Implement proper error handling and logging
3. **Validation**: Validate input data thoroughly
4. **Authentication**: Implement proper security measures
5. **Rate Limiting**: Prevent abuse with rate limiting
6. **CORS**: Configure CORS properly
7. **Logging**: Use structured logging for debugging
8. **Testing**: Write unit and integration tests
9. **Code Organization**: Structure code logically (routes, controllers, models)
10. **Documentation**: Document your API thoroughly

## Deployment Options

- **Heroku**: Simple deployment platform
- **AWS**: EC2, Elastic Beanstalk, Lambda
- **Google Cloud**: App Engine, Cloud Run
- **Azure**: App Service
- **DigitalOcean**: Droplets, App Platform
- **Vercel**: Serverless functions
- **Railway**: Modern hosting platform
